# 24. FastAPI and ASGI Fundamentals

FastAPI is comparable to Spring Boot with much of the ceremony removed. A path operation is a `@RestController` method; a Pydantic model is the `@RequestBody` DTO, its `@Valid` constraints, and its Swagger schema, all collapsed into one type hint that carries runtime meaning. The framework reads your function's annotations and from them derives parsing, validation, serialization, and OpenAPI documentation. You write the contract once, as types, and everything else is generated.

## The idea

The point to internalize coming from Java: in ch10 type hints were advisory, stripped at runtime and useful only to mypy. Here they are load-bearing. `item: Item` does more than inform the IDE; it tells FastAPI to read the request body, validate it against the Pydantic schema, reject malformed input with a 422, and document the shape in `/docs`. The annotation is the behavior.

---

## From Java

| Spring Boot | FastAPI | Note |
|---|---|---|
| `@RestController` + `@RequestMapping("/x")` | `router = APIRouter(prefix="/x")` | a module of routes |
| `@GetMapping`, `@PostMapping` | `@app.get(...)`, `@app.post(...)` | decorator on the handler |
| `@PathVariable Long id` | `id: int` (name matches `{id}`) | parsed + coerced from the path |
| `@RequestParam String q` | `q: str` (non-path scalar) | query param, typed |
| `@RequestBody @Valid Dto dto` | `dto: Dto` (Pydantic model) | parse **and** validate in one hint |
| `ResponseEntity<Out>` | `response_model=Out` | output schema + filtering |
| `ResponseEntity.status(201)` | `status_code=201` on the decorator | declared, not constructed |
| `throw new ResponseStatusException(404)` | `raise HTTPException(404, ...)` | |
| `@Valid` + Bean Validation (JSR-380) | Pydantic field constraints | validation lives in the model |
| springdoc / `springfox` (Swagger) | built-in `/docs` + `/openapi.json` | zero config, always on |
| Tomcat / Servlet container (WSGI-like) | Uvicorn (ASGI server) | async-native, not thread-per-request |
| `DispatcherServlet` | the ASGI app callable | one async entrypoint |

Where the analogy breaks: three Java reflexes mislead you.

1. Type hints are cosmetic (ch10). Not here. A wrong annotation does not fail a linter; it changes what the endpoint does at runtime. `price: float` coerces `"19.99"` to a float and rejects `"abc"` with a 422, all because of one word.
2. Thread-per-request, where blocking is fine. Spring MVC gives every request its own thread, so a blocking JDBC call only stalls that thread. ASGI runs one event loop; a blocking call in an `async def` route stalls every concurrent request (ch21). The async model is a different contract, not a faster Tomcat.
3. Validation is a separate layer. In Spring you wire `@Valid`, a `Validator`, and a DTO separately. In FastAPI the DTO is the validator, so there is no separate annotation to forget.

---

## Core mechanics

### Path operations: the decorator carries the contract

```python
from fastapi import FastAPI

app = FastAPI(title="Inference Gateway", version="1.0.0")


@app.get("/health")
async def health() -> dict[str, str]:
    return {"status": "ok"}
```

`@app.get("/health")` registers `health` as the handler for `GET /health`. The return value is JSON-serialized automatically, with no `ResponseEntity` and no `ObjectMapper`. Run it:

```bash
uvicorn main:app --reload     # main.py, the `app` object; --reload for dev
# INFO: Uvicorn running on http://127.0.0.1:8000
```

### Path, query, and body params, distinguished by where the name appears

```python
from typing import Annotated
from fastapi import FastAPI, Path, Query
from pydantic import BaseModel

app = FastAPI()


class Item(BaseModel):
    name: str
    price: float
    tax: float | None = None


@app.put("/items/{item_id}")
async def update_item(
    item_id: Annotated[int, Path(ge=0, le=1000)],   # in the path → path param, with constraints
    q: Annotated[str | None, Query(max_length=50)] = None,  # not in path, scalar → query param
    item: Item | None = None,                        # not in path, Pydantic model → request body
) -> dict:
    return {"item_id": item_id, "q": q, "item": item}
```

FastAPI's rule: a parameter named in the path is a path parameter; a Pydantic model is the body; any other scalar is a query parameter. `Annotated[int, Path(ge=0, le=1000)]` is the JSR-380 `@Min` and `@Max` equivalent, with constraints declared inline and enforced before your code runs. A bad `item_id` never reaches the function body, and the caller gets a 422 with a precise error list.

### Request/response models with `response_model`

```python
from pydantic import BaseModel, Field


class UserIn(BaseModel):
    username: str
    password: str            # accepted on input...


class UserOut(BaseModel):
    username: str            # ...but never serialized back


@app.post("/users", response_model=UserOut, status_code=201)
async def create_user(user: UserIn) -> UserIn:
    save(user)
    return user              # FastAPI filters it through UserOut — password is dropped
```

`response_model=UserOut` is an important feature: even though you `return user` (a `UserIn` with a password), FastAPI re-validates and serializes through `UserOut`, so the password never leaves the process. This is `ResponseEntity<UserOut>` plus Jackson `@JsonView` plus a DTO mapper, in one keyword. It also documents the output schema separately from the input in OpenAPI, since FastAPI emits distinct `UserIn` and `UserOut` schemas automatically.

### Status codes and error handling

```python
from fastapi import HTTPException


@app.get("/items/{item_id}")
async def read_item(item_id: int) -> Item:
    found = db.get(item_id)
    if found is None:
        raise HTTPException(status_code=404, detail="Item not found")
    return found
```

`raise HTTPException(404, "...")` is the equivalent of `throw new ResponseStatusException(NOT_FOUND, ...)`. It produces `{"detail": "Item not found"}` with the right status. Validation errors (422) are produced for you, so you raise only for domain failures.

### `APIRouter`: modular routing, one `@RestController` per feature

```python
# routers/extraction.py
from fastapi import APIRouter

router = APIRouter(prefix="/extract", tags=["extraction"])


@router.post("/invoice")
async def extract_invoice(...): ...


# main.py
from routers import extraction
app.include_router(extraction.router)
```

`APIRouter` is a `@RestController` with a `prefix` (a `@RequestMapping` base path) and `tags` (Swagger grouping). `app.include_router(...)` mounts it. This is how you avoid a single 3000-line `main.py`, covered fully in ch25.

### `async def` versus `def`, and the threadpool (ties to ch21)

```python
import anyio


@app.get("/async")
async def io_bound():
    return await call_model_async()      # runs ON the event loop; never block it


@app.get("/sync")
def cpu_or_legacy_blocking():
    return blocking_sdk_call()           # FastAPI runs THIS in a threadpool automatically
```

This is an important runtime fact, taken from FastAPI's router source: a `def` handler is wrapped in `run_in_threadpool` (so a blocking call cannot stall the loop), while an `async def` handler runs directly on the event loop, and if it blocks, every concurrent request freezes. The mapping to ch21:

| Your handler does... | Declare it | Why |
|---|---|---|
| `await`s an async client (httpx, async DB, async SDK) | `async def` | cooperates with the loop |
| calls a blocking SDK, sync DB driver, or does CPU work | `def` | FastAPI threadpools it for you |
| `async def` but calls something blocking | bug | stalls the whole server |

If you are in an `async def` and must call blocking code, push it off the loop explicitly with `await anyio.to_thread.run_sync(blocking_fn)`.

### `lifespan`: startup and shutdown (load the model once)

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

ml = {}


@asynccontextmanager
async def lifespan(app: FastAPI):
    ml["client"] = await connect_model_client()   # startup: before traffic
    yield                                          # app serves requests here
    await ml["client"].aclose()                    # shutdown: graceful drain
    ml.clear()


app = FastAPI(lifespan=lifespan)
```

`lifespan` is the `@PostConstruct` and `@PreDestroy` (or `ApplicationListener`) equivalent for the whole app: everything before `yield` runs once at startup, and everything after it runs at shutdown. This is where you open the model client or DB pool once rather than per request. The deprecated `@app.on_event("startup")` is gone; use `lifespan`.

---

## In practice: an LLM inference and extraction gateway

A gateway endpoint takes a typed request, calls a model, and returns a validated typed response, with OpenAPI docs generated automatically. This is the FastAPI side of [structured generation (../llm-architecture-patterns-home/patterns/03-structured-generation.md)](../llm-architecture-patterns-home/patterns/03-structured-generation.md): the Pydantic models are the schema contract at the service boundary.

```python
from contextlib import asynccontextmanager
from typing import Annotated
from fastapi import FastAPI, HTTPException, Query
from pydantic import BaseModel, Field

# ---- the contract: request & response as Pydantic models (ch13) ----

class ExtractRequest(BaseModel):
    document: str = Field(min_length=1, max_length=50_000)
    schema_name: Annotated[str, Field(pattern=r"^[a-z_]+$")] = "invoice"


class InvoiceFields(BaseModel):
    invoice_number: str
    total: float = Field(gt=0)
    currency: Annotated[str, Field(pattern=r"^(EUR|USD|GBP)$")]


class ExtractResponse(BaseModel):
    fields: InvoiceFields
    model: str
    latency_ms: int


# ---- load the model client once, at startup ----

clients: dict = {}


@asynccontextmanager
async def lifespan(app: FastAPI):
    clients["model"] = await connect_model_client()      # one pooled async client
    yield
    await clients["model"].aclose()


app = FastAPI(title="Extraction Gateway", version="1.0.0", lifespan=lifespan)


# ---- the gateway endpoint ----

@app.post("/extract", response_model=ExtractResponse, status_code=200, tags=["extraction"])
async def extract(
    req: ExtractRequest,
    timeout_s: Annotated[float, Query(gt=0, le=30)] = 10.0,
) -> ExtractResponse:
    try:
        raw, meta = await clients["model"].extract(           # async → stays on the loop (ch21)
            document=req.document, schema=req.schema_name, timeout=timeout_s
        )
    except TimeoutError:
        raise HTTPException(status_code=504, detail="Model call timed out")

    # anti-corruption layer: the model's output is untrusted; validate it into the domain type.
    try:
        fields = InvoiceFields.model_validate(raw)            # Pydantic = the semantic guard
    except ValueError as e:
        raise HTTPException(status_code=502, detail=f"Model returned invalid shape: {e}")

    return ExtractResponse(fields=fields, model=meta.model, latency_ms=meta.latency_ms)
```

What this provides without extra work: a 422 on a malformed request (for example `document=""`), an enforced `currency` enum on the way out via `response_model`, an interactive `/docs` page with both schemas, and a machine-readable `/openapi.json` that your Java clients can generate code against. This is the same contract-first flow you would get from springdoc, except that the contract is the code.

```bash
curl -X POST localhost:8000/extract \
  -H 'content-type: application/json' \
  -d '{"document": "INV-42 total 119.00 EUR", "schema_name": "invoice"}'
# {"fields": {"invoice_number":"INV-42","total":119.0,"currency":"EUR"}, "model":"...", "latency_ms":243}
```

---

## Tiered notes

**Senior developer.** Use `Annotated[T, Query(...)]` and `Annotated[T, Path(...)]` rather than the older `q: str = Query(...)` default-value form. `Annotated` keeps the type and the metadata separate, works with the type checker, and is the idiom FastAPI's own docs now lead with. Let `response_model` (or a typed return annotation) define the output; do not hand-build dicts when a Pydantic model is available.

**Operations and platform.** Uvicorn is the ASGI server, the async analogue of Tomcat. In development, use `uvicorn main:app --reload`. In production, run Uvicorn workers under Gunicorn or `uvicorn --workers N` for multi-process scaling: one event loop per worker, so workers provide the CPU parallelism that a single loop cannot (the GIL story, ch19). Put it behind a real proxy, and drain gracefully via the shutdown half of `lifespan`. `/health` should be cheap and should not touch the model.

**Architecture.** FastAPI collapses the DTO, validator, and OpenAPI-schema triad into one source of truth, which is its central architectural bet. The risk mirrors the benefit: because the Pydantic model is the public API contract, a small model edit is a breaking API change. Treat request and response models like published interfaces. Version them, keep `…In` and `…Out` distinct, and never reuse a persistence or ORM model as a wire model, which leaks fields and couples the schema to storage. The async-native interface (ASGI) is also what makes streaming responses and websockets first-class, which is relevant when the gateway grows a streaming-chat endpoint.

**Applied to ML and LLM systems.** An LLM chat endpoint should rarely wait for the full completion and then return it, because a multi-second blank screen harms the user experience. Stream instead: return a `StreamingResponse` with `media_type="text/event-stream"` (SSE) wrapping an async generator that yields each token the moment the model emits it. FastAPI keeps the connection open and flushes each chunk, so the user watches text appear live. This is the same await-on-the-loop discipline as ch21, now on the response side.

```python
import asyncio
from collections.abc import AsyncIterator
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from pydantic import BaseModel

app = FastAPI()


class ChatRequest(BaseModel):
    prompt: str


async def model_tokens(prompt: str) -> AsyncIterator[str]:
    # stand-in for an async LLM client (e.g. `async for tok in client.stream(...)`)
    for tok in f"Echoing: {prompt}".split():
        await asyncio.sleep(0.05)          # the model "thinking" between tokens
        yield tok + " "


async def token_stream(prompt: str) -> AsyncIterator[str]:
    async for tok in model_tokens(prompt):
        yield f"data: {tok}\n\n"           # one SSE event per token
    yield "data: [DONE]\n\n"               # sentinel the client watches for


@app.post("/chat")
async def chat(req: ChatRequest) -> StreamingResponse:
    return StreamingResponse(token_stream(req.prompt), media_type="text/event-stream")
```

---

## Senior reflexes

- When building an endpoint, use a decorator with typed parameters, a Pydantic body, and `response_model`. If you are manually reading `request.json()` and validating by hand, you have skipped the point of the framework.
- When choosing `async def` versus `def`, ask whether the body awaits anything or blocks. If it awaits, use `async def`; if it blocks, use `def` and let FastAPI threadpool it. Never use `async def` around a blocking call.
- To hide a field from the response, use `response_model`, not a manual dict pick.
- To validate model output before it enters your domain, call `Model.model_validate(raw)` in the handler. The anti-corruption layer is a Pydantic call, not a series of `if` checks.
- For startup work (opening a client or pool, warming a cache), use `lifespan` once, not module-level globals and not per-request lazy initialization.

---

## Anti-patterns and gotchas

- Blocking in an `async def` route. A sync DB driver, `time.sleep()`, or a blocking SDK call inside `async def` stalls the entire event loop, and every concurrent request hangs. Tomcat tolerates this; ASGI does not. The fix is to make it `def` (threadpooled) or `await anyio.to_thread.run_sync(...)`.
- Treating type hints as cosmetic. Writing `price: str` to be safe makes the endpoint accept and emit strings. The hint is the parser. Annotate the type you actually mean.
- Reusing the ORM or persistence model as the wire model. This leaks internal fields, couples your API to your storage schema, and breaks clients when you migrate the database. Keep separate Pydantic request and response models.
- Returning secrets because there is no `response_model`. Without it, FastAPI serializes whatever you return, including passwords, internal IDs, and hashes. Always declare the output schema.
- `@app.on_event("startup")`. Deprecated. Use `lifespan`. Old tutorials are full of it.
- Opening a model or DB client per request. This causes connection storms and latency. Open once in `lifespan` and share via app state or DI (ch25).
- Catching Pydantic's 422 and "fixing" the input. The 422 is the contract telling the caller they are wrong. Do not paper over it; surface it.

---

## Practice

1. Gateway with output filtering. Build a `POST /classify` endpoint for an LLM-backed text classifier: a `ClassifyRequest` (`text`, an optional `labels: list[str]`) and a `response_model` `ClassifyResponse` (`label`, `confidence: float` with `Field(ge=0, le=1)`). Add an internal `raw_logits` field to the model's output object and confirm that `response_model` keeps it out of the wire response. Verify the 422 by posting empty `text`.

2. Async versus threadpool, measured. Write two endpoints: one `async def` that runs `await asyncio.sleep(1)`, and one `def` that runs `time.sleep(1)`. Then write a third, an `async def` with a `time.sleep(1)` inside (the bug). Fire 10 concurrent requests at each with `httpx.AsyncClient` and compare total wall-clock time. Explain the results in terms of ch21's event loop.

3. Modular gateway with lifespan. Split the extraction gateway into an `APIRouter` per schema family (`extraction`, `summarization`), mount both under `app.include_router`, and open a shared async model client in `lifespan`. Confirm that `/docs` groups endpoints by `tags` and that shutdown closes the client. Defer the wiring of that client into handlers to dependency injection in the next chapter.

Next: [25. Dependency Injection and App Structure](25-dependency-injection.md)
