# 20. Concurrent Executors and Futures

Chapter 19 established the choice between threads and processes and showed how the GIL forces that decision. `concurrent.futures` is the high-level API that reduces the decision to a single line: the same `Executor` interface drives both a thread pool and a process pool. You submit work, receive a `Future`, and collect results. This is the `ExecutorService` and `Future` model already familiar from Java, with less boilerplate.

## The idea

Managing `Thread` or `Process` objects, queues, and result collection by hand is the assembly language of concurrency, and it is rarely necessary. `concurrent.futures` is the standard library's high-level layer: an `Executor` owns a pool of workers and a work queue, you hand it callables, and it hands you `Future` objects that each represent a result that is not ready yet.

Two concrete executors implement the same `Executor` interface:

- `ThreadPoolExecutor`: workers are threads. Use it for I/O-bound work such as HTTP calls, database queries, and disk access. The GIL is released during I/O, so threads overlap their waiting (ch. 19).
- `ProcessPoolExecutor`: workers are separate processes. Use it for CPU-bound work such as NumPy computation, tokenization, and batch inference. Each process has its own GIL, so the work runs in true parallel.

Because both share the interface, you can swap pools by changing one constructor line. The rest of the code (`submit`, `map`, `as_completed`, `result()`) is identical.

---

## From Java

This is the closest one-to-one mapping in the book. `concurrent.futures` is essentially `java.util.concurrent` with the names changed.

| Java / Spring | Python `concurrent.futures` | Note |
|---|---|---|
| `ExecutorService` | `Executor` (abstract base) | the pool + queue manager |
| `Executors.newFixedThreadPool(n)` | `ThreadPoolExecutor(max_workers=n)` | I/O-bound work |
| `Executors.newWorkStealingPool()` / fork-join | `ProcessPoolExecutor(max_workers=n)` | CPU-bound, true parallelism |
| `Future<T>` | `concurrent.futures.Future` | a deferred result |
| `executor.submit(callable)` | `executor.submit(fn, *args)` | returns a `Future` |
| `future.get()` | `future.result()` | blocks; re-raises task exception |
| `future.get(2, SECONDS)` | `future.result(timeout=2)` | raises `TimeoutError` |
| `invokeAll(tasks)` | `executor.map(fn, iterable)` | same callable, many inputs |
| `CompletionService` / `ExecutorCompletionService` | `futures.as_completed(futs)` | results in completion order |
| try-with-resources on a pool | `with ThreadPoolExecutor() as ex:` | `__exit__` calls `shutdown(wait=True)` |
| `future.cancel(true)` | `future.cancel()` | cannot interrupt a running task |
| `CompletableFuture.thenApply(...).thenCompose(...)` | (no direct equivalent) | no rich chaining; use asyncio (ch. 21) |

Where the analogy breaks:

- `ProcessPoolExecutor` pickles everything. Arguments and return values cross a process boundary, so they must be picklable. A lambda, a local closure, a database connection, or an open file handle raises `PicklingError` at submit or collect time. In Java, a `Callable` shares the heap; in a Python process pool there is no shared heap. This is the most common surprise for engineers coming from Java.
- There is no `CompletableFuture` composition. There is no `thenApply`, `thenCombine`, or `allOf` with callbacks composed into pipelines. `Future` has `add_done_callback`, but it runs in the worker thread or process and is not a fluent chain. Composable async pipelines belong to `asyncio` (ch. 21).
- Cancellation is weaker. `future.cancel()` works only if the task has not started. Java's `cancel(true)` can interrupt a cooperating thread; Python cannot interrupt a running callable.

---

## Core mechanics

### `submit` returns a `Future`

`submit` schedules a callable and immediately returns a `Future`. It does not block.

```python
from concurrent.futures import ThreadPoolExecutor
import time

def fetch(url: str) -> int:
    time.sleep(0.5)                  # pretend network I/O
    return len(url)

with ThreadPoolExecutor(max_workers=4) as ex:
    fut = ex.submit(fetch, "https://api.example/embeddings")
    print(fut.done())                # False — still running
    print(fut.result())              # blocks until ready -> 39
    print(fut.done())                # True
```

`result()` blocks the caller until the task finishes, then returns the value or re-raises whatever the task raised. This exception propagation is an important feature: errors do not vanish into a worker.

### `executor.map`: one callable, many inputs, results in order

```python
from concurrent.futures import ThreadPoolExecutor

urls = [f"https://api/{i}" for i in range(6)]

with ThreadPoolExecutor(max_workers=4) as ex:
    for result in ex.map(fetch, urls):   # results yielded in INPUT order
        print(result)
```

`map` is the `invokeAll` equivalent: one function across an iterable. It returns a lazy generator whose `__next__` calls each future's `result()`, so results come back in submission order rather than completion order, and an exception is re-raised when you iterate to that position.

### `as_completed`: results as they finish

When you want each result the moment it is ready, and possibly from different callables, combine `submit` with `as_completed`. This is the equivalent of `ExecutorCompletionService`.

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

with ThreadPoolExecutor(max_workers=4) as ex:
    futs = {ex.submit(fetch, u): u for u in urls}   # map future -> its input
    for fut in as_completed(futs):                   # COMPLETION order
        url = futs[fut]
        try:
            print(url, "->", fut.result())           # won't block: it's done
        except Exception as exc:
            print(url, "FAILED:", exc)               # per-task error handling
```

Keying a dict by future is the idiom for recovering which input a finished future belongs to, since `as_completed` returns them out of order.

### Swapping pools: the one-line change

The shared interface lets you take a CPU-bound job and switch from threads to processes by changing only the constructor.

```python
from concurrent.futures import ProcessPoolExecutor   # was ThreadPoolExecutor

def tokenize(doc: str) -> int:                        # CPU-bound, must be top-level (picklable!)
    return sum(1 for _ in doc.split())

if __name__ == "__main__":                            # required guard for ProcessPool on spawn
    docs = ["lorem ipsus " * 1000] * 8
    with ProcessPoolExecutor(max_workers=4) as ex:    # ← the ONLY line that changed
        print(list(ex.map(tokenize, docs)))
```

Note that `ProcessPoolExecutor` requires the `if __name__ == "__main__":` guard and top-level, importable functions, because child processes re-import the module. A lambda or nested function will not pickle.

### `wait`, timeouts, exceptions

```python
from concurrent.futures import ThreadPoolExecutor, wait, FIRST_COMPLETED, TimeoutError

with ThreadPoolExecutor() as ex:
    futs = [ex.submit(fetch, u) for u in urls]
    done, not_done = wait(futs, timeout=2, return_when=FIRST_COMPLETED)
    print(len(done), "done,", len(not_done), "still running")

    # per-future timeout
    try:
        futs[0].result(timeout=0.01)
    except TimeoutError:
        print("not ready in 10ms")

    # inspect failure without raising
    f = ex.submit(lambda: 1 / 0)
    print(f.exception())                    # ZeroDivisionError instance (None if it succeeded)
```

`wait` provides the Java `invokeAny` and partial-completion control; `as_completed` is usually more convenient for streaming. `exception()` returns the raised exception object instead of re-raising it, which is useful for logging.

### Cancellation and its limit

```python
fut = ex.submit(slow_task)
fut.cancel()        # True only if it was still queued; False once it's running
```

You can drop queued work, but you cannot interrupt a running callable; there is no equivalent of `Thread.interrupt()`. Design tasks to be short, or have them check a shared `threading.Event` flag for cooperative cancellation. Process pools cannot do even that cleanly, so the option there is to kill the pool.

---

## In practice

An ML serving pipeline has two different parallel workloads. `concurrent.futures` handles both with the same API, and you pick the pool to match whether the work is CPU-bound or I/O-bound.

**(1) CPU-bound: parallel batch feature extraction across a `ProcessPoolExecutor`.**

```python
from concurrent.futures import ProcessPoolExecutor
import numpy as np

def extract_features(batch: np.ndarray) -> np.ndarray:
    # heavy CPU: normalize, FFT, polynomial features... releases no GIL benefit on threads
    x = (batch - batch.mean(axis=0)) / (batch.std(axis=0) + 1e-9)
    return np.hstack([x, x**2, np.fft.rfft(x, axis=0).real])

def run_feature_pipeline(batches: list[np.ndarray]) -> list[np.ndarray]:
    with ProcessPoolExecutor() as ex:           # default workers = os.cpu_count()
        return list(ex.map(extract_features, batches, chunksize=4))
```

`chunksize` batches submissions per process. It is important for `ProcessPoolExecutor` to amortize pickling overhead when there are many small tasks. With threads this work would be GIL-bound; with processes it achieves real multicore throughput (ch. 19).

**(2) I/O-bound: fan out embedding-API calls across a `ThreadPoolExecutor`, streaming with `as_completed`.**

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import httpx

def embed(client: httpx.Client, text: str) -> list[float]:
    r = client.post("https://api.provider/v1/embeddings", json={"input": text})
    r.raise_for_status()
    return r.json()["data"][0]["embedding"]

def embed_all(texts: list[str], max_workers: int = 16) -> dict[str, list[float]]:
    out: dict[str, list[float]] = {}
    with httpx.Client(timeout=30) as client, ThreadPoolExecutor(max_workers) as ex:
        futs = {ex.submit(embed, client, t): t for t in texts}
        for fut in as_completed(futs):
            text = futs[fut]
            try:
                out[text] = fut.result()
            except httpx.HTTPError as exc:
                print(f"embed failed for {text[:30]!r}: {exc}")   # isolate one failure
    return out
```

`as_completed` lets you process embeddings the instant each request returns instead of waiting for the slowest, and lets you wrap each `result()` so one failed API call does not sink the batch. Pair the task function with a retry decorator (ch. 09) for transient 429 and 503 responses. For hundreds of concurrent requests, `asyncio` (ch. 21) scales further than a thread pool, but for tens to low hundreds, a `ThreadPoolExecutor` is simpler and sufficient.

---
