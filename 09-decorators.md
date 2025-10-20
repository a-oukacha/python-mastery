# 09. Decorators in Depth

A Java annotation is passive: inert metadata that sits on a method until a
framework's reflection or AOP proxy notices it at startup and decides to act on it. A Python
decorator is active code that runs. `@retry` is a function that executes the instant the
module is imported, takes your function, and returns a replacement. There is no framework in
the middle. The decorator is the framework.

## The idea

A decorator is a callable that takes a function and returns a function (Fluent Python ch9,
"Decorators 101"). That is the entire definition. The `@` is purely syntactic sugar:

```python
@retry
def call_llm(): ...

# is exactly, byte-for-byte:
def call_llm(): ...
call_llm = retry(call_llm)
```

Three facts make the whole chapter:

1. A decorator is a function (or any callable; a class works too).
2. It may replace the decorated function with a different one.
3. It runs immediately, at import or definition time, not when the function is later called.

That third fact is the one that surprises Java engineers, because it is where the annotation
analogy collapses. In Spring, `@Transactional` does nothing on its own; a `BeanPostProcessor` scans
for it later and wraps the bean in a proxy. In Python the wrapping is the decorator, and it has
already happened by the time `import` returns.

## From Java

| Java / Spring | Python | Note |
|---|---|---|
| `@Transactional`, `@Cacheable`, `@Retryable` | `@retry`, `@cache`, `@timed` | annotation = passive marker; decorator = active wrapper |
| Annotation processed by reflection / AOP proxy at startup | Decorator runs at import, returns the wrapper | no proxy, no container; the function is reassigned directly |
| `BeanPostProcessor` / `ProxyFactory` builds an interceptor chain | Stacked decorators = nested function calls | stacking order is explicit, not declared via `@Order` |
| `@interface Retry { int max() default 3; }` + `@Retry(max=5)` | decorator factory: `@retry(max=5)` | parameters need a *third* nesting level |
| Annotation visible via `method.getAnnotations()` at runtime | Decorator is invisible after the fact (unless you keep metadata) | use `functools.wraps` or you lose `__name__`/`__doc__` |
| AOP `@Around` advice wraps the join point | The wrapper closure wraps `func(*args, **kwargs)` | same shape, no aspect weaver |

**Where it breaks.** A Java developer reads `@retry(max=3)` and thinks of it as metadata that a framework reads
later and applies retry semantics to. That is wrong on every count. `retry(max=3)` is a function call that
happens during import; it returns a decorator; that decorator is called with your function; and it
returns the wrapper bound to the name. Three calls, all before your service serves one request. So a
bug in the decorator factory, for example opening a DB connection at module level, fails your app at
import rather than at runtime, which is a different failure class than Java engineers are used to.

## Core mechanics

### 1. The minimal decorator, and proof it runs at import time

```python
def register(func):
    print(f"  registering {func.__name__} at import time")
    return func  # returns the SAME function, unchanged — a registration decorator

print("module top: before definitions")

@register
def handle_orders(): ...

@register
def handle_users(): ...

print("module top: after definitions")
```

Importing this module prints, in order:

```
module top: before definitions
  registering handle_orders at import time
  registering handle_users at import time
module top: after definitions
```

The decorators fired during import, before anyone called the handlers. This is the import-time versus
runtime distinction that Fluent Python emphasizes in "When Python Executes Decorators."

### 2. The replacing decorator: closures do the work

Most real decorators define an inner function and return it, replacing the original. The inner
function reaches outward to the enclosing scope, which is a closure (ch08 on first-class
functions covers the scope rules):

```python
import functools, time

def timed(func):
    @functools.wraps(func)          # <-- preserve identity; see below
    def wrapper(*args, **kwargs):
        t0 = time.perf_counter()
        result = func(*args, **kwargs)   # `func` is a free variable, captured by closure
        elapsed = time.perf_counter() - t0
        print(f"[{elapsed*1000:.2f}ms] {func.__name__}")
        return result
    return wrapper

@timed
def embed(text: str) -> list[float]:
    time.sleep(0.05)
    return [0.1, 0.2, 0.3]

embed("hello")        # [50.12ms] embed
```

`wrapper` closes over `func`. After `embed = timed(embed)`, the name `embed` points at `wrapper`,
and `wrapper` remembers the original via its closure cell (`embed.__wrapped__` even hands it back).

### 3. Why `functools.wraps` is mandatory

Without it, your wrapper masks the wrapped function's identity: its `__name__`, `__doc__`,
`__module__`, signature, and type hints. That breaks logging, `help()`, OpenAPI generation (FastAPI
reads the signature), and test reporting.

```python
def timed_bad(func):
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper                       # NO @wraps

@timed_bad
def health(): ...

print(health.__name__)    # 'wrapper'  -- identity lost
```

`@functools.wraps(func)` copies the relevant attributes from `func` onto `wrapper` (and sets
`__wrapped__`). Treat it as mandatory boilerplate, comparable to `@Override` discipline in Java.

### 4. Parametrized decorators: the three-level nest

To pass arguments you build a decorator factory: a function that takes the parameters and returns a
decorator (Fluent Python, "Parameterized Decorators"). That is three nested levels:

```python
import functools, time, random

def retry(max_attempts: int = 3, base_delay: float = 0.2,
          exceptions: tuple[type[Exception], ...] = (Exception,)):
    def decorator(func):                              # level 2: the actual decorator
        @functools.wraps(func)
        def wrapper(*args, **kwargs):                 # level 3: the runtime wrapper
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions as exc:
                    if attempt == max_attempts:
                        raise
                    delay = base_delay * 2 ** (attempt - 1)   # exponential backoff
                    print(f"  attempt {attempt} failed ({exc}); retrying in {delay:.2f}s")
                    time.sleep(delay)
        return wrapper
    return decorator                                  # level 1 returns level 2

@retry(max_attempts=4, base_delay=0.1, exceptions=(ConnectionError,))
def flaky_call():
    if random.random() < 0.7:
        raise ConnectionError("upstream timeout")
    return {"ok": True}
```

`@retry(max_attempts=4, ...)` calls `retry` at import, which returns `decorator`, which is then
applied to `flaky_call`. Mind the trap: `@retry` without parentheses passes `flaky_call` as
`max_attempts`, a common bug. With a factory you must call it: `@retry()`.

### 5. Stacking order: bottom-up application, top-down execution

```python
@timed
@retry(max_attempts=3)
def fetch(): ...

# desugars to:  fetch = timed(retry(max_attempts=3)(fetch))
```

Decorators apply bottom-up, innermost first: `retry` wraps `fetch`, then `timed` wraps that.
At call time execution flows top-down: `timed`'s timer starts, then `retry`'s loop runs, then
`fetch`. So `timed` measures the total time including all retries. Swap them and `timed` measures
a single attempt. Order is a design decision, like Spring's `@Order` on AOP advice, but it is explicit
and positional.

### 6. Class-based decorators

A class whose instances are callable (`__call__`) is also a valid decorator. This is useful when the
decorator needs state, such as a call counter or a circuit breaker:

```python
class CountCalls:
    def __init__(self, func):
        functools.update_wrapper(self, func)   # the class-based equivalent of @wraps
        self.func = func
        self.count = 0

    def __call__(self, *args, **kwargs):
        self.count += 1
        print(f"  {self.func.__name__} called {self.count}x")
        return self.func(*args, **kwargs)

@CountCalls
def ping(): return "pong"

ping(); ping()        # ping called 1x / ping called 2x
print(ping.count)     # 2  -- state lives on the instance
```

### 7. Stdlib decorators you'll actually reach for

```python
from functools import cache, lru_cache, singledispatch, cached_property

@cache                         # unbounded memoization (3.9+); equivalent to lru_cache(maxsize=None)
def factorial(n: int) -> int:
    return 1 if n < 2 else n * factorial(n - 1)

@lru_cache(maxsize=2**14)      # bounded — evicts least-recently-used; safe for long-lived services
def tokenize(text: str) -> tuple[str, ...]:
    return tuple(text.lower().split())

@singledispatch                # type-based dispatch — the Pythonic alternative to method overloading
def serialize(value) -> str:
    raise TypeError(f"no serializer for {type(value)}")

@serialize.register
def _(value: int) -> str: return f"int:{value}"

@serialize.register
def _(value: list) -> str: return "list:" + ",".join(serialize(v) for v in value)

serialize(42)        # 'int:42'
serialize([1, 2])    # 'list:int:1,int:2'
```

`@property` (and `@cached_property`) turn a method into a managed attribute. This is a preview of
ch22 on property and descriptors, where the descriptor protocol behind them is unpacked.

## In practice

A microservice route that calls an LLM is a natural place to stack cross-cutting concerns such as
retries, timeouts, caching, and metrics, the same concerns Spring would weave with `@Retryable`,
`@Cacheable`, and Micrometer's `@Timed`. In Python you compose them as decorators, and because they are
plain functions you control them completely.

```python
import functools, time
from collections import defaultdict

# --- a metrics registry, populated at import via a registration decorator ---
METRICS: dict[str, dict] = defaultdict(lambda: {"count": 0, "total_ms": 0.0, "errors": 0})

def metered(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        m = METRICS[func.__name__]
        m["count"] += 1
        t0 = time.perf_counter()
        try:
            return func(*args, **kwargs)
        except Exception:
            m["errors"] += 1
            raise
        finally:
            m["total_ms"] += (time.perf_counter() - t0) * 1000
    return wrapper

def retry(max_attempts=3, base_delay=0.2, exceptions=(Exception,)):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions:
                    if attempt == max_attempts:
                        raise
                    time.sleep(base_delay * 2 ** (attempt - 1))
        return wrapper
    return decorator

# --- the wrapped LLM call: metrics OUTSIDE, retry INSIDE ---
@metered                                          # measures total wall-clock incl. retries
@retry(max_attempts=3, exceptions=(TimeoutError, ConnectionError))
@functools.lru_cache(maxsize=1024)                # identical prompts skip the network entirely
def complete(prompt: str) -> str:
    # ... real call to the inference gateway (ch24 — FastAPI, ch29 — reliability) ...
    return f"completion for: {prompt[:20]}"

complete("summarize the Q3 report")
complete("summarize the Q3 report")               # served from lru_cache — no retry, ~0ms
print(dict(METRICS["complete"]))
# {'count': 2, 'total_ms': 3.1, 'errors': 0}
```

Read the stack from the function upward: a call hits `metered` (timer and counter), then `retry` (loop),
then `lru_cache` (memo check), then the network. Cache hits short-circuit before retry even runs,
which is why `lru_cache` sits innermost. This is your Spring interceptor chain, but the
ordering is visible in three lines instead of buried in `@Order` and proxy configuration.

Note that `functools.cache` and `lru_cache` are not thread-safe for eviction in a way you should rely
on for correctness across processes, and they key arguments by hash value, so use them only on functions
with hashable arguments and no side effects. For a shared, multi-replica
cache you want Redis behind a custom `@cache` decorator, not the in-process one (see Practice 3).

## Tiered notes

**Senior developer.** `functools.wraps` is not optional polish; it is how the wrapped function keeps
its `__name__`, docstring, and signature. FastAPI, Pydantic, Click, and pytest all introspect
the signature, and a wrapper without `@wraps` silently breaks dependency injection and OpenAPI schema
generation. When you genuinely need the wrapper to expose a different signature, reach for
`functools.wraps` plus `__signature__`, or `inspect.signature` manipulation, but know that you are off the
common path.

**Operations and platform.** Because decorators run at import, a decorator that does I/O at module
load (opens a connection, reads a config file, calls a remote service) moves that failure into your
startup and health-check window and slows cold starts, which is painful in serverless and in
Kubernetes readiness probes. Keep import-time decorator work to pure registration and defer all I/O
into the wrapper, which runs at runtime. Expose decorator-collected metrics (the `METRICS` registry above)
through your `/metrics` endpoint so Prometheus scrapes per-route latency and error counts for free.

**Architecture.** Decorators are Python's answer to AOP cross-cutting concerns, but with a critical
difference: there is no container deciding whether to apply them. That is more transparent, because you can
read the stack, but less centralized, since no single place enforces "every external call must have a
timeout." For a fleet of services, codify the standard stack (`@metered @retry @timeout`) in a
shared internal library and lint for its presence on route handlers, or you will get drift. On the build-versus-buy
question for retries and circuit-breaking, `tenacity` is the mature library; reach for it over a hand-rolled
`@retry` once you need jitter, retry-on-result, and async support (ch29).

**Applied to ML and LLM systems.** LLM gateways fail in two ways, and a decorator must tell them apart.
Transient errors (`429` rate limits, `503`/`502` overload, socket timeouts) are worth retrying
with exponential backoff plus jitter. The jitter desynchronizes a fleet of clients so they do not
all retry on the same beat and overwhelm the API again. Permanent errors (a `4xx` bad request, a
content refusal, an auth failure) must fail fast, because retrying only burns latency and tokens. So
your `@retry` discriminates on exception type, never blindly on `Exception`.

```python
import functools, time, random

class TransientError(Exception): ...   # 429 / 5xx — back off and retry
class PermanentError(Exception): ...   # 4xx / refusal — never retry

def retry_llm(max_attempts: int = 5, base: float = 0.5, cap: float = 8.0):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except PermanentError:
                    raise                                    # give up immediately
                except TransientError:
                    if attempt == max_attempts:
                        raise
                    backoff = min(cap, base * 2 ** (attempt - 1))
                    delay = backoff * (0.5 + random.random())   # full jitter
                    print(f"  transient; retry {attempt} in {delay:.2f}s")
                    time.sleep(delay)
        return wrapper
    return decorator

@retry_llm()
def call_model(prompt: str) -> str:                          # stand-in SDK call
    if random.random() < 0.6:
        raise TransientError("429 rate limit")
    return f"answer for: {prompt[:20]}"

print(call_model("summarize the Q3 report"))
```

Pair this with `@functools.lru_cache` innermost (as in the example above) so that identical prompts
never pay the API twice. Caching is the cheapest reliability and cost improvement an LLM service has.

## Senior reflexes

- When you need a cross-cutting concern on a function, use a decorator. This covers logging, timing, auth, retry,
  caching, rate-limiting, and feature flags. If you are copy-pasting a try/except retry block, stop and
  extract a decorator.
- When writing any decorator, `@functools.wraps(func)` is the first line of the wrapper, always.
  For class-based decorators, use `functools.update_wrapper(self, func)`.
- When a decorator needs arguments, use three levels, and remember the parentheses at the call site:
  `@retry()`, not `@retry`.
- When stacking, ask what each layer sees. Put caching innermost (to skip work), metrics
  outermost (to measure everything), and auth above caching (so you do not serve cached data to an unauthorized
  caller).
- When a decorator behaves strangely at startup, remember it runs at import. A `print` or a debugger
  breakpoint in the decorator body (not the wrapper) fires once per decorated function, during
  import.
- When you need per-call state (a counter or breaker), use a class-based decorator with `__call__`.

## Anti-patterns and gotchas

- Forgetting `@wraps`. The symptom is that logs say `wrapper` everywhere, `help()` is useless, FastAPI
  generates a broken OpenAPI schema, and pytest cannot name your test. The fix is to add `functools.wraps`.
- `@retry` without parentheses on a factory. `@retry` passes your function as the first positional
  argument (`max_attempts`), and the "decorator" returns something unexpected, usually a confusing `TypeError` at
  call time. Factories must be invoked: `@retry()`.
- Doing I/O at import time inside the decorator body. Opening DB or HTTP connections in the
  decorator (not the wrapper) runs them during import. This slows startup, turns a runtime error into an
  import crash, and breaks in CI where the resource is not available. Keep import-time work pure.
- `lru_cache` on methods or on unhashable arguments. Caching a bound method leaks `self` and pins
  instances in memory (a memory leak); unhashable arguments (`list`, `dict`) raise `TypeError`. Use
  `cached_property` for per-instance memoization.
- Mutable default arguments leaking through the factory. `def retry(exceptions=[])` shares one
  list across every decoration, the same mutable-default trap as anywhere (ch08). Use a tuple
  default, or `None` and assign inside.
- Assuming the annotation mental model. This means expecting a framework to read your decorator's
  arguments later. There is no later; it already ran. The decorator's effect is baked in at import.
- Wrong stacking order. `@timed` below `@retry` measures one attempt, not the total; auth
  below caching serves cached responses to unauthenticated callers. Order is correctness, not
  style.

## Practice

1. **`@timeout` decorator (microservice).** Write a parametrized `@timeout(seconds=2.0)` that raises
   `TimeoutError` if the wrapped function runs too long (use a thread with `concurrent.futures`, or
   `signal.alarm` for the synchronous main-thread case). Stack it correctly with your `@retry` so that a single
   slow attempt times out and retries, and confirm with a function that sleeps randomly.

2. **Registration router (microservice).** Build a `@route("/embed", method="POST")` decorator
   factory that registers handlers into a `dict` keyed by `(method, path)` at import time, a
   minimal Flask or FastAPI-style router. Then write a `dispatch(method, path, body)` function that
   looks up and calls the handler. Prove the registration happens at import by printing the registry
   before any request.

3. **Redis-backed `@cache` (LLM service).** Replace the in-process `lru_cache` on `complete()` with
   a custom `@cache(ttl=300)` decorator factory that hashes the prompt to a key, checks Redis
   (`fakeredis` is fine for the exercise), returns the cached completion on hit, and stores on miss
   with a TTL. Discuss why this belongs innermost in the stack and what `@wraps` buys you here.

Next: [10. Type Hints and Static Typing](10-type-hints.md)
