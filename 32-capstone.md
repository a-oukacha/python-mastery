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
