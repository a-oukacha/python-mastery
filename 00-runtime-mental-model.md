# 00. The Python Runtime and Mental Model for Java Engineers

In Java you compile to bytecode, ship a JAR, and a JIT optimizes a world of static types and explicit
boxes at runtime. In Python the source is the artifact, the interpreter executes the module
top-to-bottom like a script, and every value, including ints, classes, and functions, is a heap
object you hold by reference. Establishing this mental model early removes most of the confusion that
newcomers report about Python.

## The idea

You are not learning a new syntax. You are learning a different runtime contract. The JVM is a
statically-typed, JIT-compiled, generational-GC virtual machine that runs ahead-of-time-compiled
bytecode. CPython is a dynamically-typed, reference-counted interpreter that compiles your source to
bytecode on the fly and walks it in a software loop. The JVM is built to make long-running servers
fast through optimization. CPython is built to make a programmer fast through directness: the source
is the program, names are references, and a module is a script that runs the moment it is imported.

Java optimizes for the machine at runtime, since HotSpot watches your code and rewrites it. Python
optimizes for the human at write-time, with no boxes, no main, and no ceremony, and accepts a simpler,
slower runtime in exchange. Most Java reflexes about what happens when code runs will be wrong in
Python, often in instructive ways.

## From Java

| Java / JVM concept | Python / CPython equivalent | Reality check |
|---|---|---|
| `.java`, `javac`, `.class` bytecode, JAR | `.py` compiled to `.pyc` bytecode lazily, cached in `__pycache__/` | The `.py` is the shippable artifact; `.pyc` is a transparent cache, not a deliverable |
| HotSpot JIT (C1/C2), tiered compilation | A C `for(;;)` bytecode-eval loop; no JIT in stock CPython ≤3.12 (experimental JIT lands 3.13+) | CPython runs the same bytecode every time, with no warmup and no profile-guided rewrite |
| Static types, checked by `javac` | Dynamic types, checked at runtime on each operation | `x + y` dispatches on the objects' types every execution; type hints are not enforced by the runtime |
| `int` primitive on the stack; `Integer` boxed on heap | Every value is a heap object: `int`, `bool`, `None`, functions, classes, modules | There are no primitives; `1` is a full `int` object with methods (`(1).bit_length()`) |
| Variable = typed box holding a value (or a reference) | Name = an untyped label stuck on an object | `a = b` does not copy; it sticks a second label on the same object |
| Generational GC (young/old, stop-the-world) | Reference counting plus a cyclic-cycle collector backstop | Objects die immediately at refcount 0, which is deterministic, unlike the JVM |
| Classpath, JARs, `module-info.java`, fat JARs | `sys.path`, packages = directories, `import`, virtualenvs | Import resolves filesystem paths at runtime, not a sealed classpath at launch |
| `public static void main(String[])` entry point | Module executes top-to-bottom; `if __name__ == "__main__":` guard | There is no designated entry method; the file is the body of `main` |
| Threads run truly parallel on N cores | The GIL serializes bytecode execution; one thread runs Python at a time | CPU-bound threading does not scale on cores (see ch. 19) |

The most dangerous transfer is the box model of variables. In Java, `Point a = new Point(1,2); Point
b = a;` gives you two references to one object, and you know it because the reference type is explicit.
Java also trains you that `int a = 1; int b = a;` copies, because primitives are values in boxes.
Python has no primitives and no boxes. Every name is a reference, always. `a = [1]; b = a;
b.append(2)` mutates the list `a` sees, because there was never a copy and never a value-typed `int`
to reassure you. The JVM's two mental models, value semantics for primitives and reference semantics
for objects, collapse into one in Python: names point at objects, assignment rebinds the name, and
mutation changes the object. Carrying the primitive-copy intuition across leads to aliasing bugs on
the first day.

## Core mechanics

**1. Everything is an object.**

```python
import sys

x = 42
print(type(x))            # <class 'int'>  — 42 is a full object
print(x.bit_length())     # 6              — primitives have no methods; Python ints do
print(type(int))          # <class 'type'> — even classes are objects (of type `type`)
print(type(print))        # <class 'builtin_function_or_function...'> — functions are objects too

# Functions are first-class values you can bind, pass, and store:
greet = print
greet("functions are objects")
```

**2. Names are labels, not boxes.** Identity (`is`, `id()`) is the address; equality (`==`) is the value.

```python
a = [1, 2, 3]
b = a                     # NOT a copy — a second label on the same list object
b.append(4)
print(a)                  # [1, 2, 3, 4]   — there was only ever one list
print(a is b)             # True           — same object identity (same id())
print(id(a) == id(b))     # True

c = [1, 2, 3, 4]
print(a == c)             # True  — equal value
print(a is c)             # False — different objects
```

**3. Dynamic typing: dispatch happens at runtime, every time.**

```python
def add(x, y):
    return x + y          # no types declared; `+` dispatches on the runtime types

print(add(1, 2))          # 3        — int.__add__
print(add("a", "b"))      # "ab"     — str.__add__
print(add([1], [2]))      # [1, 2]   — list.__add__
# add(1, "b")  -> TypeError at runtime: unsupported operand type(s)
```

Type *hints* are documentation for tools (mypy, your IDE, Pydantic), not runtime guards:

```python
def scale(name: str, factor: int) -> str:
    return name * factor

print(scale("ab", 3))     # "ababab"
print(scale(10, "z"))     # "zzzzzzzzzz" — runs fine! Hints are NOT enforced by CPython
```

**4. Source to bytecode to eval loop.** You can see the bytecode CPython actually walks:

```python
import dis

def f(n):
    return n * 2 + 1

dis.dis(f)
#   LOAD_FAST                n
#   LOAD_CONST               2
#   BINARY_OP                5 (*)
#   LOAD_CONST               1
#   BINARY_OP                0 (+)
#   RETURN_VALUE
```

This stack-based bytecode is interpreted by a C loop on every call. There is no HotSpot watching `f`
and recompiling the hot path to native code (stock CPython ≤ 3.12). Performance comes from doing less
work in Python, that is, from vectorizing into NumPy or C rather than from a JIT warming up.

**5. Reference counting and the cyclic collector.** Objects are freed the instant nothing points at
them. This is deterministic, with no stop-the-world for the common case.

```python
import sys

data = []
print(sys.getrefcount(data))   # 2 — `data` + the temporary arg to getrefcount
ref2 = data
print(sys.getrefcount(data))   # 3
del ref2
print(sys.getrefcount(data))   # 2 — refcount drops; at 0 the object is freed immediately
```

Reference cycles (`a` points to `b`, `b` points to `a`) cannot reach refcount 0 on their own, so a
separate generational cyclic GC sweeps them. That is the only GC pause Python has, and it is small.
Depth, weakrefs, and `__del__` traps are covered in ch. 07.

**6. The GIL.** CPython has a Global Interpreter Lock: a single mutex that ensures only one thread
executes Python bytecode at a time. It exists because reference counting is not thread-safe without
it, and it makes single-threaded code fast and C-extension integration simple. The cost is that
CPU-bound multithreading does not use multiple cores: two threads crunching numbers run concurrently
but not in parallel. I/O-bound threads are fine, because the GIL is released during blocking I/O, and
for CPU parallelism you reach for `multiprocessing` or C extensions, with `asyncio` for I/O
concurrency. Python 3.13 ships an experimental free-threaded (no-GIL) build; treat it as not yet the
default in 2026. The full treatment, including 3.13t and `nogil`, is in ch. 19.

**7. The REPL.** There is no edit/compile/run cycle. Python ships a live interpreter. Paste an
expression and get its value. This is the tightest feedback loop available, and nothing in Java
matches it out of the box.

```text
$ python3
>>> from datetime import datetime
>>> datetime.now().isoformat()
'2026-06-14T10:31:02.184'
>>> [n*n for n in range(5)]
[0, 1, 4, 9, 16]
```

## In practice

Consider a microservice entry point, which is where the runtime model is most visible, because there
is no `main` method and imports run code. The following is a minimal FastAPI service, contrasted with
the Spring Boot main class a Java engineer would reach for reflexively.

**The Java reflex (Spring Boot):**

```java
@SpringBootApplication
public class OrderServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderServiceApplication.class, args);
    }
}
```

The JVM finds `main`, the framework scans the classpath, wires beans, and starts an embedded server.
The entry point is a method the runtime is told to call.

**The Python model (`app/main.py`):**

```python
"""Order service entry point. The module body IS the program — it runs top-to-bottom."""
import logging
import os

from fastapi import FastAPI

from app.routers import orders          # importing this RUNS app/routers/orders.py, fully
from app.db import engine, init_models  # importing this RUNS app/db.py, fully

logger = logging.getLogger("order-service")

# --- module-level code: executes once, at import time, in order ---
app = FastAPI(title="Order Service")
app.include_router(orders.router, prefix="/orders")


@app.on_event("startup")
def _startup() -> None:
    init_models(engine)
    logger.info("order-service ready (pid=%s)", os.getpid())


def main() -> None:
    """Programmatic launcher — handy for `python -m app.main`."""
    import uvicorn
    uvicorn.run("app.main:app", host="0.0.0.0", port=8080, reload=False)


# The guard: this block runs ONLY when the file is executed directly,
# NOT when another module imports it.
if __name__ == "__main__":
    main()
```

Consider how the interpreter reads this file. When `app/main.py` is loaded, Python executes every
top-level statement in order: the imports (which themselves run `orders.py` and `db.py`
top-to-bottom and cache them in `sys.modules`, so a second import is a dict lookup rather than a
re-run), then the `app = ` assignment, then `include_router`. Decorators like `@app.on_event` run at
definition time; they are function calls that register the wrapped function. There is no framework
hunting for a `main` method, because the module body did all the wiring as a side effect of being
imported.

The `if __name__ == "__main__":` guard is the closest thing to `public static void main`. When you
run `python -m app.main`, Python sets that module's `__name__` to `"__main__"` and the guard fires.
When `uvicorn app.main:app` imports the module to grab the `app` object, `__name__` is `"app.main"`,
the guard is skipped, and you do not accidentally start a second server. This guard is not optional
boilerplate. Without it, importing your module for testing or for the `app` object would execute your
launch code.

```text
order_service/
├── app/
│   ├── __init__.py     # makes `app` a package (≈ a JAR's package declaration)
│   ├── main.py         # entry module — the "main class" without a main method
│   ├── db.py
│   └── routers/
│       ├── __init__.py
│       └── orders.py
└── pyproject.toml      # ≈ pom.xml / build.gradle (ch. 01)
```

A package is a directory; `import app.routers.orders` resolves to a filesystem path under `sys.path`.
There is no sealed classpath fixed at launch. `sys.path` is a mutable list the running process can
read and modify. That flexibility is both useful and hazardous (see Gotchas).

## Tiered notes

**Senior developer.** Internalize the rule that assignment never copies. When you need an independent
object, request it explicitly: `b = a.copy()` (shallow) or `copy.deepcopy(a)` (deep). The Java habit
of trusting that `int` and `String` simply copy has no Python analog. Small ints feel value-like only
because they are immutable, so you cannot observe the sharing. The trap is reserved for mutable
objects (lists, dicts, your domain models), where shared identity silently couples two parts of your
code.

**Operations and platform.** Ship the source plus a locked environment, not a fat JAR. The `.pyc`
files in `__pycache__/` are a build-machine-local cache keyed by Python version and mtime; never
depend on them as artifacts, since CPython rebuilds them transparently. Your real artifact is the
source tree plus a pinned interpreter plus a frozen dependency set (the container image, ch. 01).
Remember also that imports run code: a module that does expensive work at import time, such as opening
database connections or reading config files, makes every `python -c`, every test collection, and
every worker fork pay that cost. Push side effects into functions called from the `__main__` guard or
a startup hook.

**Architecture.** The import-runs-code model makes the module top-level the de-facto wiring layer;
there is no separate DI container by default. This is convenient for small services and hazardous at
scale: import order becomes load-bearing, and circular imports (A imports B imports A) are a failure
mode the classpath never gave you. Architect modules so dependencies form a DAG. When you feel the
pull toward a Spring-style container, reach for explicit composition, such as a `wire()` function or a
library like `dependency-injector`, rather than letting import side effects become your application
graph.

**Applied to ML and LLM systems.** Because import runs top-to-bottom, a bare `import torch` or a model
`.from_pretrained(...)` at module level pins gigabytes into every worker the instant the file is
touched, which causes slow cold starts, OOM-killed pods, and serverless functions that time out before
serving a single request. Keep the heavy dependency out of the import graph: do the `import` inside
the function, and load the model exactly once through a cached factory so the process boots in
milliseconds and only the first real call pays the warmup. This is also what a FastAPI
`lifespan`/startup hook provides: it lets you preload deliberately after boot rather than as an import
side effect.

```python
from functools import lru_cache

@lru_cache(maxsize=1)
def get_model():
    # Heavy import lives HERE, not at module top — boot stays instant.
    import time  # stand-in for `import torch`
    print("loading model (first call only)...")
    time.sleep(2)                       # stand-in for ~GBs of weights
    return {"weights": "🧠", "version": 1}

def embed(text: str) -> int:
    model = get_model()                 # warms once; cached thereafter
    return len(text) * model["version"]

if __name__ == "__main__":
    print(embed("cold"))                # pays the 2s load
    print(embed("warm"))                # instant — same cached object
```

## Senior reflexes

- When you see `=` with a mutable on the right, ask whether you want a new object or another label.
  If new, call `.copy()` or `deepcopy()` explicitly. The default is to share.
- Reach for the REPL or `python -c` to settle any question about what a construct does rather than
  reasoning about it; the feedback loop is sub-second.
- Use `dis.dis(fn)` when you need to know what the interpreter does, but expect no JIT, so optimize by
  doing less work in Python rather than by warming a path.
- Put every script's executable body under `if __name__ == "__main__":` so the file is safe to import.
  Treat its absence as a warning sign.
- Suspect import side effects first when a service is slow to start, tests are slow to collect, or
  behavior changes depending on import order.
- Use `is` only for `None`, sentinels, and identity; use `==` for value. Write `x is None`, never
  `x == None`.

## Anti-patterns and gotchas

- **The aliasing bug, transferred from Java's primitive intuition.** A developer copies a config dict
  with `cfg2 = cfg1`, mutates `cfg2`, and watches `cfg1` change underneath a different request handler.
  In one production incident, a shared default `settings` dict mutated per-request leaked one tenant's
  feature flags into another's responses, a multi-tenant data bug rooted entirely in the assumption
  that assignment copies. Fix: `cfg2 = copy.deepcopy(cfg1)`, and prefer immutable config objects.

- **The mutable default argument.** In `def handler(items=[]):`, the list is created once, at
  function-definition time as a module-level side effect, and shared across every call. Java has no
  equivalent because default values are not a feature there. The list accumulates state between
  requests. Fix: `def handler(items=None): items = items or []`. Java developers typically encounter
  this once, often in production.

- **Heavy work at import time.** A module that opens a database connection or loads a 2 GB model at top
  level to be ready. Every test run, every `--help`, and every forked worker then pays for it, and an
  import-time failure crashes startup with a stack trace pointing at an `import` line rather than your
  logic. Fix: lazy-init inside functions or startup hooks, and keep the module top-level to definitions
  and cheap wiring.

- **Forgetting the `__main__` guard.** A worker module with a bare `app.run()` at the bottom. The
  moment a test or another service imports it for a helper, it tries to bind a port and blocks or
  crashes. Always guard the executable body.

## Practice

1. **(Microservice)** Build the `order_service/` package above for real: `main.py`, `db.py`,
   `routers/orders.py`, with `__init__.py` files. Add a `print("loading", __name__)` at the top of
   each module, then (a) run `python -m app.main` and (b) run `uvicorn app.main:app`. Observe the
   load order and confirm the `__main__` guard fires only in case (a). Explain why each line printed.

2. **(ML pipeline)** Write `featurize(rows, cache={})` with a mutable default `cache`. Call it twice
   with different `rows`. Demonstrate the shared-state bug, then fix it two ways: `cache=None` with
   in-body init, and a module-level `functools.lru_cache`. Compare the semantics.

3. **(LLM-backed service)** Write a 15-line module that, at import time, simulates loading an expensive
   resource (`time.sleep(2)` standing in for a model load) at top level. Measure import cost with
   `python -c "import yourmod"`. Refactor the load behind a `get_model()` function with
   `functools.cache`, prove import is now instant, and explain how this maps to a FastAPI `startup`
   hook versus module top-level.

Next: [01. Professional Tooling and Environments](01-tooling-environments.md)
