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

