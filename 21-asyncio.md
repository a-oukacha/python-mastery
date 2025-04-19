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
