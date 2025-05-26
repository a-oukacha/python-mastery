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

def get_repo(session: AsyncSession = Depends(get_session)) -> SqlDocumentRepository:
    return SqlDocumentRepository(session)

class DocumentOut(BaseModel):
    id: int
    title: str
    model_config = {"from_attributes": True}      # read straight off the ORM object

@router.get("/documents/{doc_id}", response_model=DocumentOut)
async def read_document(doc_id: int, repo: SqlDocumentRepository = Depends(get_repo)):
    doc = await repo.get(doc_id)
    if doc is None:
        raise HTTPException(404)
    return doc

@router.post("/documents", response_model=DocumentOut, status_code=201)
async def create_document(
    body: dict, session: AsyncSession = Depends(get_session),
    repo: SqlDocumentRepository = Depends(get_repo),
):
    # both depend on the SAME per-request session (FastAPI caches the dependency)
    doc = await repo.add(Document(title=body["title"], body=body["body"], author_id=body["author_id"]))
    await session.commit()                        # the request boundary commits
    return doc
```

### The Mongo variant: Motor for unstructured docs

When a document's payload is schemaless (varying metadata, nested arbitrary JSON, no relations),
a document store fits better than forcing it into columns.

```python
# mongo_repository.py
from motor.motor_asyncio import AsyncIOMotorClient
from bson import ObjectId

client = AsyncIOMotorClient("mongodb://localhost:27017")
db = client.docs_service

class MongoDocumentRepository:
    def __init__(self) -> None:
        self._col = db.documents

    async def add(self, payload: dict) -> str:
        result = await self._col.insert_one(payload)     # await — non-blocking
        return str(result.inserted_id)

    async def get(self, doc_id: str) -> dict | None:
        return await self._col.find_one({"_id": ObjectId(doc_id)})

    async def search(self, tag: str) -> list[dict]:
        cursor = self._col.find({"tags": tag}).limit(50)
        return [d async for d in cursor]                  # async iteration over the cursor
```

The async shape is the same as SQLAlchemy, awaiting the I/O and iterating the cursor with `async for`,
but there is no schema, no migrations, and no joins. For typed Mongo models, Beanie or ODMantic layer
Pydantic over Motor; Beanie gives you `Document` base classes and `await Doc.find(...).to_list()`,
providing an ORM-like feel with validation.

---

## Tiered notes

**Senior developer.** Prefer `scalars()` for entity queries and `.one_or_none()` or `.one()` over
`.first()`. `.one()` asserts exactly one row and raises otherwise, which catches duplicate-key bugs
early instead of silently taking row zero. Reach for `session.get(Model, pk)` for primary-key lookups;
it short-circuits on the identity map and reads more clearly than a `select().where(pk)`.

**Operations and platform.** The connection pool is your blast radius. `create_async_engine` defaults
to `pool_size=5, max_overflow=10`, so under load that is 15 connections per process, and N replicas can
exhaust the Postgres `max_connections` limit quickly. Size it deliberately and put PgBouncer in front
for many small replicas, using `poolclass=NullPool` in the app so that PgBouncer does the pooling. Set
`pool_pre_ping=True` to survive dropped connections after database restarts. Run Alembic in an
init-container or job, never on app startup, because startup migrations race across replicas.

**Architecture.** The repository Protocol is your seam for the hexagonal port and adapter split
(ch. 14). Keep domain logic depending on `DocumentRepository` rather than `AsyncSession`, and you can
swap SQL for Mongo, or stub it in tests, without touching the domain. Decide transaction ownership
explicitly: the request boundary commits and repositories never do. This keeps a use case's writes
atomic and prevents the half-committed states that an "every method commits" approach produces. SQL
versus document store is a bounded-context decision: relational for the transactional core (orders,
accounts, referential integrity), document for the schemaless edges (logs, drafts, CMS payloads).

**Applied to ML and LLM systems.** A RAG system needs a third access pattern next to SQL and document:
similarity search over embeddings. Do not add a separate store prematurely. Store the vector alongside
the row with pgvector, so the chunk text, its metadata, and its embedding stay in one transaction and
one query. The retrieval query is `ORDER BY embedding <=> :q LIMIT k`, a cosine-distance k-NN, and
SQLAlchemy exposes the `<=>` operator as `.cosine_distance(...)`. On build versus buy, pgvector with an
HNSW index is the right default to moderate scale; reach for a dedicated vector database such as Qdrant
or Milvus only when you outgrow it, with sharded billions of vectors and hybrid or filtered ANN at high
QPS. Embeddings come from a model call, for example an embeddings endpoint; see ch. 21 for keeping that
I/O off the event loop.

```python
from pgvector.sqlalchemy import Vector
from sqlalchemy import Index, select
from sqlalchemy.orm import Mapped, mapped_column

class Chunk(Base):
    __tablename__ = "chunk"
    id: Mapped[int] = mapped_column(primary_key=True)
    text: Mapped[str]
    doc_id: Mapped[int]                                   # filter + join back to the source row
    embedding: Mapped[list[float]] = mapped_column(Vector(1536))  # one embedding per chunk
    __table_args__ = (
        Index("ix_chunk_hnsw", "embedding",
              postgresql_using="hnsw",
              postgresql_with={"m": 16, "ef_construction": 64},
              postgresql_ops={"embedding": "vector_cosine_ops"}),
    )

def retrieve(session, query_vec: list[float], k: int = 5) -> list[Chunk]:
    stmt = select(Chunk).order_by(Chunk.embedding.cosine_distance(query_vec)).limit(k)
    return list(session.scalars(stmt))                    # nearest-neighbour chunks, ready for the prompt
```

---

## Senior reflexes

- The first move on any async query that touches a relationship is to add
  `.options(selectinload(...))`. Without it you hit `MissingGreenlet` at runtime; treat that error as a
  forgotten eager-load rather than a configuration problem.
- Treat N+1 as you would in Hibernate: when you see it, reach for `selectinload` or `joinedload`. Turn
  on `echo=True` in development and watch the SQL count, since one logical fetch should be one or two
  queries.
- Set `expire_on_commit=False` on every async sessionmaker. Otherwise attribute access after commit
  triggers a refresh, which becomes lazy I/O and crashes. This is the most common async-SQLAlchemy
  trap.
- A sync driver in an async path is a silent disaster. `postgresql://...` (sync psycopg) inside
  `create_async_engine` blocks the event loop. The URL must say `+asyncpg` (ch. 21).
- Repositories return domain objects and the boundary commits. If a repository method calls `commit()`,
  that indicates lost transaction control.

---

## Anti-patterns and gotchas

- **Expecting Spring Data magic.** There is no `findByTitleContaining`. Writing a string-parsing
  query-method dispatcher to fake it reinvents a worse JPQL. Write `select()`, which is typed and
  composable.
- **Lazy loading in async.** Returning an ORM object and serializing a relationship you did not
  eager-load produces `MissingGreenlet` mid-response. Load what the response needs up front.
- **One session per app, or per call, instead of per request.** A long-lived shared `Session` is not
  thread-safe or task-safe and leaks the identity map across requests. Use one session per request,
  through the `yield` dependency.
- **Forgetting `await`.** `session.scalars(stmt)` without `await` returns a coroutine rather than rows,
  and you get cryptic "coroutine has no attribute" errors. Every database call in async is awaited.
- **Calling `create_all()` in production.** It is convenient in development but a disaster in
  production, because it ignores existing schema drift and never alters columns. Use Alembic, with
  `alembic revision --autogenerate`, and review the script, since autogenerate misses renames and some
  constraint changes, the same way you use Flyway.
- **Reaching for Mongo to avoid migrations.** Schemaless means schema-on-read, so the schema moves into
  every consumer. This is fine for genuinely unstructured data but a liability for relational data with
  invariants you then enforce by hand.

---

## Practice

1. **Repository and transaction boundary.** Implement `SqlDocumentRepository.update(doc_id, title)`
   using dirty tracking: load, mutate, and let the boundary commit. Add a `delete`. Write a pytest that
   uses an in-memory async SQLite (`sqlite+aiosqlite://`) engine and asserts that a rolled-back
   transaction, caused by an exception in the endpoint, leaves no row. Verify with `echo=True` that the
   update emits exactly one UPDATE.
2. **Kill an N+1.** Seed 50 authors with 5 documents each. Write the naive `select(Author)` loop that
   touches `a.documents`, count and log the queries, then fix it with `selectinload` and confirm the
   count drops to 2. Repeat with `joinedload` and compare the emitted SQL.
3. **Polyglot persistence.** Define the `DocumentRepository` Protocol once. Implement both the
   SQLAlchemy adapter and the Motor adapter behind it. Write one set of use-case tests that run against
   both adapters through a parametrized fixture, proving that the domain code is storage-agnostic, which
   is the hexagonal payoff (ch. 14).

Next: [27. REST and GraphQL API Design](27-rest-graphql.md)
