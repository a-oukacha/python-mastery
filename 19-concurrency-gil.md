# 19. Concurrency Models and the GIL

In Java, a thread is a unit of parallelism: N threads on N cores do N things at once, sharing
heap memory, and your job is to lock the shared state. In CPython, a thread is a unit of
concurrency rather than parallelism, because one lock, the GIL, means only one thread executes
Python bytecode at a time regardless of how many cores you have. Threads still help, but only for
I/O-bound work. For CPU parallelism you reach for processes, not threads. This is the single
biggest thing a Java engineer gets wrong about Python.

## The idea

The Global Interpreter Lock (GIL) is a mutex inside CPython that protects interpreter internals
such as reference counts and object state. Its consequence is simple: at any instant, exactly one
thread is running Python bytecode. Start eight threads on an eight-core machine and run a
pure-Python CPU loop on each, and you get the throughput of one core, plus lock-contention
overhead. Java's `ExecutorService` with eight workers would saturate all eight.

The GIL is released during blocking I/O (sockets, disk, `time.sleep`) and inside many C
extensions (NumPy, zlib, the hashing libraries). So while one thread waits on the network,
another runs. That is the mechanism: threads in Python are effective at waiting and ineffective
at computing.

The decision reduces to one question: is your work CPU-bound or I/O-bound?

| Workload | Tool | Why |
|---|---|---|
| **I/O-bound**, moderate concurrency | `threading` / `ThreadPoolExecutor` | GIL released during I/O; threads overlap their waiting |
| **I/O-bound**, very high concurrency (10k+ sockets) | `asyncio` (ch. 21) | one thread, no per-task stack/OS cost |
| **CPU-bound**, needs real cores | `multiprocessing` / `ProcessPoolExecutor` | separate interpreters give separate GILs and true parallelism |

---

## From Java

| Java | Python | Where it breaks |
|---|---|---|
| `new Thread(r).start()` | `threading.Thread(target=f).start()` | API looks identical, but Python threads can't run bytecode in parallel |
| `ExecutorService` (fixed pool, CPU work) | `ThreadPoolExecutor` | a thread pool gives **zero** CPU speedup in Python; use `ProcessPoolExecutor` (ch. 20) |
| true parallelism on N cores via threads | **no**; one GIL, one bytecode-runner | the core surprise: more threads do not mean more compute |
| shared heap; you add `synchronized`/locks | shared objects too; **GIL is not thread-safety** | `+= 1` is still a race; you still need `Lock` |
| `synchronized` / `ReentrantLock` | `threading.Lock`, `RLock` | same concept, same need; the GIL does *not* replace it |
| `Thread.sleep()` blocks one thread | `time.sleep()` blocks the thread *and releases the GIL* | useful, because other threads run while one sleeps |
| `ForkJoinPool` for parallel CPU | `ProcessPoolExecutor` | parallelism comes from processes, not threads |

**Where it breaks, concretely.** A Java developer's reflex for making a batch faster is to put it
on a thread pool. In Python that reflex silently does nothing for CPU work: the code runs, the
pool exists, and the wall-clock time is unchanged, or worse because of GIL contention. There is
no exception and no warning. You have to know the GIL is there. The second trap is the opposite
over-correction: assuming the GIL makes your code thread-safe. It does not. The GIL guarantees one
bytecode operation at a time, but `counter += 1` is three bytecodes (load, add, store), and a
thread can be preempted between them. Race conditions remain real; you still lock shared mutable
state exactly as in Java.

---

## Core mechanics

### 1. The proof: threads give NO CPU speedup

```python
import time
from threading import Thread

def cpu_work(n: int) -> int:
    """Pure-Python CPU burn — counts primes below n."""
    total = 0
    for x in range(2, n):
        if all(x % d for d in range(2, int(x**0.5) + 1)):
            total += 1
    return total

N = 80_000

# --- sequential baseline ---
t0 = time.perf_counter()
cpu_work(N); cpu_work(N); cpu_work(N); cpu_work(N)
seq = time.perf_counter() - t0

# --- 4 threads (the Java reflex) ---
t0 = time.perf_counter()
threads = [Thread(target=cpu_work, args=(N,)) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
par = time.perf_counter() - t0

print(f"sequential : {seq:.2f}s")
print(f"4 threads  : {par:.2f}s   speedup x{seq/par:.2f}")
# sequential : 2.10s
# 4 threads  : 2.16s   speedup x0.97   <-- SLOWER. four threads, one core's worth of work.
```

On a Java `ExecutorService` with four workers and four cores, you would see roughly 4x. In CPython
you see roughly 1x, often slightly under 1 because of GIL hand-off overhead. This is not a bug; it
is the GIL.

### 2. The fix for CPU: processes (separate interpreters, separate GILs)

```python
from concurrent.futures import ProcessPoolExecutor
import time

if __name__ == "__main__":            # REQUIRED on spawn (Windows/macOS) — see gotchas
    N = 80_000
    t0 = time.perf_counter()
    with ProcessPoolExecutor(max_workers=4) as pool:
        results = list(pool.map(cpu_work, [N] * 4))
    par = time.perf_counter() - t0
    print(f"4 processes: {par:.2f}s   speedup x~3.8   <-- REAL parallelism")
```

Each worker is a separate OS process with its own interpreter and own GIL, so all four run on
four cores. This is the Python answer to `ForkJoinPool`. The cost is that there is no shared heap:
arguments and return values are pickled and shipped over a pipe (IPC). For coarse-grained tasks
that is negligible; for chatty fine-grained tasks the serialization can consume the speedup.

### 3. Where threads DO shine: I/O-bound work

```python
import time
from concurrent.futures import ThreadPoolExecutor

def fake_api_call(url: str) -> int:
    time.sleep(0.5)        # stands in for network latency — RELEASES the GIL
    return len(url)

urls = [f"https://api.example.com/item/{i}" for i in range(20)]

# sequential: 20 * 0.5s = 10s
t0 = time.perf_counter()
with ThreadPoolExecutor(max_workers=20) as pool:
    list(pool.map(fake_api_call, urls))
print(f"20 threads, I/O-bound: {time.perf_counter() - t0:.2f}s")
# 20 threads, I/O-bound: 0.51s   <-- ~20x. The waiting overlaps.
```

Here threads help substantially: while each thread blocks on the GIL-releasing `sleep` or socket,
the others run. The same `ThreadPoolExecutor` that was ineffective for CPU work delivers a 20x
improvement for I/O.

### 4. The GIL is not thread-safety, and the race is real

```python
from threading import Thread, Lock

counter = 0
def increment():
    global counter
    for _ in range(1_000_000):
        counter += 1            # NOT atomic: LOAD_FAST, +1, STORE_FAST — preemptible mid-way

ts = [Thread(target=increment) for _ in range(4)]
for t in ts: t.start()
for t in ts: t.join()
print(counter)        # expected 4_000_000 — you'll get LESS, and a different number each run

# Fix — exactly like Java's synchronized:
counter = 0
lock = Lock()
def safe_increment():
    global counter
    for _ in range(1_000_000):
        with lock:              # the GIL did NOT save you; you still lock
            counter += 1
```

### 5. Seeing the GIL switch interval

```python
import sys
print(sys.getswitchinterval())   # 0.005 — Python forces a GIL hand-off every ~5ms by default
# sys.setswitchinterval(0.001)   # tune at your peril; rarely the right fix
```

---

## In practice: an ML feature-extraction batch

Suppose you are preprocessing a large dataset for training: read records, tokenize text, compute
features. The two phases have opposite profiles, and choosing the wrong tool for each is a classic
Java-developer mistake (ch. 31).

```python
import re, time
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

DOCS = ["the quick brown fox " * 400 for _ in range(2000)]   # 2000 fat docs

def extract_features(doc: str) -> dict:
    """CPU-bound: pure-Python tokenize + count. No I/O, no C extension."""
    tokens = re.findall(r"\w+", doc.lower())
    counts: dict[str, int] = {}
    for tok in tokens:
        counts[tok] = counts.get(tok, 0) + 1
    return {"n_tokens": len(tokens), "vocab": len(counts)}

def bench(executor_cls, workers):
    t0 = time.perf_counter()
    with executor_cls(max_workers=workers) as pool:
        list(pool.map(extract_features, DOCS, chunksize=50))
    return time.perf_counter() - t0

if __name__ == "__main__":
    print(f"ThreadPool  x8: {bench(ThreadPoolExecutor, 8):.2f}s")   # ~ same as 1 thread (GIL-bound)
    print(f"ProcessPool x8: {bench(ProcessPoolExecutor, 8):.2f}s")  # ~Nx faster — real cores
```

In the CPU phase, `ThreadPoolExecutor` gives no speed improvement, because the tokenizer is pure
Python and holds the GIL, while `ProcessPoolExecutor` scales with cores. Note `chunksize=50`: it
batches many documents per IPC round-trip so that pickling overhead does not dominate.

Now the I/O phase of the same pipeline, which fetches raw documents from an object store or API:

```python
import time
from concurrent.futures import ThreadPoolExecutor

def fetch_doc(doc_id: int) -> str:
