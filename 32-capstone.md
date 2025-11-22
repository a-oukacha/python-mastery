# 32. Capstone: An LLM-Backed Microservice, End to End

Every chapter so far taught one tool. This one assembles them into the
service you would actually ship: a production-grade extraction-and-RAG microservice with structured
LLM output, async fan-out, retries, auth, streaming, retrieval, and observability. It is the Spring Boot
service you have built many times, rebuilt idiomatically in Python. This is where the livret stops
being a list of techniques and becomes an architecture.

## The idea

You know how to build a microservice. The skill this chapter exercises is building one in Python,
where the layering, DI, contracts, and observability map cleanly from Spring, and where four things
are genuinely different. The runtime is async-native rather than a thread-per-request pool. The type
hints are a runtime contract, which Pydantic validates rather than only the IDE. DI is lighter, being a
function rather than a container. And one of your dependencies, the LLM, is non-deterministic and
unreliable in ways no database or REST upstream ever is.

We build `extractor-svc`: it ingests a document, retrieves relevant context (embeddings plus cosine,
ch.31), fans out structured-extraction calls to Claude concurrently (ch.21), validates every result
against a Pydantic contract (ch.13), persists to an async repository (ch.26), and streams tokens back
over SSE (ch.29), all behind JWT auth (ch.28), wrapped in a retry/timeout/metrics decorator (ch.09),
observed with structured logs and OpenTelemetry (ch.30), packaged in Docker, and deployed on the kube-vLLM
substrate. It is a worked assembly: not every line, but every load-bearing piece, with the chapter
that owns each decision cited inline.

**Architecture.** The shape that matters is a mostly-deterministic service with a small, bounded LLM core wrapped
in validation, timeouts, and observability. That, rather than "call the model and return the answer," is
what a production LLM service looks like. The intelligence is concentrated where it earns its cost;
everything around it is the reliable distributed-systems engineering you already know.

---

## From Java

Frame the whole service as the Spring Boot microservice you would build, rebuilt idiomatically in
Python. Most of your instincts transfer. A few work against you.

| Concern | Spring Boot (Java) | `extractor-svc` (Python) | Transfers? |
|---|---|---|---|
| HTTP layer | `@RestController` + `@RequestMapping` | FastAPI `@app.post`, `APIRouter` (ch.24) | yes, same model |
| Request/response contract | DTO + Bean Validation `@Valid` | Pydantic `BaseModel` (ch.13), validates at runtime | yes, stronger |
| Dependency injection | `@Autowired`, IoC container, `@Bean` | `Depends(...)`, a function resolved per-request (ch.25) | partially, lighter |
| Service layer | `@Service` bean | a plain class or module, injected via `Depends` | yes |
| Data access | Spring Data `JpaRepository` | async repository over SQLAlchemy 2.x / `asyncpg` (ch.26) | partially, async |
| Concurrency | thread-per-request, `@Async`, `CompletableFuture` | one event loop, `asyncio.TaskGroup` + `Semaphore` (ch.21) | inverted |
| Cross-cutting (retry, metrics) | AOP `@Around`, Resilience4j `@Retry` | a decorator (ch.09), explicit rather than woven | partially, explicit |
| Auth | Spring Security filter chain | a `Depends` that decodes the JWT (ch.28) | yes |
| Streaming | `SseEmitter` / `Flux<ServerSentEvent>` | async generator into `StreamingResponse` (ch.29) | yes |
| Observability | Micrometer + Sleuth, auto-wired | OTel SDK + structured logging, wired by hand (ch.30) | partially, explicit |
| Config | `application.yml` + `@ConfigurationProperties` | `pydantic-settings` `BaseSettings` (ch.13) | yes |
| Packaging | fat JAR + JVM | wheel + uvicorn in a slim image | yes |

The one that bites hardest is concurrency. In Spring, each request runs on its own thread, so a
blocking JDBC call or `RestTemplate` call simply parks that thread and the pool absorbs it. In
FastAPI's async path there is one event loop. A single synchronous blocking call (`time.sleep`,
the blocking `psycopg` driver, `requests.post`) stalls every in-flight request. The Java reflex
of blocking and letting the pool handle it is exactly wrong here. Everything on the hot path must be `await`-ed
or pushed to a thread (ch.19, ch.20). This is the deepest mental rewire in the whole service.

The LLM is not a normal upstream. Your Java reflexes for a flaky REST dependency (timeout,
retry, circuit-breaker) all apply. But the LLM adds failure modes no upstream has: it returns
plausible-but-wrong output that passes a schema check, it is non-deterministic so the same input can
fail then succeed, latency is in seconds rather than milliseconds, and it can refuse. You treat it like an
external bounded context whose representation must never leak into your domain unvalidated (the
Anti-Corruption Layer pattern), except that the external system is now non-deterministic, so the ACL must
also catch the plausible-but-wrong, not just the malformed.

---

## Core mechanics: building the service

### The architecture

```
                         ┌─ CLIENTS: API consumers, internal services ──────────────────────────┐
                         └───────────────────────────────┬──────────────────────────────────────┘
                                                          │ HTTPS + Bearer JWT
┌─ FastAPI APP (ASGI, uvicorn) ch.24 ──────────────────────▼──────────────────────────────────────┐
│                                                                                                  │
│  middleware: OTel trace + structured-log context (ch.30)                                          │
│      ▼                                                                                            │
│  Depends(verify_jwt) ─ auth boundary (ch.28) ─ rejects → 401                                      │
│      ▼                                                                                            │
│  POST /extract  ── Pydantic request model (ch.13) ── 422 on shape violation                       │
│      ▼                                                                                            │
│  Depends(get_service) ── DI: builds ExtractionService with its deps (ch.25)                       │
│      │                                                                                            │
│  ┌───┴─ ExtractionService.run(doc) ────────────────────────────────────────────────────────────┐ │
│  │   1. chunk + embed query, cosine-retrieve top-k context   ← Retrieval (ch.31)                 │ │
│  │   2. async with TaskGroup, Semaphore(N):                   ← Fan-out concurrency (ch.21)       │ │
│  │        for chunk in chunks: tg.create_task(extract_one(chunk))                                 │ │
│  │            └─ @reliable(timeout, retries, metrics)         ← Cross-cutting decorator (ch.09)   │ │
│  │                 └─ Claude: structured output → Pydantic    ← Structured generation (ch.13)     │ │
│  │                      └─ anti-corruption: domain validation ← shape ≠ meaning                   │ │
│  │   3. await repo.save(records)                             ← Async repository (ch.26)           │ │
│  └─────────────────────────────────────────────────────────────────────────────────────────────┘ │
│      ▼                                                                                            │
│  response: Pydantic ExtractResponse  ── OR ──  GET /extract/stream → SSE token stream (ch.29)     │
│      ▼                                                                                            │
│  GET /healthz · GET /metrics  ── liveness + Prometheus (ch.30)                                    │
└──────────────────────────────────┬───────────────────────────────────────────────────────────────┘
                                    │ OpenAI-compatible / Anthropic SDK
┌─ MODEL ACCESS ─────────────────────▼──────────────────────────────────────────────────────────────┐
│  Claude via Anthropic SDK (AsyncAnthropic)  ·  embeddings + self-hosted models on kube-vLLM         │
│  (companion livret: ../kube-vllm-home/) fronted by a gateway (../llm-architecture-patterns-home/)   │
└────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

Every box cites the chapter that governs it. Read top to bottom: a request crosses the auth boundary,
is validated into a typed object, flows into a service assembled by DI, fans out to the LLM under
concurrency control, is validated again at the domain boundary, persists, and then returns or streams.

### 1. The contracts: Pydantic in, Pydantic out (ch.13)

The schema is the integration contract. Define request, response, and the extracted-record shape
the LLM must produce. `pydantic-settings` carries config the same way Spring's
`@ConfigurationProperties` does.

```python
# contracts.py
from __future__ import annotations
from decimal import Decimal
from pydantic import BaseModel, Field, field_validator
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="EXTRACTOR_", env_file=".env")
    model_id: str = "claude-opus-4-8"          # current Claude model (ch.13 / claude-api)
    max_concurrency: int = 8                    # Semaphore width for LLM fan-out
    llm_timeout_s: float = 30.0
    llm_retries: int = 2
    database_url: str
    jwt_secret: str
    jwt_audience: str = "extractor-svc"


class ExtractRequest(BaseModel):
    document_id: str
    text: str = Field(min_length=1, max_length=200_000)
    query: str = Field(default="extract all line items")


class LineItem(BaseModel):
    """The typed value we force the model to produce — the boundary contract (ch.03 of patterns)."""
    description: str
    quantity: int = Field(ge=1)
    unit_price: Decimal = Field(ge=0)
    total: Decimal = Field(ge=0)

    @field_validator("total")
    @classmethod
    def total_matches(cls, v: Decimal, info) -> Decimal:
        # SEMANTIC validation the JSON Schema can't express — the anti-corruption layer.
        qty, unit = info.data.get("quantity"), info.data.get("unit_price")
        if qty is not None and unit is not None and v != qty * unit:
            raise ValueError(f"total {v} != quantity*unit_price {qty * unit}")
        return v


class ExtractResponse(BaseModel):
    document_id: str
    items: list[LineItem]
    chunks_processed: int
    model_id: str
```

**Senior developer.** The field validator is the load-bearing line. Strict structured output guarantees shape; this
guarantees meaning. A model can return `{"quantity": 3, "unit_price": 10, "total": 999}`: valid
JSON, wrong arithmetic. Spring's `@Valid` plus a custom `ConstraintValidator` is the exact analogue, and
you would reach for it for the same reason. Never trust an external representation into your domain on
shape alone.

### 2. The cross-cutting decorator: retry, timeout, metrics (ch.09)

This is Resilience4j's `@Retry` plus `@TimeLimiter` plus Micrometer, done as a Python decorator. It is explicit
rather than AOP-woven, so you can read exactly what wraps the call.

```python
# reliability.py
import asyncio, functools, logging, time
from typing import Awaitable, Callable, TypeVar
from prometheus_client import Counter, Histogram

T = TypeVar("T")
log = logging.getLogger("extractor")

LLM_LATENCY = Histogram("llm_call_seconds", "LLM call latency", ["outcome"])
LLM_CALLS = Counter("llm_calls_total", "LLM calls", ["outcome"])


def reliable(*, timeout_s: float, retries: int) -> Callable[[Callable[..., Awaitable[T]]], Callable[..., Awaitable[T]]]:
    """Timeout + bounded retry + metrics for an async LLM call (ch.09 decorator, ch.21 timeout)."""
    def decorator(fn: Callable[..., Awaitable[T]]) -> Callable[..., Awaitable[T]]:
        @functools.wraps(fn)
        async def wrapper(*args, **kwargs) -> T:
            last_exc: Exception | None = None
            for attempt in range(retries + 1):
                start = time.perf_counter()
                try:
                    async with asyncio.timeout(timeout_s):      # ch.21 — structured timeout
                        result = await fn(*args, **kwargs)
                    LLM_LATENCY.labels("ok").observe(time.perf_counter() - start)
                    LLM_CALLS.labels("ok").inc()
                    return result
                except (asyncio.TimeoutError, TransientLLMError) as exc:
                    LLM_LATENCY.labels("error").observe(time.perf_counter() - start)
                    LLM_CALLS.labels("error").inc()
                    last_exc = exc
                    backoff = min(2 ** attempt, 8) + (0.1 * attempt)  # exp backoff + jitter
                    log.warning("llm call failed, retrying", extra={
                        "attempt": attempt, "backoff_s": backoff, "error": str(exc)})
                    if attempt < retries:
                        await asyncio.sleep(backoff)
            assert last_exc is not None
            raise last_exc
        return wrapper
    return decorator


class TransientLLMError(Exception):
    """Wraps 429 / 5xx / overloaded — the retryable class. A 4xx or a refusal is NOT this."""
```

**Reflex.** Retry the transient, never the permanent. For a 429, a 529 overloaded, or a timeout, retry with
backoff and jitter. For a 400 (bad request), a 401, or a `stop_reason == "refusal"`, do not retry, because the
same input will fail identically and you will burn budget and latency. This is the Java reflex of
classifying before you retry, applied directly, with one new permanent class: the refusal.

### 3. The LLM call: structured output and anti-corruption (ch.13)

The bounded core. Force a typed object out of the model, and validate shape and meaning. The Anthropic
SDK's `AsyncAnthropic` client and `messages.parse()` do the structured-output work.

```python
# extraction.py
import anthropic
from anthropic import AsyncAnthropic
from contracts import LineItem, Settings
from reliability import reliable, TransientLLMError


class ItemList(anthropic.BaseModel):  # the strict-output schema the API enforces
    items: list[LineItem]


class LLMExtractor:
    def __init__(self, client: AsyncAnthropic, settings: Settings):
        self.client, self.s = client, settings

    async def extract_one(self, chunk: str, context: str) -> list[LineItem]:
        # the decorator is applied at call-construction so per-instance settings flow in
        return await reliable(timeout_s=self.s.llm_timeout_s, retries=self.s.llm_retries)(
            self._call
        )(chunk, context)

    async def _call(self, chunk: str, context: str) -> list[LineItem]:
        try:
            resp = await self.client.messages.parse(
                model=self.s.model_id,
                max_tokens=4096,
                system=(
                    "Extract every line item from the document fragment. "
                    "Use the retrieved context only to disambiguate. "
                    "Return nothing for fragments with no line items."
                ),
                messages=[{"role": "user",
                           "content": f"<context>{context}</context>\n<fragment>{chunk}</fragment>"}],
                output_format=ItemList,          # strict structured output (ch.13)
            )
        except anthropic.APIStatusError as exc:
            if exc.status_code in (429, 529) or exc.status_code >= 500:
                raise TransientLLMError(str(exc)) from exc   # retryable
            raise                                            # 4xx → permanent, bubble up
        # refusal is a permanent stop — don't retry, surface it
        if resp.stop_reason == "refusal":
            raise PermissionError(f"model refused: {resp.stop_details}")
        # resp.parsed_output is a validated ItemList — the field_validator already
        # ran the SEMANTIC anti-corruption check on every LineItem.total.
        return resp.parsed_output.items
```

**Architecture.** There are two validation layers by design: the API guarantees shape (strict output, no parse failures),
and the Pydantic `field_validator` guarantees meaning (the ACL). Never collapse them. Strict mode cannot
express "total must equal quantity times unit_price," and a syntactically perfect object can still be
business-wrong.

### 4. Retrieval: embeddings and cosine top-k (ch.31)

Before extraction, retrieve the most relevant context. A small, dependency-light cosine search over
embeddings is the retrieval step that turns a blind extraction into a grounded one.

```python
# retrieval.py
import numpy as np
from anthropic import AsyncAnthropic   # or a kube-vLLM-served embedding model

class Retriever:
    def __init__(self, embed_client, corpus_vecs: np.ndarray, corpus_texts: list[str]):
        self.embed = embed_client
        self.vecs = corpus_vecs                      # (N, d), L2-normalized at index time
        self.texts = corpus_texts

    async def top_k(self, query: str, k: int = 5) -> list[str]:
        q = await self._embed(query)                 # (d,), normalized
        scores = self.vecs @ q                        # cosine == dot on normalized vectors (ch.31)
        idx = np.argpartition(-scores, k)[:k]         # top-k without full sort — O(N)
        idx = idx[np.argsort(-scores[idx])]           # order the k
        return [self.texts[i] for i in idx]
```

**Senior developer.** Cosine similarity is a normalized dot product: normalize once at index time and retrieval is a
single matrix-vector multiply, vectorized by NumPy (ch.04 mechanical sympathy). `argpartition` gets
top-k in O(N) instead of sorting all N. This is the ML-pipeline idiom: push the loop into NumPy, never
write the Python `for` over vectors.

### 5. The service layer and async fan-out (ch.21)

The orchestration. `TaskGroup` is structured concurrency: if one task fails, the group cancels the
rest and propagates the failure, leaving no orphaned coroutines. The `Semaphore` bounds in-flight LLM calls so you do not
overload your rate limit or the vLLM backend.

```python
# service.py
import asyncio
from contracts import ExtractRequest, ExtractResponse, LineItem, Settings

def chunk_text(text: str, size: int = 4000) -> list[str]:
    return [text[i:i + size] for i in range(0, len(text), size)]


class ExtractionService:
    def __init__(self, extractor, retriever, repo, settings: Settings):
        self.extractor, self.retriever, self.repo, self.s = extractor, retriever, repo, settings

    async def run(self, req: ExtractRequest) -> ExtractResponse:
        chunks = chunk_text(req.text)
        context = "\n".join(await self.retriever.top_k(req.query))     # ch.31
        sem = asyncio.Semaphore(self.s.max_concurrency)                # ch.21 — bound the fan-out

        async def extract_guarded(chunk: str) -> list[LineItem]:
            async with sem:                                           # only N concurrent LLM calls
                return await self.extractor.extract_one(chunk, context)

        results: list[list[LineItem]] = []
        async with asyncio.TaskGroup() as tg:                        # ch.21 — structured concurrency
            tasks = [tg.create_task(extract_guarded(c)) for c in chunks]
        for t in tasks:
            results.extend(t.result())

        items = results
        await self.repo.save(req.document_id, items)                 # ch.26 — async repository
        return ExtractResponse(
            document_id=req.document_id, items=items,
            chunks_processed=len(chunks), model_id=self.s.model_id,
        )
```

Use `TaskGroup`, not `gather`. `asyncio.gather` leaves sibling tasks running when one raises, so you
leak coroutines and the work keeps spending. `TaskGroup` (Python 3.11+) cancels the siblings and
raises an `ExceptionGroup`, the structured-concurrency guarantee Java's `StructuredTaskScope` gives
you. For a capstone service, always reach for `TaskGroup`.

### 6. The async repository (ch.26)

Spring Data `JpaRepository`, async. Every call is `await`-ed against an async driver, since the blocking
JDBC reflex would stall the loop.

```python
# repo.py
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import insert

class LineItemRepository:
    def __init__(self, session_factory):           # async_sessionmaker, injected
        self.session_factory = session_factory

    async def save(self, document_id: str, items: list) -> None:
        async with self.session_factory() as session:      # ch.18 — async context manager
            async with session.begin():                     # transaction; commits on exit
                await session.execute(insert(line_items_table), [
                    {"document_id": document_id, **i.model_dump()} for i in items
                ])
```

### 7. Wiring: FastAPI app, DI, auth, SSE, health (ch.24, 25, 28, 29, 30)

The composition root. `Depends` is the IoC container, a function resolved per request. Auth is a
`Depends` that decodes the JWT and rejects on failure. SSE is an async generator wrapped in
`StreamingResponse`.

```python
# main.py
import json, jwt
from fastapi import FastAPI, Depends, HTTPException, Request, Response
from fastapi.responses import StreamingResponse
from prometheus_client import generate_latest, CONTENT_TYPE_LATEST
from contracts import ExtractRequest, ExtractResponse, Settings
from service import ExtractionService

app = FastAPI(title="extractor-svc")
settings = Settings()                                # pydantic-settings (ch.13)

# ── Auth boundary (ch.28) — a Depends, like a Spring Security filter ──────────────
async def verify_jwt(request: Request) -> dict:
    auth = request.headers.get("authorization", "")
    if not auth.startswith("Bearer "):
        raise HTTPException(401, "missing bearer token")
    try:
        return jwt.decode(auth[7:], settings.jwt_secret,
                          algorithms=["HS256"], audience=settings.jwt_audience)
    except jwt.PyJWTError as exc:
        raise HTTPException(401, f"invalid token: {exc}") from exc

# ── DI (ch.25) — assemble the service per request; deps wired here, the composition root ──
async def get_service() -> ExtractionService:
    return app.state.service                          # built once at startup (see lifespan)

# ── Endpoints ─────────────────────────────────────────────────────────────────────
@app.post("/extract", response_model=ExtractResponse)
async def extract(req: ExtractRequest,
                  _claims: dict = Depends(verify_jwt),       # auth runs first
                  svc: ExtractionService = Depends(get_service)) -> ExtractResponse:
    return await svc.run(req)                                # 422 auto on bad request shape (ch.13)

@app.post("/extract/stream")
async def extract_stream(req: ExtractRequest,
                         _claims: dict = Depends(verify_jwt),
                         svc: ExtractionService = Depends(get_service)) -> StreamingResponse:
    async def event_source():                               # SSE token stream (ch.29)
        async with svc.extractor.client.messages.stream(
            model=settings.model_id, max_tokens=4096,
            messages=[{"role": "user", "content": req.text[:8000]}],
        ) as stream:
            async for text in stream.text_stream:           # ch.21 async iteration (ch.17)
                yield f"data: {json.dumps({'delta': text})}\n\n"
        yield "data: [DONE]\n\n"
    return StreamingResponse(event_source(), media_type="text/event-stream")

@app.get("/healthz")
async def healthz() -> dict:                                # liveness (ch.30) — cheap, no deps
    return {"status": "ok", "model": settings.model_id}

@app.get("/metrics")
async def metrics() -> Response:                            # Prometheus scrape (ch.30)
    return Response(generate_latest(), media_type=CONTENT_TYPE_LATEST)
```

**Senior developer.** The `Depends` chain reads top-down exactly like a Spring filter chain into controller into service: auth
first, then DI of the service. But there is no container scanning classpaths; `get_service` is a
plain function returning a plain object you assembled yourself. The wiring is visible, which is the
Python preference for explicit over implicit.

---

## In practice

**Lifespan and the composition root.** Build expensive, shared dependencies once at startup, not
per-request. The `lifespan` context manager is FastAPI's `@PostConstruct` plus `@PreDestroy`.

```python
from contextlib import asynccontextmanager
from anthropic import AsyncAnthropic
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor

@asynccontextmanager
async def lifespan(app: FastAPI):
    client = AsyncAnthropic()                    # one client, connection-pooled, shared
    app.state.service = ExtractionService(
        extractor=LLMExtractor(client, settings),
        retriever=load_retriever(settings),       # embeddings loaded once
        repo=LineItemRepository(make_session_factory(settings.database_url)),
        settings=settings,
    )
    yield                                         # ── app serves requests here ──
    await client.close()

app = FastAPI(lifespan=lifespan)
FastAPIInstrumentor.instrument_app(app)          # OTel auto-spans every request (ch.30)
```

**Docker.** A slim, non-root image; uvicorn with multiple workers behind the loop.

```dockerfile
FROM python:3.12-slim
WORKDIR /app
RUN pip install --no-cache-dir uv
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev
COPY . .
RUN useradd -m app && chown -R app /app
USER app
EXPOSE 8000
CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

**On the kube-vLLM substrate.** `extractor-svc` is a stateless Deployment. Point embeddings (and any
self-hosted extraction model) at the vLLM service from the companion **[kube-vLLM](../kube-vllm-home/)**
livret over its OpenAI-compatible endpoint, and front external Claude calls through the gateway from
**[LLM Architecture Patterns](../llm-architecture-patterns-home/)**. `/healthz` is the liveness and readiness
probe, `/metrics` is scraped by Prometheus, and HPA scales on RPS or latency. The service is the
application layer; those two livrets are the substrate and the architecture it runs on.

---

## Tiered notes

**Senior developer.** The `from __future__ import annotations` and Pydantic combination means your type hints
are simultaneously the IDE contract, the OpenAPI schema, and the runtime validator, three jobs that one
Java codebase splits across DTOs, Swagger annotations, and Bean Validation. Lean into it: model the
domain once in Pydantic and let FastAPI derive the rest. Keep the LLM call pure, taking an input chunk and
context and returning a list of records, so it is easy to unit-test with a stubbed client.

**Operations and platform.** Track `llm_calls_total{outcome}` and `llm_call_seconds` as SLIs (from
the decorator), along with the schema-validation failure rate. A rising validation-failure rate is an early
warning of model drift or an upstream input change before it shows up as bad data. Set per-request
LLM timeouts well below your ingress timeout so a slow model fails cleanly inside the request rather
than hanging the connection. Run uvicorn workers at roughly the number of CPU cores; the async loop handles concurrency
within a worker, while workers handle parallelism across cores (ch.19, where the GIL is why you need both).

**Architecture.** The architecture's load-bearing decision is that the LLM is a bounded, validated core,
not the spine. Retrieval, validation, persistence, and observability are deterministic; only
`extract_one` is non-deterministic, and it is wrapped in a timeout, a retry, and two validation layers.
If your design has the model deciding control flow or writing straight to the domain, you have inverted
it. Version the extraction schema like an API contract (ch.14), because it is a contract between the model,
your code, and the domain; when it drifts, both the prompt and every downstream consumer break.

**Applied to ML and LLM systems.** The whole service rests on one stance: the LLM is an unreliable,
non-deterministic, costly dependency, so wrap it like one. The reliability spine is a single
`safe_extract`: bound concurrency with a `Semaphore`, cap latency with `asyncio.timeout`, validate the
reply with Pydantic at the boundary, count tokens for cost, and on any failure return a typed
degraded result instead of throwing. This is graceful degradation, not a 500. The fan-out keeps producing
partial answers while one chunk falls back.

```python
import asyncio, logging
from anthropic import AsyncAnthropic           # claude-api skill: messages API, model claude-opus-4-8
from contracts import LineItem, ItemList       # Pydantic boundary contract (ch.13)

log = logging.getLogger("extractor")
_sem = asyncio.Semaphore(8)                     # bounded concurrency — protect the rate limit

async def safe_extract(client: AsyncAnthropic, chunk: str, *, timeout_s: float = 20.0) -> ItemList:
    """Never raises: degrades to an empty (typed) result on timeout/refusal/validation failure."""
    try:
        async with _sem:                                       # cap in-flight LLM calls
            async with asyncio.timeout(timeout_s):             # circuit-breaker's inner guard (ch.21)
                resp = await client.messages.parse(            # structured output → strict schema
                    model="claude-opus-4-8", max_tokens=4096,
                    messages=[{"role": "user", "content": chunk}],
                    output_format=ItemList,                    # Pydantic validates shape AND meaning
                )
        if resp.stop_reason == "refusal":                      # a refusal is permanent — don't retry
            raise PermissionError(resp.stop_details)
        usage = resp.usage                                     # token/cost metric for the SLI
        log.info("extract ok", extra={"in": usage.input_tokens, "out": usage.output_tokens})
        return resp.parsed_output                              # validated ItemList
    except (asyncio.TimeoutError, PermissionError, ValueError) as exc:
        log.warning("extract degraded", extra={"error": str(exc)})
        return ItemList(items=[])                              # typed fallback — the caller keeps going
```

---

## Senior reflexes

- The first move on any LLM endpoint is to define the Pydantic output schema before the prompt. The
  schema clarifies what you actually need and collapses "parse the reply" into one strict call.
- A smell is `asyncio.gather` in a service. Reach for `TaskGroup`, because you want sibling cancellation and
  an `ExceptionGroup`, not leaked coroutines.
- A smell is a blocking call on the async path (`requests`, `time.sleep`, a sync DB driver). One stalls
  the whole loop. Either `await` it, or use `run_in_executor` (ch.20).
- When the JSON sometimes fails to parse, you are prompt-and-parsing. Move to strict
  structured output, where parse failures are a solved problem.
- When bad data lands despite a passing schema, your semantic validator is missing. Shape
  passed; nothing checked meaning. Add the `field_validator` (ACL).
- For a flaky LLM, classify the error first. Transient errors (429/529/5xx/timeout) get a retry with
  backoff and jitter. Permanent errors (4xx/refusal) surface and are never retried.
- For shared expensive deps, build them once in `lifespan` and inject via `Depends`, never
  per-request.

---

## Anti-patterns and gotchas

- Blocking the event loop. The single most common Java-to-Python production incident. A sync DB
  driver or `requests.post` on the async path stalls every concurrent request. Use async drivers
  everywhere on the hot path.
- Unbounded fan-out. `TaskGroup` over 10,000 chunks with no `Semaphore` will drive your rate
  limit and the vLLM backend into 429s. Always bound concurrency.
- Retrying the permanent. Retrying a 400 or a refusal wastes budget and latency and never
  succeeds. Classify before you retry.
- Trusting shape for meaning. Accepting a strict-output object straight into the domain is unsafe. A
  schema-valid record can be arithmetically or referentially wrong. Layer a semantic validator.
- No ceiling on retries. Re-asking forever on validation failure spins a runaway document.
  Bound retries, then dead-letter or surface.
- `Depends` doing real work at import time. Heavy init in a dependency function runs per
  request. Hoist it to `lifespan`.
- A catch-all `except Exception` swallowing `CancelledError`. On the async path this breaks
  `TaskGroup` cancellation and timeouts (ch.21). Let cancellation propagate.
- Secrets in the image or logs. The JWT secret and API key come from the environment or a secrets manager, never
  baked in; never log the token or the full prompt at INFO (ch.30).

---

## Practice

1. **Add a circuit breaker (ch.09, ch.21).** Extend `@reliable` so that after M consecutive
   `TransientLLMError`s it opens for a cooldown window and fast-fails with a 503 (without calling the
   model), then half-opens to probe recovery. Expose breaker state as a metric. Compare your design to
   Resilience4j's `CircuitBreaker`: what is the same, and what is idiomatically different in Python?

2. **Make the repository idempotent (ch.26).** A retried request must not double-insert line items.
   Add an idempotency key (for example, `document_id` plus a content hash) and an upsert (`ON CONFLICT DO NOTHING`)
   so the same `/extract` call run twice yields one set of rows. Write an async test that fires the
   same request concurrently with a `TaskGroup` and asserts a single insert.

3. **Stream validated structured output (ch.13, ch.29).** The SSE endpoint currently streams raw
   tokens. Build a variant that streams completed, validated `LineItem`s as they are parsed from a
   fan-out: each `extract_one` that finishes emits its validated items as an SSE event, so the client
   sees results progressively. Bound concurrency, handle one chunk's failure without killing the
   stream, and end with a summary event. This is the capstone of the capstone: structured generation,
   async fan-out, validation, and streaming, composed.

---

You have finished the livret. You started at [the runtime mental
model](00-runtime-mental-model.md) and ended building a production LLM microservice that exercises the
whole series: contracts (ch.13), DI (ch.25), async fan-out (ch.21), reliability (ch.09), the async
data layer (ch.26), streaming (ch.29), auth (ch.28), retrieval (ch.31), and observability (ch.30), the
Spring Boot service you knew, rebuilt the Python way. From here, the craft layer connects to its
two companions: the architecture patterns you are implementing live in
**[LLM Architecture Patterns](../llm-architecture-patterns-home/)**, and the serving substrate this
service runs on lives in **[kube-vLLM](../kube-vllm-home/)**. Three livrets, one stack: the language,
the architecture, the infrastructure. Back to the **[map](README.md)**.
