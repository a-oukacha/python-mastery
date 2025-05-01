# 26. Data Access: SQL and NoSQL

SQLAlchemy is two libraries stacked together. Core is a SQL builder: explicit, close to the wire, and the layer JPA hides from you. The ORM is Hibernate's twin, a Session that acts as a unit of work with an identity map, lazy loading, and the same N+1 problem. You already know the model. What is new is that here you choose between two layers, the query API is `select()` rather than a DSL annotation, and the async path uses a separate engine.

## The idea

Persistence in Python's microservice stack uses SQLAlchemy 2.x for relational data and an async
document driver (Motor) for unstructured data. SQLAlchemy 2.0 unified its API around typed `Mapped[...]`
models and a single `select()` query construct that works in both Core and ORM, sync and async. The
mental model you bring from JPA and Hibernate is mostly right: Session is an EntityManager, the
flush and commit semantics match, and lazy loading and N+1 are identical. The ergonomics differ in
three ways. You write the query as a Python object, you choose between ORM and Core per query, and
async needs an entirely separate engine and driver (`asyncpg`, not sync `psycopg`). Get those three
things right and the rest is familiar.

---

## From Java

| Java / Spring | Python / SQLAlchemy 2.x | Note |
|---|---|---|
| `EntityManager` | `Session` / `AsyncSession` | unit-of-work, identity map, same concept |
| `@Entity` + JPA annotations | `class X(Base)` + `Mapped[...]` / `mapped_column` | typed attributes, validated by mypy |
| `@OneToMany` / `@ManyToOne` | `relationship()` with `Mapped[list["X"]]` | `back_populates` ≈ `mappedBy` |
| JPQL / Criteria API | `select(User).where(...)` | one construct, composable, type-checked |
| `em.persist(x)` / `em.merge(x)` | `session.add(x)` | flush is deferred until commit/query |
| `@Transactional` | `with Session.begin():` / `async with` | explicit scope, not an annotation |
| Spring Data `JpaRepository<T,ID>` | hand-rolled repository class | no magic method-name queries |
| Hibernate `FetchType.LAZY` | lazy by default (sync only!) | async forbids implicit lazy (see below) |
| `application.yml` datasource | `create_engine(url)` / `create_async_engine` | URL carries the driver: `postgresql+asyncpg://` |
| Flyway / Liquibase | Alembic | autogenerate + versioned migration scripts |

**Where it breaks.** Three traps for the JPA reflex:

1. There is no `JpaRepository` magic. Spring Data writes `findByEmailAndActiveTrue` for you from the
   method name. SQLAlchemy does not, so you write the `select()`. This is more code but no hidden
   behavior: the query you read is the query that runs.
2. Lazy loading does not exist in async. Hibernate lazy-loads a collection mid-request, but
   `AsyncSession` cannot, because a lazy load is implicit I/O and async needs every I/O to be awaited.
   Touch an unloaded relationship and you get `MissingGreenlet` rather than a silent extra query. You
   must eager-load explicitly with `selectinload`. This is an advantage: N+1 becomes an error you catch
   early rather than a hidden cost.
3. There are two layers and you choose between them. JPA gives you one abstraction. SQLAlchemy makes
   you pick ORM, with objects and an identity map, or Core, with raw rows and no session overhead, per
   query. Use Core for bulk analytics and the ORM for a domain aggregate with relationships.

---

## Core mechanics

### Typed models: the 2.0 declarative style

```python
from __future__ import annotations
import datetime
from sqlalchemy import ForeignKey, String, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship


class Base(DeclarativeBase):
    pass


class Author(Base):
    __tablename__ = "author"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(120))
    # one-to-many: target + collection type inferred from the annotation
    documents: Mapped[list[Document]] = relationship(back_populates="author")


class Document(Base):
    __tablename__ = "document"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(200))
    body: Mapped[str]
    author_id: Mapped[int] = mapped_column(ForeignKey("author.id"))
    created_at: Mapped[datetime.datetime] = mapped_column(server_default=func.now())
    author: Mapped[Author] = relationship(back_populates="documents")
```

`Mapped[str]` is non-nullable, and `Mapped[str | None]` is nullable. The type is the schema: column
type and nullability are inferred from the annotation, and details such as string length come through
`mapped_column`. This is descriptors at work (ch. 22): every `Mapped` attribute is a descriptor that
performs instrumented get and set on the instance and builds SQL expressions on the class.

### The `select()` query: one construct everywhere

```python
from sqlalchemy import create_engine, select
from sqlalchemy.orm import Session

engine = create_engine("postgresql+psycopg://app:secret@localhost/docs", echo=False)
Base.metadata.create_all(engine)  # dev only; use Alembic in prod

with Session(engine) as session:
    session.add(Author(name="Ada", documents=[Document(title="On Engines", body="...")]))
    session.commit()                      # flush + COMMIT

    # ORM query: select() returns objects via scalars()
    stmt = select(Document).where(Document.title.like("On%")).order_by(Document.created_at)
    docs = session.scalars(stmt).all()    # -> list[Document]

    one = session.scalars(
        select(Document).where(Document.id == 1)
    ).one_or_none()                       # -> Document | None  (≈ getReference, nullable)
```

`select(Document)` yields whole entities, and `.scalars()` unwraps the single-column row.
`select(Document.title, Document.body)` yields rows, so use `.execute()` and index the tuples.
Filtering uses `.where(col == val)`, `.where(col.in_([...]))`, and `col.like(...)`, joined with
`and_()` or `or_()` or chained `.where()` calls (implicit AND, like adding JPQL predicates).

### Unit of work and transactions

```python
# Block-scoped transaction — commits on clean exit, rolls back on exception (≈ @Transactional)
with Session(engine) as session, session.begin():
    doc = session.get(Document, 1)        # identity-map lookup, by PK
    doc.title = "Renamed"                 # dirty tracking — no explicit UPDATE needed
    session.add(Document(title="New", body="x", author_id=1))
# leaving the block flushes pending changes and COMMITs (or rolls back)
```

`session.get(Model, pk)` is the identity-map fast path, with no SQL if the object is already loaded,
and is Hibernate's `em.find`. Dirty tracking means that mutating a loaded object is enough; the flush
translates it to an UPDATE.

### Eager loading: defeating N+1 explicitly

```python
from sqlalchemy.orm import selectinload

# WITHOUT this: iterating docs and touching d.author fires one SELECT per doc (N+1)
stmt = select(Author).options(selectinload(Author.documents))
authors = session.scalars(stmt).all()     # 2 queries total: authors, then all their docs
for a in authors:
    print(a.name, len(a.documents))       # already loaded — no extra SQL
```

`selectinload`, a second `WHERE id IN (...)` query, is the safe default, while `joinedload` uses a
JOIN. This is the same N+1 you fight in Hibernate with `JOIN FETCH` or `@EntityGraph`.

### Async: separate engine, separate driver

```python
from sqlalchemy.ext.asyncio import (
    AsyncSession, async_sessionmaker, create_async_engine,
)

# Note the driver in the URL: asyncpg, not psycopg
engine = create_async_engine("postgresql+asyncpg://app:secret@localhost/docs")
Session = async_sessionmaker(engine, expire_on_commit=False)

async def fetch_recent() -> list[Document]:
    async with Session() as session:
        stmt = (
            select(Document)
            .options(selectinload(Document.author))   # MUST eager-load — no lazy in async
            .order_by(Document.created_at.desc())
            .limit(20)
        )
        result = await session.scalars(stmt)          # await the I/O
        return result.all()
```

`expire_on_commit=False` keeps attributes readable after commit; otherwise the next access triggers a
lazy refresh, which raises in async. Everything that hits the database is awaited:
`await session.scalars(...)`, `await session.execute(...)`, and `await session.commit()`. See ch. 21
for why mixing sync I/O into this loop blocks every other request.

### Core: when you want the SQL, not the objects

```python
from sqlalchemy import insert

# No session/identity-map overhead — raw rows, bulk-friendly. Closer to JPA's native queries.
with engine.connect() as conn:
    conn.execute(insert(Document.__table__), [
        {"title": "a", "body": "...", "author_id": 1},
        {"title": "b", "body": "...", "author_id": 1},
    ])
    rows = conn.execute(
        select(Document.__table__.c.title).where(Document.__table__.c.author_id == 1)
    ).all()
    conn.commit()
```

---

## In practice

Consider a document microservice: an async repository for `Document`, wired into FastAPI through a
`yield` dependency that owns the session lifecycle (ch. 25), plus a Mongo variant for the unstructured
payloads that do not fit a fixed schema.

### Async session as a FastAPI yield-dependency

```python
# db.py — one engine per process, one session per request
from collections.abc import AsyncIterator
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

engine = create_async_engine("postgresql+asyncpg://app:secret@localhost/docs", pool_size=10)
SessionFactory = async_sessionmaker(engine, expire_on_commit=False)

async def get_session() -> AsyncIterator[AsyncSession]:
    async with SessionFactory() as session:      # opened per request
        yield session                            # handed to the endpoint / repo
        # context manager closes (and returns to pool) when the request ends
```

### The repository: a thin, typed seam over the Session (ch. 14)

```python
# repository.py
from typing import Protocol
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy.orm import selectinload


class DocumentRepository(Protocol):              # the port (ch. 14): persistence-agnostic contract
    async def get(self, doc_id: int) -> Document | None: ...
    async def list_by_author(self, author_id: int) -> list[Document]: ...
    async def add(self, doc: Document) -> Document: ...


class SqlDocumentRepository:                      # the adapter — SQLAlchemy-specific
    def __init__(self, session: AsyncSession) -> None:
        self._session = session

    async def get(self, doc_id: int) -> Document | None:
        return await self._session.get(Document, doc_id)

    async def list_by_author(self, author_id: int) -> list[Document]:
        stmt = (
            select(Document)
            .where(Document.author_id == author_id)
            .options(selectinload(Document.author))
        )
        return list(await self._session.scalars(stmt))

    async def add(self, doc: Document) -> Document:
        self._session.add(doc)
        await self._session.flush()               # assigns PK without ending the transaction
        return doc
```

The repository does not commit. The request boundary owns the transaction, with one commit per request
after the endpoint succeeds. This is Spring's open-session-in-view done deliberately and explicitly
rather than by framework magic.

### Wiring it into the endpoint

```python
# api.py
from fastapi import APIRouter, Depends, HTTPException
from pydantic import BaseModel

router = APIRouter()
