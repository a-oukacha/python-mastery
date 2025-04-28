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
