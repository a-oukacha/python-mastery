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
