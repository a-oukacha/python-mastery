# 29. Async Workloads and Messaging

In Spring, doing work later or elsewhere is a JVM thread-pool reflex: `@Async`, `@Scheduled`, a `@RabbitListener`. Python has no JVM-style in-process worker culture. The GIL (ch. 19) means a thread pool will not give you parallel CPU, and a single Uvicorn worker dies along with its background tasks. So you reach for an out-of-process broker earlier than you would in Java. The decision is not thread pool versus queue; it is in-process fire-and-forget, which is cheap but dies with the process, versus a distributed task queue, which is Celery plus a broker. The point is to learn exactly where the first stops being safe.

## The idea

Work that outlives the request, such as sending an email, indexing a document, or running a 90-second
LLM extraction, must leave the request and response path. You have two tiers:

- **In-process** (`BackgroundTasks`): runs after the response is sent, inside the same Uvicorn worker.
  It needs no infrastructure but offers no durability, no retries, and no parallelism across machines.
- **Out-of-process** (Celery plus a broker): a separate fleet of worker processes pulls tasks off a
  message broker (RabbitMQ or Redis), runs them, and stores results in a result backend. It is durable,
  retriable, and horizontally scalable, the Python equivalent of `@Async`, JMS, and Quartz combined
  into one tool.

There is also a third axis: pushing results back to the client while work runs, through Server-Sent
Events (`StreamingResponse`) and WebSockets, the machinery behind streaming LLM tokens to a browser.

---

## From Java

| Java / Spring | Python | Where it breaks |
|---|---|---|
| `@Async` on a method + `ThreadPoolTaskExecutor` | `BackgroundTasks.add_task(...)` | Python's is in-process and dies with the worker; the GIL means no CPU parallelism (ch. 19) |
| `@Scheduled(cron=...)` | Celery beat scheduler | no in-JVM equivalent; beat is a separate process publishing to the broker |
| JMS / `@RabbitListener` / `@KafkaListener` | Celery worker (consumes broker) or raw `aio-pika`/`aiokafka` | Celery hides the consumer; for event consumption you often drop to a raw client |
| `CompletableFuture<T>` result | Celery `AsyncResult` (poll `.ready()` / `.get()`) | result lives in a separate backend (Redis/DB), not in-process memory |
| `@Retryable` (Spring Retry) | `@app.task(autoretry_for=..., retry_backoff=True)` | retry config lives on the task, executed by the worker, not the caller |
| `DeferredResult` / SSE emitter | `StreamingResponse` (SSE) | async generator, not a callback emitter |
| `@ServerEndpoint` / STOMP WebSocket | `@app.websocket` + `await ws.send_text()` | per-connection coroutine, manual broadcast (no STOMP broker built in) |

**Where the analogy breaks hardest.** In Spring, `@Async` backed by a bounded
`ThreadPoolTaskExecutor` is a legitimate production pattern for medium-weight work, because the JVM
thread pool survives, scales, and is observable. The naive Python equivalent, `BackgroundTasks` or a
bare `asyncio.create_task`, is fire-and-forget with no safety net: it shares the request's process, is
not retried, is not durable, and vanishes on deploy, restart, or crash. The work you would comfortably
hand to `@Async` in Java is work you hand to Celery in Python.

---

## Core mechanics

### Tier 1: `BackgroundTasks` (in-process, after the response)

`BackgroundTasks` runs your callable after the response is flushed, in the same process. It suits
best-effort side effects such as an audit log, a cache warm, or a fire-and-forget notification.

```python
from fastapi import BackgroundTasks, FastAPI

app = FastAPI()

def write_audit(user_id: str, action: str) -> None:
    # Sync function: runs in a threadpool. An async def runs on the event loop.
    with open("audit.log", "a") as f:
        f.write(f"{user_id} {action}\n")

@app.post("/extract")
async def extract(user_id: str, bg: BackgroundTasks):
    bg.add_task(write_audit, user_id, "extract_requested")  # queued, runs post-response
    return {"status": "accepted"}   # response returns NOW; audit runs after
```

The limits matter, because this is not durable:

- It runs in the same Uvicorn worker. A crash, SIGTERM, or deploy mid-task loses the task.
- An exception inside the task is logged and swallowed, with no retry.
- Long or CPU-bound work blocks that worker's capacity, because sync tasks consume the threadpool
  (ch. 20).
- Use it for best-effort side effects under one second, and not for anything you would be paged about
  if it silently did not happen.

### Tier 2: Celery (distributed task queue)

There are three moving parts: the app (configuration), the task (a decorated function), and the worker
(a separate process). The broker carries the message, and the result backend stores the outcome.

```python
# celery_app.py
from celery import Celery

celery = Celery(
    "rag_jobs",
    broker="amqp://guest@localhost//",        # RabbitMQ (AMQP). Redis: "redis://localhost:6379/0"
    backend="redis://localhost:6379/1",       # result backend — separate from in-proc memory
)
celery.conf.update(
    task_acks_late=True,                # ack AFTER success → survives a worker crash mid-task
    task_reject_on_worker_lost=True,    # requeue if the worker dies
    result_expires=3600,                # don't leak results forever
)
```

```python
# tasks.py
from celery_app import celery
from .rag import run_extraction   # your slow LLM call

@celery.task(
    bind=True,                          # gives `self` → access to self.retry, self.request.id
    autoretry_for=(TimeoutError, ConnectionError),
    retry_backoff=True,                 # exponential backoff between retries
    retry_backoff_max=120,
    retry_jitter=True,                  # add randomness → avoid thundering herd
    max_retries=5,
    acks_late=True,
)
def extract_document(self, doc_id: str) -> dict:
    # IDEMPOTENCY: this may run more than once (retry, redelivery). Make it safe to repeat.
    return run_extraction(doc_id)       # whatever this returns lands in the result backend
```

Calling the task, the producer side, in your FastAPI endpoint:

```python
# main.py
from fastapi import FastAPI
from celery.result import AsyncResult
from .tasks import extract_document
from .celery_app import celery

app = FastAPI()

@app.post("/jobs")
def submit(doc_id: str):
    async_result = extract_document.delay(doc_id)       # .delay() = shorthand for apply_async
    # .apply_async() when you need options: countdown=, eta=, queue=, priority=
    return {"job_id": async_result.id}                  # hand the client a polling handle

@app.get("/jobs/{job_id}")
def status(job_id: str):
    res = AsyncResult(job_id, app=celery)
    if not res.ready():
        return {"status": res.status}                   # PENDING / STARTED / RETRY
    if res.failed():
        return {"status": "FAILURE", "error": str(res.result)}
    return {"status": "SUCCESS", "result": res.result}  # res.get() blocks — DON'T in an endpoint
```

```bash
# Start the worker fleet (a SEPARATE process from your API):
celery -A tasks worker --loglevel=info --concurrency=4
# Periodic tasks (the @Scheduled / Quartz equivalent) — yet another process:
celery -A tasks beat --loglevel=info
# Live inspection (Flower web UI, or the CLI):
celery -A tasks inspect active
```

Never call `res.get()`, which blocks, inside a request handler. Doing so turns an async job back into a
synchronous one and ties up a worker for the full duration. Poll with `.ready()`, or push via SSE or
WebSocket (below).

### Tier 3: pushing results back through SSE and WebSocket

SSE is one-way, server to client, over plain HTTP, with automatic reconnect, and is the right tool for
streaming LLM tokens and job progress:

```python
import asyncio, json
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

async def token_stream(prompt: str):
    async for token in llm_stream(prompt):              # your async LLM client
        yield f"data: {json.dumps({'token': token})}\n\n"   # SSE frame: "data: ...\n\n"
    yield "event: done\ndata: {}\n\n"

@app.get("/chat/stream")
async def chat_stream(prompt: str):
    return StreamingResponse(token_stream(prompt), media_type="text/event-stream")
```

A WebSocket is bidirectional, for when the client also sends, as in interactive chat or cancel
signals:

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

@app.websocket("/ws/chat")
async def ws_chat(ws: WebSocket):
    await ws.accept()
    try:
        while True:
            prompt = await ws.receive_text()
            async for token in llm_stream(prompt):
                await ws.send_text(token)
            await ws.send_json({"event": "done"})
    except WebSocketDisconnect:
        pass    # client left mid-stream — stop generating, free the slot
```

---

## In practice

Consider an LLM-backed extraction and RAG service. A user uploads a 200-page contract, and the service
must run a multi-stage RAG extraction (chunk, embed, retrieve, LLM extract, validate) that takes 60 to
120 seconds, far too long for a single request. The chat endpoint must also stream the model's answer
token by token to the browser. This is the canonical async-workload shape.

```
 POST /jobs ──▶ FastAPI ──delay(doc_id)──▶ [RabbitMQ broker] ──▶ Celery worker fleet
     │                                                                   │ run_extraction()
     │ {job_id}                                                          │ (retry on TimeoutError,
     ▼                                                                   │  idempotent on doc_id)
  client polls GET /jobs/{id} ◀── AsyncResult(id) ◀── [Redis result backend] ◀──┘
     │  (or subscribes to SSE for live progress)
     ▼
  status: SUCCESS → {entities:[...], relations:[...]}

 Streaming chat:  GET /chat/stream ──▶ StreamingResponse ──SSE frames──▶ browser EventSource
```

The dispatch and polling endpoint, with idempotency and a progress channel:

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from celery.result import AsyncResult
import asyncio, json

from .tasks import extract_document
from .celery_app import celery

app = FastAPI()

@app.post("/jobs", status_code=202)        # 202 Accepted — the REST verb for "queued"
def submit(doc_id: str):
    # Idempotency key: reuse the doc_id as the Celery task_id so a duplicate submit
    # collapses onto the same job instead of running the extraction twice.
    extract_document.apply_async(args=[doc_id], task_id=f"extract:{doc_id}")
    return {"job_id": f"extract:{doc_id}"}

@app.get("/jobs/{job_id}/stream")
async def stream_progress(job_id: str):
    async def events():
        res = AsyncResult(job_id, app=celery)
        while not res.ready():
            yield f"data: {json.dumps({'status': res.status})}\n\n"
            await asyncio.sleep(1)          # poll the backend, push to the browser
        payload = {"status": res.status, "result": res.result if res.successful() else None}
        yield f"data: {json.dumps(payload)}\n\n"
    return StreamingResponse(events(), media_type="text/event-stream")
```

**Senior developer.** Stream the job's progress over SSE so the browser never polls a REST endpoint in
a tight loop. One long-lived connection replaces N requests, and `EventSource` reconnects
automatically. For the LLM answer itself, stream tokens directly through the `token_stream` shown
above: time to first token is the user-experience metric that matters, and SSE delivers tokens the
instant the model emits them. (Cross-links: LLM Architecture Patterns ch. 11 on orchestration and
durable execution; ch. 21 on asyncio; ch. 24 on FastAPI.)

### RabbitMQ versus Kafka: queue versus log

Celery's broker is usually RabbitMQ or Redis, but the deeper architectural choice is between a message
broker and an event log:

| | RabbitMQ (queue) | Kafka (log) |
|---|---|---|
| Model | message is *consumed and removed* | append-only log; messages *retained*, re-readable |
| Java analogy | JMS / `@RabbitListener` | `@KafkaListener` |
| Best for | task dispatch, RPC, work distribution (Celery's home) | event streaming, replay, multiple independent consumers, audit |
| Delivery | competing consumers split the queue | each consumer group reads the whole partition |
| Ordering | per-queue, weak under concurrency | strong per-partition |
| Reach for it | "do this job once, somewhere" | "this *happened*; many things care; I may replay" |

**Architecture.** Celery and RabbitMQ are the right tool for commands such as "extract this doc."
Kafka is the right substrate for events such as "a doc was extracted" that fan out to many consumers
and may need replay, including analytics, a search indexer, and an audit trail. They coexist: Celery
runs the job, then publishes a domain event to Kafka. Do not force every async workload through Celery,
because an event is not a task. (Cross-link: LLM Architecture Patterns ch. 10 on event-driven design
and sagas.)

### Saga and outbox at a high level

There are two distributed-systems patterns you will recognize from Java:

- **Saga:** a long-running transaction split into local steps, each with a compensating action on
  failure, with no distributed 2PC. Celery's `chain`, `group`, and `chord` express the happy path,
  while the compensations are tasks you trigger in the error handler. (LLM Architecture Patterns
  ch. 10.)
- **Outbox:** to publish an event and commit a database row atomically, write the event to an `outbox`
  table in the same transaction, then have a relay task ship it to the broker. This solves the
  dual-write problem, since you cannot atomically commit a database row and a broker message. It is
  identical to the Spring and Debezium outbox pattern.

---

## Tiered notes

**Senior developer.** Make every Celery task idempotent, because it will run more than once through
`acks_late` redelivery, retries, and at-least-once brokers. Key off a stable business id such as the
`doc_id`, check whether the work is already done first, and use an idempotency key as the `task_id` so
that duplicate submissions collapse. Keep task arguments small and serializable, passing ids rather
than objects or ORM instances, because they are JSON-encoded onto the broker. Pass a primary key and
let the worker re-fetch.

**Operations and platform.** Celery is three deployables, not one: the API, the worker fleet
(`celery worker`), and beat (`celery beat`). They scale independently. The worker is where your CPU- or
GPU-bound extraction lives, so size and autoscale it on queue depth rather than request rate. Monitor
with Flower, or export queue length, task latency, and retry and failure counts to Prometheus (ch. 30).
Set `result_expires`, or Redis becomes a slow memory leak. Configure a dead-letter queue so that poison
messages do not loop forever. For SSE and WebSocket, remember that each open connection pins an async
slot in a Uvicorn worker, so capacity-plan concurrent streams and put an idle timeout on WebSockets.

**Architecture.** The Python ecosystem pushes you to a broker earlier than Java's thread-pool culture
does, and you should embrace that. Once you have Celery and a broker, you have the substrate for
event-driven architecture, so resist reinventing it with ad-hoc `asyncio.create_task` (ch. 21) loops
that die on restart. But do not over-rotate, because not every "later" needs Celery. Use
`BackgroundTasks` for best-effort side effects, Celery for durable and retriable work, and Kafka for
events that fan out. The three-tier decision among in-process, task queue, and event log is the
architecture.

**Applied to ML and LLM systems.** A multi-step LLM extraction (chunk, retrieve, extract, validate) is
the textbook "do not block the request" job: it is slow and also fails transiently from rate limits,
timeouts, and an overloaded model. Wrap the pipeline in a Celery task with `autoretry_for` on the
provider's transient errors plus backoff and jitter, return a `job_id` for the client to poll, and key
the `task_id` on the `doc_id` so that a re-submit collapses instead of paying for the extraction twice.

```python
# tasks.py — Python 3.12+, Celery 5.x
from celery import shared_task
from anthropic import APITimeoutError, RateLimitError, APIStatusError  # transient LLM failures

@shared_task(
    bind=True,
    autoretry_for=(APITimeoutError, RateLimitError, APIStatusError),
    retry_backoff=True, retry_backoff_max=120, retry_jitter=True, max_retries=5,
    acks_late=True,
)
def extract_contract(self, doc_id: str) -> dict:
    chunks = chunk_and_retrieve(doc_id)                 # step 1–2 (idempotent on doc_id)
    entities = call_claude_extract(chunks)              # step 3 — stubbed LLM call (may raise → retry)
    return validate(entities)                           # step 4; result lands in the backend
```

```python
# main.py — dispatch + polling handle
@app.post("/extractions", status_code=202)              # 202 Accepted = "queued"
def submit(doc_id: str):
    extract_contract.apply_async(args=[doc_id], task_id=f"extract:{doc_id}")  # collapses duplicates
    return {"job_id": f"extract:{doc_id}"}               # client polls /jobs/{id} or subscribes via SSE
```

---

## Senior reflexes

- When work takes longer than a request should, use a Celery task with `202 Accepted` and a `job_id`.
  Never block a request on slow work.
- For a best-effort side effect that is fine to lose on a crash, use `BackgroundTasks`. Anything you
  would be paged about goes to Celery.
- Writing `asyncio.create_task` for background work is a smell, because it dies with the worker and has
  no retry. If it matters, it belongs on a broker.
- To stream an LLM answer to the browser, use SSE (`StreamingResponse`, `text/event-stream`). Reach for
  a WebSocket only when the client must also send mid-stream, as with a cancel or an interactive turn.
- If a job ran twice and double-charged, the task is not idempotent. Key off a business id, because
  at-least-once delivery is the default, not the exception.
- Polling `AsyncResult.get()` in the endpoint re-synchronizes the job. Poll `.ready()` or push via SSE
  instead.

---

## Anti-patterns and gotchas

- **Treating `BackgroundTasks` like `@Async` plus a thread pool.** Spring's executor survives and
  scales, while FastAPI's background task dies with the worker, has no retry, and shares request
  capacity. Durable work goes to Celery. The failure is silent data loss on every deploy.
- **Non-idempotent tasks.** Assuming exactly-once. Brokers are at-least-once, `acks_late` redelivers,
  and retries re-run. The failure is duplicate emails, double-charges, and corrupted aggregates.
- **Passing ORM objects or large blobs as task arguments.** Arguments are serialized onto the broker.
  The failure is serialization errors, bloated messages, and stale snapshots. Pass ids and re-fetch in
  the worker.
- **Calling `.get()`, which blocks, inside an async endpoint.** This re-synchronizes the job and pins a
  worker for its whole duration. The failure is throughput collapse under load. Poll or stream instead.
- **No `result_expires` or no dead-letter queue.** Results pile up in Redis forever, and poison
  messages retry-loop endlessly. The failure is memory exhaustion and a worker stuck on one bad
  message.
- **A naked `except` swallowing task failures.** Without `autoretry_for` or `max_retries`, a transient
  blip kills the job permanently and silently. Configure retries with backoff and jitter (ch. 09).
- **SSE through a proxy that buffers.** A reverse proxy buffering the response defeats streaming, so
  tokens arrive in one clump at the end. Disable proxy buffering for `text/event-stream`.

---

## Practice

1. **LLM extraction pipeline with Celery.** Build `POST /jobs` that dispatches an `extract_document`
   task with `autoretry_for=(TimeoutError,)`, exponential backoff, and `max_retries=3`. Make the task
   idempotent on `doc_id` by using it as the `task_id`. Add `GET /jobs/{id}` polling and a
   `GET /jobs/{id}/stream` SSE progress channel. Kill the worker mid-task and confirm that `acks_late`
   redelivers the job to another worker.

2. **Streaming chat, SSE versus WebSocket.** Implement a `/chat/stream` SSE endpoint that streams LLM
   tokens, then a `/ws/chat` WebSocket version that also accepts a `{"cancel": true}` message mid-stream
   to stop generation. Compare time to first token and how each handles a client that disconnects
   mid-response.

3. **Outbox and event fan-out.** After `extract_document` succeeds, write a `document.extracted` row to
   an `outbox` table in the same database transaction as the result. Add a relay Celery task, or beat
   job, that ships unpublished outbox rows to a broker. Sketch how a search-indexer consumer and an
   audit consumer would each read the event, and why a re-readable Kafka log beats a queue here.

---

Next: [30. Testing, Packaging and Observability](30-testing-packaging-observability.md)
