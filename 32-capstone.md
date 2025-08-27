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

