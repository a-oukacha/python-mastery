# 21. Async Programming with asyncio

In Java, concurrency is preemptive: the JVM and OS scheduler can suspend any thread at any instruction. In asyncio, concurrency is cooperative and single-threaded. One event loop runs your coroutines, and a coroutine keeps the CPU until it explicitly hands control back with `await`. Nothing interrupts it. That property is both the strength of the model (10,000 connections on one thread, no locks) and its cost (one blocking call freezes everything, and `async` propagates through the whole call stack).

## The idea

A coroutine is a function that can suspend itself and resume later. You define one with `async def`; calling it does not run it but returns a coroutine object that does nothing until an event loop drives it. Inside a coroutine, `await` is the only place control can leave: at each `await` on a pending I/O operation, the coroutine yields to the loop, which runs other ready coroutines while this one waits for its socket, timer, or response. When the I/O completes, the loop resumes the coroutine exactly where it paused.

This is concurrency without parallelism. All coroutines share one thread, so there is no preemption, no data races on shared objects between `await` points, and no need for locks around ordinary state. The cost is that cooperation is mandatory. A coroutine that runs a CPU loop or a blocking syscall never yields, so the loop cannot run anything else and every other connection stalls. The discipline of asyncio is to never block the loop.

asyncio is well suited to I/O-bound fan-out: thousands of concurrent network calls (LLM APIs, database queries, downstream microservices) where each task spends almost all of its time waiting. That is the shape of an LLM inference gateway.

## From Java

| Java / Spring | Python asyncio | Note |
|---|---|---|
| Thread / `ExecutorService` | event loop (1 thread) | asyncio runs coroutines, not threads |
| `CompletableFuture<T>` | `asyncio.Task` / awaitable | a scheduled, awaitable unit of work |
| `CompletableFuture.allOf(...)` | `asyncio.gather(*coros)` | run many, collect results |
| Project Loom virtual thread | `async def` coroutine | both cheap; Loom is *implicit*, asyncio is *explicit* |
| Reactor `Mono`/`Flux`, WebFlux | coroutine / async generator | reactive streams vs `async for` |
| `@Async`, `CompletableFuture.supplyAsync` | `asyncio.create_task(coro())` | fire-and-track |
| `Future.get(timeout)` | `async with asyncio.timeout(s):` | timeout as a scope, not a param |
| `Semaphore` (java.util.concurrent) | `asyncio.Semaphore` | bound in-flight concurrency |
| `ThreadPoolExecutor` for blocking work | `asyncio.to_thread(fn)` (see ch20) | offload blocking calls off the loop |
| `synchronized` / `ReentrantLock` | *usually nothing* | no preemption between `await`s |

Where the analogy breaks is the colored-function cost. In Java with Loom, you write blocking-style code and the runtime makes it non-blocking under the hood; a method's signature does not change. In Python, `async` propagates: to `await` something, the caller must itself be `async`, and so must its caller, all the way up to `asyncio.run()`. You cannot call a coroutine from ordinary sync code and get its result without an event loop. This is the "[what color is your function](https://journal.stuffwithstuff.com/2015/02/01/what-color-is-your-function/)" problem: `async` and `sync` are two colors that do not mix freely. Choosing asyncio is an architectural commitment to async throughout. FastAPI (ch24) is async-native precisely so that the whole request path stays one color.

The second trap for a Java engineer is the `synchronized` reflex, the habit of locking shared state. Between two `await` points a coroutine runs atomically, since nothing else executes, so a read-modify-write with no `await` in the middle needs no lock. Add `asyncio.Lock` only when the critical section spans an `await`.

## Core mechanics

A coroutine does nothing until driven by a loop:

```python
import asyncio

async def fetch(name: str, delay: float) -> str:
    await asyncio.sleep(delay)        # yields to the loop; not time.sleep!
    return f"{name} done"

coro = fetch("a", 0.1)               # ❶ returns a coroutine object — NOT run yet
print(coro)                          # <coroutine object fetch at 0x...>
result = asyncio.run(coro)           # ❷ start the loop, drive to completion, close it
print(result)                        # a done
```

Calling an `async def` is like `new Runnable()`: it builds something to run, it does not run it. `asyncio.run()` is the single entry point from sync code. It creates an event loop, runs the coroutine to completion, and tears the loop down. Call it once, at the top, in `main()`. Do not use the legacy `asyncio.get_event_loop()` and `loop.run_until_complete()` sequence; `run()` replaced it.

Concurrency: a sequence of `await`s runs one at a time and is therefore sequential, whereas `gather` and `TaskGroup` are concurrent.

```python
import asyncio, time

async def call(n: int) -> int:
    await asyncio.sleep(1)            # simulate a 1s API call
    return n * 10

async def sequential() -> list[int]:
    return [await call(n) for n in range(3)]   # ❶ 3s — each awaited in turn

async def concurrent() -> list[int]:
    return await asyncio.gather(*(call(n) for n in range(3)))  # ❷ ~1s — overlapped

async def main() -> None:
    t = time.perf_counter(); await sequential();  print(f"seq:  {time.perf_counter()-t:.1f}s")
    t = time.perf_counter(); await concurrent();  print(f"conc: {time.perf_counter()-t:.1f}s")

asyncio.run(main())
# seq:  3.0s
# conc: 1.0s
```

A loop of `await`s is sequential. This is a common mistake for engineers coming from Java, because the code looks concurrent and is not. `gather`, by contrast, schedules all coroutines as tasks and runs them concurrently; results come back in argument order. `gather(..., return_exceptions=True)` collects exceptions as values instead of failing fast.

Structured concurrency with `asyncio.TaskGroup` (3.11+) is the current default. `gather` has a flaw: if one task fails, the others keep running, orphaned. `TaskGroup` addresses this. If any task raises, the group cancels the siblings and the `async with` exits, re-raising as an `ExceptionGroup`.

```python
async def main() -> None:
    async with asyncio.TaskGroup() as tg:        # ❶ a scope that owns its tasks
        t1 = tg.create_task(call(1))
        t2 = tg.create_task(call(2))
    # ❷ implicit await here — block exits only when ALL tasks finish
    print(t1.result(), t2.result())              # 10 20
```

The `async with` block is the equivalent of Java try-with-resources, but for concurrent tasks: lifetimes are bounded by the block. No explicit `await` is needed, because leaving the `async with` waits for every child. If one fails, the rest are cancelled and you get an `ExceptionGroup` (handled with `except* SomeError:`). Prefer `TaskGroup` over `gather` for new code; reach for `gather` only when you specifically want fail-soft (`return_exceptions=True`) semantics.

Timeouts as a scope, with `asyncio.timeout()` (3.11+):

```python
async def main() -> None:
    try:
        async with asyncio.timeout(0.5):    # cancels the body if it overruns
            await call(1)                    # call() sleeps 1s → overruns
    except TimeoutError:
        print("too slow")                    # raised OUTSIDE the with-block
```

`asyncio.timeout(s)` cancels whatever runs inside it after `s` seconds and turns the resulting `CancelledError` into `TimeoutError`. It is the asyncio replacement for the older `asyncio.wait_for(coro, timeout)` and composes well with `TaskGroup`.

Never block the loop; offload to a thread (see ch20):

```python
import asyncio, time

def cpu_or_blocking() -> int:
    time.sleep(2)                # ❌ blocking syscall: would freeze the loop if awaited inline
    return 99

async def main() -> None:
    result = await asyncio.to_thread(cpu_or_blocking)  # ✅ runs in a worker thread
    print(result)
```

`time.sleep`, `requests.get`, synchronous DB drivers, `open().read()`, and heavy CPU loops all block the single thread. Wrap them in `asyncio.to_thread()` (a thin wrapper over a `ThreadPoolExecutor`, ch20) so the loop stays free to service other coroutines. For CPU-bound work, offload to a process pool (`loop.run_in_executor` with a `ProcessPoolExecutor`), since threads do not help past the GIL.

`async with`, `async for`, and async generators (see ch17):

```python
async def stream_tokens(prompt: str):        # async generator → async iterator
    for tok in ("Hello", " ", "world"):
        await asyncio.sleep(0.05)            # simulate network chunks
        yield tok

async def main() -> None:
    async with asyncio.timeout(5):           # async context manager
        async for tok in stream_tokens("hi"):  # async iteration
            print(tok, end="", flush=True)
```

Anything that does I/O on enter or exit (a pooled HTTP client, a database transaction) is an async context manager (`async with`); anything that produces items via I/O over time (an SSE or token stream) is an async iterator (`async for`). Async generators are the streaming primitive behind LLM token streaming.

## In practice

An async LLM inference gateway fans out concurrent calls with `TaskGroup`, bounds concurrency with a `Semaphore`, enforces per-call timeouts, and streams. This is the central pattern behind an inference gateway: you receive a batch of prompts and must call an upstream model many times concurrently without either opening 5,000 connections at once or letting one hung call stall the batch.

```python
import asyncio
from dataclasses import dataclass

@dataclass(frozen=True, slots=True)
class Completion:
    prompt: str
    text: str

class LLMGateway:
    def __init__(self, *, max_concurrency: int = 20, per_call_timeout: float = 30.0) -> None:
        # ❶ Semaphore caps *in-flight* upstream calls — protects the model server,
        #    respects rate limits, bounds memory. Like a bulkhead in Spring Cloud.
        self._sem = asyncio.Semaphore(max_concurrency)
        self._timeout = per_call_timeout

    async def _complete_one(self, client, prompt: str) -> Completion:
        async with self._sem:                          # ❷ acquire a slot (waits if full)
            async with asyncio.timeout(self._timeout): # ❸ per-call deadline
                resp = await client.post(
                    "/v1/completions", json={"prompt": prompt},
                )
                resp.raise_for_status()
                return Completion(prompt, resp.json()["text"])

    async def complete_batch(self, client, prompts: list[str]) -> list[Completion]:
        async with asyncio.TaskGroup() as tg:          # ❹ structured fan-out
            tasks = [tg.create_task(self._complete_one(client, p)) for p in prompts]
        return [t.result() for t in tasks]             # all succeeded if we reach here
```

The `Semaphore` is the throttle: there are 5,000 prompts, but only `max_concurrency` calls hit the upstream at any instant, and the rest queue inside `_complete_one` at `async with self._sem`. This is the most important production setting; without it, fan-out becomes a self-inflicted denial of service against your model server. `async with self._sem` acquires and releases the slot automatically. Each call gets its own deadline, so a hung upstream is cancelled rather than allowed to hold a slot indefinitely. `TaskGroup` provides structured concurrency: if one prompt's call fails hard, siblings are cancelled and the caller gets an `ExceptionGroup` instead of partial results and leaked tasks.

A fail-soft variant, which avoids sinking the whole batch for one bad prompt, uses `gather` with `return_exceptions=True` and partitions the results:

```python
    async def complete_batch_soft(self, client, prompts: list[str]):
        results = await asyncio.gather(
            *(self._complete_one(client, p) for p in prompts),
            return_exceptions=True,                    # ❺ exceptions become values
        )
        ok = [r for r in results if isinstance(r, Completion)]
        failed = [(p, r) for p, r in zip(prompts, results) if isinstance(r, Exception)]
        return ok, failed
```

Streaming a single completion to the client (the SSE path of a chat endpoint, ch24):

```python
    async def stream(self, client, prompt: str):
        async with self._sem, asyncio.timeout(self._timeout):
            async with client.stream("POST", "/v1/stream", json={"prompt": prompt}) as resp:
                async for line in resp.aiter_lines():  # async generator yields chunks
                    if line.startswith("data: "):
