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
    updated = case.model_copy(update={k: v for k, v in body.items() if k in CaseIn.model_fields})
    _DB[case_id] = updated
    return updated

@router.delete("/{case_id}", status_code=status.HTTP_204_NO_CONTENT)  # 204, empty body
def delete_case(case_id: UUID) -> None:
    _DB.pop(case_id, None)                               # idempotent: deleting twice still 204
```

**Verb and status discipline**, which Java developers already have and should keep: `POST` returns
`201` with a `Location` header; `GET` returns `200` or `404`; `PUT` is a full replace and is
idempotent; `PATCH` is partial; `DELETE` returns `204` and is idempotent; a client error is a `4xx`;
and a server fault is a `5xx`. Never return `200 {"error": ...}`, because the status code is the result.

### Pagination: offset and cursor

```python
from base64 import urlsafe_b64encode, urlsafe_b64decode

class Page[T](BaseModel):                 # PEP 695 generic, 3.12+
    items: list[T]
    total: int | None = None             # offset pages can afford a count; cursor pages skip it
    next: str | None = None              # opaque cursor or next-page link

@router.get("")                          # offset/limit: simple, jumpable, but drifts under writes
def list_offset(limit: int = 20, offset: int = 0) -> Page[Case]:
    rows = list(_DB.values())
    window = rows[offset: offset + limit]
    nxt = f"/v1/cases?limit={limit}&offset={offset + limit}" if offset + limit < len(rows) else None
    return Page(items=window, total=len(rows), next=nxt)

def encode_cursor(ts: datetime, id_: UUID) -> str:       # stable sort key → opaque token
    return urlsafe_b64encode(f"{ts.isoformat()}|{id_}".encode()).decode()

@router.get("/feed")                     # cursor/keyset: stable under concurrent inserts, no deep-page cost
def list_cursor(limit: int = 20, cursor: str | None = None) -> Page[Case]:
    rows = sorted(_DB.values(), key=lambda c: (c.created_at, str(c.id)))
    if cursor:
        ts, _, sid = urlsafe_b64decode(cursor).decode().partition("|")
        after = (datetime.fromisoformat(ts), sid)
        rows = [c for c in rows if (c.created_at, str(c.id)) > after]
    window = rows[:limit]
    nxt = encode_cursor(window[-1].created_at, window[-1].id) if len(window) == limit else None
    return Page(items=window, next=nxt)
```

As a rule of thumb, use offset for admin tables and UIs that jump to page N, and use cursor (keyset)
pagination for infinite feeds and large or changing datasets, because it is stable under concurrent
writes and is `O(limit)` rather than `O(offset)`.

### Error contract: RFC 9457 `application/problem+json`

```python
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError

class Problem(BaseModel):                 # RFC 9457 (obsoletes 7807)
    type: str = "about:blank"             # URI identifying the problem class
    title: str                            # short, human, stable per type
    status: int
    detail: str | None = None             # this occurrence
    instance: str | None = None           # URI of the specific occurrence
    # extension members are allowed: e.g. "errors", "trace_id"

app = FastAPI()
app.include_router(router)

@app.exception_handler(HTTPException)      # the @RestControllerAdvice analogue
async def http_problem(request, exc: HTTPException):
    body = Problem(type=f"https://errors.example.com/{exc.status_code}",
                   title=exc.detail or "error", status=exc.status_code,
                   instance=str(request.url)).model_dump()
    return JSONResponse(body, status_code=exc.status_code,
                        media_type="application/problem+json")

@app.exception_handler(RequestValidationError)        # 422 → structured field errors
async def validation_problem(request, exc: RequestValidationError):
    body = Problem(type="https://errors.example.com/validation",
                   title="request validation failed", status=422,
                   instance=str(request.url)).model_dump()
    body["errors"] = exc.errors()         # extension member: per-field detail
    return JSONResponse(body, status_code=422, media_type="application/problem+json")
```

