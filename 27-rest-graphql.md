# 27. REST and GraphQL API Design

The design of an HTTP API is language-agnostic: resources, verbs, status codes, pagination, and error contracts. You already know this from Spring MVC. What is new in Python is who owns the contract. With FastAPI and Pydantic the OpenAPI specification is generated from your types rather than hand-written and then enforced by annotations. When a client needs graph-shaped, selective reads, you reach past REST for GraphQL. In Python that is Strawberry, which is code-first and derives the schema from Python type hints.

## The idea

An API is a contract, not a collection of endpoints. REST models your domain as resources addressed by
URLs, manipulated with a fixed verb vocabulary (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) and a fixed
result vocabulary of HTTP status codes. Done well it is cacheable, discoverable, and predictable, which
is the goal. The hard parts are not the happy path; they are pagination, filtering, versioning,
idempotency, and a machine-readable error contract.

GraphQL is a different shape of contract: a single endpoint, a typed schema, and a client that chooses
exactly which fields and relations to fetch. It wins when one read serves many differently shaped
clients and your data is a graph. It loses on HTTP caching, simple CRUD, and file upload, and it hands
you the N+1 problem by default, which you pay down with DataLoader.

This chapter designs a `cases` and `documents` microservice REST-first, with pagination, RFC 9457
errors, and OpenAPI as the contract, then adds a GraphQL read view for a knowledge-graph client that
needs nested, selective fetching.

## From Java

| Java / Spring | Python | Note |
|---|---|---|
| `@RestController` + `@GetMapping` | FastAPI `@router.get(...)` | path + verb decorator, same idea |
| `ResponseEntity<T>` + `HttpStatus` | return Pydantic model; `status_code=`, `Response`, `HTTPException` | status is decorator/exception-driven |
| `@RestControllerAdvice` + `@ExceptionHandler` | `@app.exception_handler(...)` | one place to map exceptions to problem+json |
| Bean Validation (`@Valid`, JSR-380) | Pydantic v2 model validation (ch13) | validation *is* the type |
| springdoc / `springfox` generates OpenAPI | FastAPI generates OpenAPI from type hints | **code-first by default** |
| `Pageable` / `Page<T>` (Spring Data) | hand-rolled `limit`/`offset` or cursor params | no framework magic; you design it |
| Spring for GraphQL / Netflix DGS (schema-first `.graphqls`) | Strawberry (code-first, types to schema) | inverse default: code generates schema |
| `@SchemaMapping`, `@BatchMapping` (DGS) | Strawberry `@strawberry.field` resolver + `DataLoader` | N+1 fix is explicit, per-request |
| `Problem` (Zalando problem lib) | RFC 9457 `application/problem+json` dict | same spec, you wire the handler |

**Where it breaks.** The Spring reflex is schema-first or contract-first: write the OpenAPI YAML or the
`.graphqls`, generate stubs, then implement. Python's mainstream FastAPI and Strawberry flow is
code-first: your Python types are the contract, and the specification is emitted. That is faster and
drift-proof for one team, but if the contract must be negotiated across teams before code exists, you
flip the polarity by generating Pydantic from OpenAPI and using a schema-first GraphQL library such as
Ariadne. Choosing the polarity is an architecture decision rather than a default, as discussed in the
architecture note.

## Core mechanics

### REST: resources, verbs, status codes

```python
from fastapi import APIRouter, FastAPI, HTTPException, Response, status
from pydantic import BaseModel, Field
from uuid import UUID, uuid4
from datetime import datetime, timezone

router = APIRouter(prefix="/v1/cases", tags=["cases"])  # version in the path

class CaseIn(BaseModel):                 # request body contract (ch13)
    title: str = Field(min_length=1, max_length=200)
    priority: int = Field(ge=1, le=5)

class Case(CaseIn):                       # response contract adds server-owned fields
    id: UUID
    status: str
    created_at: datetime

_DB: dict[UUID, Case] = {}

@router.post("", status_code=status.HTTP_201_CREATED)   # 201 + Location header on create
def create_case(body: CaseIn, response: Response) -> Case:
    case = Case(id=uuid4(), status="open",
                created_at=datetime.now(timezone.utc), **body.model_dump())
    _DB[case.id] = case
    response.headers["Location"] = f"/v1/cases/{case.id}"
    return case

@router.get("/{case_id}")                                # 200, or 404 via problem+json
def get_case(case_id: UUID) -> Case:
    if (case := _DB.get(case_id)) is None:
        raise HTTPException(status_code=404, detail="case not found")
    return case

@router.patch("/{case_id}")                              # PATCH = partial; PUT = full replace
def patch_case(case_id: UUID, body: dict) -> Case:
    if (case := _DB.get(case_id)) is None:
        raise HTTPException(status_code=404, detail="case not found")
