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

This is one contract across every error path, machine-parseable, the same value Zalando's `Problem`
gives a Spring service. The `type` URI is the stable key clients branch on, `title` is human-readable,
and `detail` and `instance` are per-occurrence.

### Idempotency for unsafe writes

```python
_IDEMPOTENCY: dict[str, UUID] = {}        # key → created resource id (back this with Redis + TTL in prod)

@router.post("/idempotent", status_code=201)
def create_idempotent(body: CaseIn, response: Response,
                      idempotency_key: str | None = None) -> Case:
    if idempotency_key and (existing := _IDEMPOTENCY.get(idempotency_key)):
        response.status_code = 200                      # replay: same result, not a duplicate
        return _DB[existing]
    case = Case(id=uuid4(), status="open",
                created_at=datetime.now(timezone.utc), **body.model_dump())
    _DB[case.id] = case
    if idempotency_key:
        _IDEMPOTENCY[idempotency_key] = case.id
    return case
```

`GET`, `PUT`, and `DELETE` are idempotent by HTTP semantics, but `POST` is not, so clients send an
`Idempotency-Key` header and you deduplicate on it. This is essential behind a retrying gateway or a
message consumer (ch26).

### GraphQL with Strawberry: code-first, types to schema

```python
import strawberry
from strawberry.fastapi import GraphQLRouter

@strawberry.type                          # decorated class → GraphQL type, from annotations
class CaseNode:
    id: strawberry.ID
    title: str
    priority: int
    status: str

@strawberry.type
class Query:
    @strawberry.field                     # method → resolver; return type → schema field type
    def case(self, info: strawberry.Info, id: strawberry.ID) -> CaseNode | None:
        c = _DB.get(UUID(id))
        return CaseNode(id=str(c.id), title=c.title, priority=c.priority, status=c.status) if c else None

    @strawberry.field
    def cases(self, limit: int = 20) -> list[CaseNode]:
        return [CaseNode(id=str(c.id), title=c.title, priority=c.priority, status=c.status)
                for c in list(_DB.values())[:limit]]

schema = strawberry.Schema(query=Query)   # introspectable, single source of truth
graphql_app = GraphQLRouter(schema)
app.include_router(graphql_app, prefix="/graphql")   # one endpoint, mounted in the same FastAPI app
```

The schema is derived from your Python types, the inverse of Spring's `.graphqls`-first DGS flow. The
client sends one query selecting exactly the fields it wants, with no over-fetching and no
under-fetching.

## In practice

A case-management microservice owns `cases` and their `documents`. The web and back-office clients are
satisfied with REST, which is predictable, cacheable, and easy to debug with `curl`. Then a new
knowledge-graph dashboard arrives that, for one screen, needs a case, its documents, each document's
extracted entities, and the related cases each entity links to, a four-level graph traversal. Over REST
that is a waterfall of calls or a bespoke `/cases/{id}/full` endpoint that over-fetches for everyone
else. This is where GraphQL fits: expose a read view of the same domain and let the client shape the
query.

The catch is N+1: resolving 50 documents and then each one's entities fires 1 + 50 queries. DataLoader
batches the per-request `load(id)` calls into one backend call.

```python
import strawberry
from strawberry.dataloader import DataLoader
from strawberry.fastapi import GraphQLRouter
from fastapi import FastAPI

# --- pretend data access (ch26): one batched fetch keyed by case id ---
async def batch_documents(case_ids: list[str]) -> list[list["DocumentNode"]]:
    # ONE query: SELECT ... WHERE case_id IN (...), then group by key, preserve order
    by_case: dict[str, list[DocumentNode]] = {cid: [] for cid in case_ids}
    for d in _DOC_ROWS:                                  # stand-in for a single IN-query
        if d["case_id"] in by_case:
            by_case[d["case_id"]].append(
                DocumentNode(id=d["id"], name=d["name"], case_id=d["case_id"]))
    return [by_case[cid] for cid in case_ids]            # MUST return one list per input key, in order

@strawberry.type
class DocumentNode:
    id: strawberry.ID
    name: str
    case_id: strawberry.Private[str]                     # internal, not exposed in the schema

@strawberry.type
class CaseNode:
    id: strawberry.ID
    title: str

    @strawberry.field                                    # nested resolver — the N+1 hot spot
    async def documents(self, info: strawberry.Info) -> list[DocumentNode]:
        return await info.context["documents"].load(self.id)   # batched, request-scoped

@strawberry.type
class Query:
    @strawberry.field
    def cases(self) -> list[CaseNode]:
        return [CaseNode(id=str(c.id), title=c.title) for c in _DB.values()]

# DataLoader created PER REQUEST in context_getter → cache scoped to one request, no cross-request leak
async def get_context() -> dict:
    return {"documents": DataLoader(load_fn=batch_documents)}

schema = strawberry.Schema(query=Query)
graphql_app = GraphQLRouter(schema, context_getter=get_context)   # FastAPI DI for context
app = FastAPI()
app.include_router(graphql_app, prefix="/graphql")
```

```graphql
# the client fetches exactly the graph it needs, in one round-trip:
query Dashboard {
  cases { id title documents { id name } }
}
```

Without the loader, `documents` runs once per case (N+1). With it, every `load(case_id)` issued while
resolving the `cases` list is coalesced into a single `batch_documents` call. Note the contract: the
batch function returns one result list per input key, in the same order. Get that wrong and the results
silently misalign. REST keeps serving the simple CRUD and cacheable reads while GraphQL serves the one
graph-shaped screen. The same domain has two contracts, chosen per consumer.

## Tiered notes

**Senior developer.** In FastAPI the return type annotation is the response contract: annotate
`-> Case` and FastAPI validates against it, serializes to it, and documents it. Do not return raw
dicts, because you lose the schema and the OpenAPI entry. Use distinct `CaseIn` (request) and `Case`
(response) models so that server-owned fields such as `id` and `created_at` cannot be set by clients,
the Java equivalent of separate request and response DTOs. In Strawberry, `strawberry.Private[...]`
keeps a field off the schema while still letting resolvers use it.

**Operations and platform.** REST is HTTP-cache-native: `GET` responses cache at the CDN or proxy via
`ETag` and `Cache-Control`, and gateways rate-limit and route per method and path. GraphQL is one
`POST` endpoint, opaque to HTTP caches and per-operation gateway policy, so you cache at the resolver
or field layer with persisted queries or APQ instead. Export the FastAPI OpenAPI at `/openapi.json` and
Strawberry's schema via introspection or SDL into CI as contract artifacts, then diff them on every PR
to catch breaking changes (ch14). Cap GraphQL query depth and complexity, since an unbounded nested
query is a built-in denial-of-service vector.

**Architecture.** Code-first versus contract-first is the core decision. For one team with fast
iteration where the contract equals the implementation, choose code-first (FastAPI and Strawberry),
with the specification emitted and no drift. For multiple teams negotiating an interface before anyone
codes, or a public API with SLAs, choose contract-first: the specification is the artifact and code
conforms to it (generate Pydantic from OpenAPI, and use Ariadne or `.graphqls` for GraphQL). REST
versus GraphQL is not either/or: use REST for cacheable CRUD and external integrators, and GraphQL as a
read-optimized BFF over the same domain for graph-shaped clients. Do not put GraphQL in front of every
service reflexively, because you trade HTTP caching and operational simplicity for client flexibility
you may not need.

**Applied to ML and LLM systems.** An endpoint that calls an LLM is expensive and non-idempotent: the
same prompt costs money every time and returns different text, so a client retry from a timeout,
gateway, or queue pays twice for two different answers. Make the `Idempotency-Key` header first-class:
cache the generation keyed by it and replay on retry, exactly like the `POST` idempotency pattern
above, but now guarding a billable, non-deterministic call. This is also why these endpoints often
stream the tokens, though streaming and idempotency are independent, so do both.

```python
from fastapi import APIRouter, Header
from pydantic import BaseModel

ai = APIRouter(prefix="/v1/generate", tags=["ai"])
_GEN_CACHE: dict[str, str] = {}          # key → generated text (back with Redis + TTL in prod)

class Prompt(BaseModel):
    text: str

async def call_model(prompt: str) -> str:               # the costly, non-idempotent call
    return f"summary of: {prompt[:40]}"                  # stand-in for a real model client

@ai.post("")
async def generate(body: Prompt, idempotency_key: str | None = Header(default=None)) -> dict:
    if idempotency_key and (hit := _GEN_CACHE.get(idempotency_key)) is not None:
        return {"text": hit, "replayed": True}           # retry: same answer, no second bill
    text = await call_model(body.text)
    if idempotency_key:
        _GEN_CACHE[idempotency_key] = text               # cache before returning
    return {"text": text, "replayed": False}
```

## Senior reflexes

- The first move when designing an endpoint is to name the resource and pick the verb. If you are
  tempted by `POST /getCaseList` or `/doSearch`, stop, because that is RPC wearing a REST costume.
- For status codes: success with a body is `200`; a created thing is `201` with `Location`; success
  with no body is `204`; the client's fault is a `4xx`; and your fault is a `5xx`. Never return `200`
  with an error body.
- For errors, use one `application/problem+json` handler at the app edge rather than ad-hoc error JSON
  per route, the `@RestControllerAdvice` instinct, which is correct here too.
- A list endpoint needs pagination now, before the table grows. Use offset for jumpable UIs and cursor
  for feeds and large data.
- A nested GraphQL resolver that hits a database is N+1; wrap it in a request-scoped `DataLoader` before
  it ships.
- To decide whether something should be GraphQL, ask whether the data is a graph and whether clients
  are differently shaped. If not, as with simple CRUD, cacheable reads, and file upload, REST is the
  lower-risk contract.

## Anti-patterns and gotchas

- **RPC verbs in URLs.** Using `POST /v1/createCase` or `GET /v1/cases/search?...` as the only path.
  Model resources and use HTTP verbs, and reserve verb-shaped paths for genuine actions such as
  `POST /cases/{id}:close`.
- **`200 OK` with an error in the body.** This breaks every client, proxy, and retry policy that reads
  the status line. The status code is the result.
- **Unpaginated list endpoints.** Returning all rows works in development and melts in production.
  Paginate from day one, and default and cap `limit`.
- **Deep offset pagination on big tables.** `OFFSET 1_000_000` scans a million rows. Use keyset or
  cursor pagination.
- **Leaking server-owned fields into the request model.** Reusing one model for request and response
  lets a client set `id`, `status`, or `created_at`. Split the request and response models.
- **No idempotency on `POST`.** Behind a retrying gateway or queue consumer, duplicates pile up. Honor
  an `Idempotency-Key`.
- **GraphQL N+1 with no DataLoader.** A clean-looking nested query fans out into hundreds of database
  hits. Batch per request, and remember that the loader's `load_fn` must return results per key, in
  order.
- **DataLoader created once at module load.** It must be per request, in `context_getter`, or its cache
  leaks data across requests, which is both a correctness and a security bug.
- **Unbounded GraphQL queries.** No depth or complexity limit makes a self-service denial-of-service
  endpoint. Cap it.
- **Schema or contract drift.** Hand-maintaining an OpenAPI or SDL file separately from code. Generate
  the contract from types (code-first) or the types from the contract (contract-first), never both by
  hand.

## Practice

1. **Cursor pagination and problem+json.** Extend the `cases` service with `GET /v1/cases/feed` using
   keyset pagination on `(created_at, id)`, returning an opaque `next` cursor. Add a `409 Conflict`
   problem+json response when creating a case whose `title` already exists, with a stable `type` URI.
   Diff the generated `/openapi.json` before and after in CI.

2. **GraphQL read view and DataLoader.** Expose `CaseNode`, then `documents`, then `entities`, then
   `relatedCases`, four levels deep. Add a `DataLoader` for `documents` and one for `entities`, both
   request-scoped through `context_getter`. Log the number of backend calls with and without the
   loaders for a query over 50 cases, and confirm the count collapses to a constant.

3. **Contract-first flip.** Take the OpenAPI emitted by your FastAPI service, treat it as the source of
   truth, and regenerate Pydantic models from it with a codegen tool. Write a CI check that fails the
   build if the hand-written code drifts from the committed specification. Argue in three sentences when
   this polarity beats code-first for your team.

Next: [28. Security: OAuth2, JWT, OIDC](28-security.md)
