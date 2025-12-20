# 18. Context Managers, with and match

This chapter covers two control-flow features that Java engineers tend to underuse because
Java's equivalents are shallower. `with` provides deterministic setup and teardown around a
block, comparable to try-with-resources, but it works for any paired operation, not just
`close()`. `match` provides structural pattern matching. Java's switch has caught up on sealed
types and records, but Python's `match` destructures dicts and sequences directly, which is what
you need for JSON, database rows, and LLM tool-call payloads.

## The idea

A context manager controls a `with` block through two methods, `__enter__` and `__exit__`, the
way an iterator controls a `for` loop. As Raymond Hettinger has often noted, `with` is not only
for closing files. It factors out any "do X before, undo X after" pair, including transactions,
locks, timers, temporary configuration, and stdout redirection, and it guarantees the teardown
runs even on an exception, a `return`, or `sys.exit()`. `match` is the other half of the chapter:
declarative dispatch on the shape of data, not only its value.

---

## From Java

| Java / Spring | Python | Where it breaks |
|---|---|---|
| `try (var c = open()) { … }` | `with open() as c: …` | Java requires `AutoCloseable`; Python needs only `__enter__`/`__exit__`, any object, no interface to implement |
| `AutoCloseable.close()` | `__exit__(exc_type, exc, tb)` | `__exit__` *sees the exception* and can suppress it by returning truthy; `close()` can't swallow exceptions |
| try-with-resources (only resources) | `with` (any setup/teardown pair) | `with` isn't limited to "resources"; locks, timers, transactions, monkey-patches all qualify |
| `@Transactional` (AOP proxy, hidden) | a `with session.begin():` block (explicit) | Python makes the transaction boundary a *visible* block, not an annotation on a proxied method |
| multiple try-with-resources, one stmt | `with a() as x, b() as y:` | Python closes in **LIFO** order, same as Java |
| `switch` + sealed types + record patterns (Java 21) | `match`/`case` with class/sequence/mapping patterns | Python matches **dict shape and nested sequences** directly; Java needs records + deconstruction, no dict patterns |
| `default:` | `case _:` | `_` is the wildcard; it doesn't bind. There is no `else` on `match` |
| loop with a `found` boolean flag | `for … else:` | Java has no loop-`else`; the `else` runs only if the loop *didn't* `break` |

**Where the Java intuition breaks hardest.** In Java a `switch` matches a value (`case 200:`,
`case OK ->`). Python's `match` matches a structure: `case {"role": "user", "content": str(c)}`
destructures a dict, binds `c`, and type-checks it in one clause. And unlike `@Transactional`, a
Python transaction context manager is a real object you can inspect, test, and nest, with no
proxy magic and no surprise about why a self-invocation failed to roll back.

---

## Core mechanics

### The protocol: `__enter__` / `__exit__`

```python
class Tag:
    def __init__(self, name): self.name = name
    def __enter__(self):
        print(f"<{self.name}>")
        return self                      # value bound by `as`
    def __exit__(self, exc_type, exc, tb):
        print(f"</{self.name}>")
        return False                     # falsy → propagate any exception

with Tag("section") as t:
    print("  body")
# <section> /   body / </section>
```

`__enter__` runs at the top of the block, and whatever it returns is bound by `as` (often
`self`, but not always). `__exit__` runs on any exit, whether normal, via `return`, or via an
exception. Its three arguments are `None, None, None` on success, or the exception triple on
failure. Return truthy to suppress the exception; return falsy (or `None`) to let it propagate.
This is the capability that Java's `close()` lacks.

```python
class Suppressing:
    def __enter__(self): return self
    def __exit__(self, exc_type, exc, tb):
        if exc_type is ZeroDivisionError:
            print(f"swallowed {exc!r}")
            return True                  # exception stops here
        return False

with Suppressing():
    1 / 0
print("reached")                         # → swallowed ...; reached
```

### `@contextmanager`: the generator-based context manager (the default)

Writing a whole class for two methods is boilerplate. `contextlib.contextmanager` turns a
generator into a context manager: everything before `yield` is `__enter__`, the yielded value is
what `as` binds, and everything after `yield` is `__exit__` (ch17, where generators are the engine
here).

```python
import contextlib, time

@contextlib.contextmanager
def timed(label):
    start = time.perf_counter()
    try:
        yield                            # <- with-body runs here
    finally:
        dur = time.perf_counter() - start
        print(f"{label}: {dur*1000:.1f}ms")

with timed("query"):
    sum(range(1_000_000))
# query: 12.3ms
```

The `try/finally` around `yield` is required in practice: an exception in the with-body is
re-raised at the `yield` line, so without `finally` the teardown never runs and the resource
leaks. To suppress an exception with `@contextmanager`, catch it in the generator with `except`
and do not re-raise. The decorator inverts the default, so a caught and unraised exception is
suppressed.

### `suppress`, `ExitStack`, multiple managers

```python
import contextlib, os

# suppress: EAFP one-liner, replaces try/except: pass
with contextlib.suppress(FileNotFoundError):
    os.remove("/tmp/maybe-not-there.lock")

# multiple managers in one statement — closed LIFO (3.10+ parenthesized form)
with (
    open("a.txt") as a,
    open("b.txt", "w") as b,
):
    b.write(a.read())

# ExitStack: a DYNAMIC number of managers (you don't know how many up front)
def merge(paths: list[str]) -> str:
    with contextlib.ExitStack() as stack:
        files = [stack.enter_context(open(p)) for p in paths]
        return "".join(f.read() for f in files)   # all closed LIFO on exit
```

`ExitStack` is Python's answer to Go's `defer`: register cleanups at runtime, and they unwind in
reverse order when the block ends, even if you registered a variable number of them.

### Structural pattern matching: `match` / `case`

```python
def http_action(status: int):
    match status:
        case 200 | 201 | 204:                    # or-pattern
            return "ok"
        case 301 | 302 | 307 | 308:
            return "redirect"
        case int() if 400 <= status < 500:       # class pattern + guard
            return "client-error"
        case int() if status >= 500:
            return "server-error"
        case _:                                  # wildcard (no bind)
            return "unknown"
```

The more capable use is destructuring sequences, mappings, and class instances, binding parts as
you match:

```python
def describe(point):
    match point:
        case (0, 0):                     # literal sequence pattern
            return "origin"
        case (x, 0):                     # capture x, require y == 0
            return f"on x-axis at {x}"
        case (x, y) if x == y:           # guard
            return f"diagonal at {x}"
        case [first, *rest]:             # sequence with rest-capture
            return f"first={first}, {len(rest)} more"
        case _:
            return "no idea"

# Class patterns destructure by attribute (and by position via __match_args__)
from dataclasses import dataclass
@dataclass
class User: id: int; role: str

def gate(u):
    match u:
        case User(role="admin"):         # keyword sub-pattern
            return "full access"
        case User(id=uid, role="user"):  # capture uid
            return f"limited access for {uid}"
```

**Mapping patterns** match on dict shape, which is the central feature for JSON and tool-call
payloads. A mapping pattern matches a subset of keys (extra keys are fine), and `**rest` captures
the remainder:

```python
def route(req: dict):
    match req:
        case {"type": "book", "api": 2, "authors": [*names]}:
            return names
        case {"type": "book", "author": name}:
            return [name]
        case {"type": "movie", "director": name, **rest}:
            return name, rest            # rest = all other keys
        case {"type": kind}:
            raise ValueError(f"unhandled {kind!r}")
        case _:
            raise ValueError("not a record")
```

### `for…else` / `while…else` / `try…else`

The `else` on a loop runs only if the loop completed without a `break`, meaning the loop finished
with no early exit. It replaces the `found`-flag idiom.

```python
def find_admin(users):
    for u in users:
        if u.role == "admin":
            break
    else:
        raise LookupError("no admin found")   # only if no break fired
    return u

# try…else: code that runs ONLY if no exception was raised — keeps the try body minimal
try:
    conn = pool.acquire()
except PoolExhausted:
    log.warning("pool exhausted")
    raise
else:
    use(conn)        # not inside try → its exceptions aren't caught by the except above
```

---

## In practice: a database transaction manager and match-based request routing

Consider a microservice data layer. The goal is a transaction boundary that commits on success,
rolls back on any exception, and always releases the connection: the explicit, testable version
of Spring's `@Transactional` (ch26 covers SQLAlchemy sessions properly; this shows the shape).

```python
import contextlib

@contextlib.contextmanager
def unit_of_work(pool):
    """acquire → (commit | rollback) → release. Deterministic, visible, testable."""
    conn = pool.acquire()                        # __enter__: setup
    tx = conn.begin()
    try:
        yield conn                               # hand the session to the with-body
    except Exception:
        tx.rollback()                            # any failure → roll back
        raise                                    # re-raise: caller still sees the error
    else:
        tx.commit()                              # only commit if body succeeded
    finally:
        pool.release(conn)                       # ALWAYS release, even on rollback

# usage — the boundary is a visible block, not a hidden annotation
def transfer(pool, src, dst, amount):
    with unit_of_work(pool) as conn:
        conn.execute("UPDATE acct SET bal = bal - ? WHERE id = ?", (amount, src))
        conn.execute("UPDATE acct SET bal = bal + ? WHERE id = ?", (amount, dst))
    # commit happened here if no exception; rollback + raise otherwise
```

Now route a structured inbound request, which could equally be an LLM tool-call payload, on its
dict shape (ch03 of the patterns book treats a tool call as a typed, structured object, and
`match` is how you dispatch on it after validation):

```python
def handle(pool, msg: dict):
    match msg:
        # LLM tool-call shape: {"tool": "...", "args": {...}}
        case {"tool": "create_account", "args": {"owner": str(owner)}}:
            with unit_of_work(pool) as conn:
                conn.execute("INSERT INTO acct(owner, bal) VALUES (?, 0)", (owner,))
            return {"status": "created", "owner": owner}

        case {"tool": "transfer", "args": {"src": int(s), "dst": int(d), "amount": int(a)}} if a > 0:
            with unit_of_work(pool) as conn:      # transaction wraps the whole op
                transfer(pool, s, d, a)
            return {"status": "ok"}

        case {"tool": "transfer", "args": {"amount": int(a)}} if a <= 0:
            return {"status": "rejected", "reason": "amount must be positive"}

        # plain REST-style command
        case {"action": "get_balance", "id": int(acct_id)}:
            with unit_of_work(pool) as conn:
                row = conn.execute("SELECT bal FROM acct WHERE id = ?", (acct_id,)).one()
            return {"balance": row.bal}

        case {"tool": name}:
            raise ValueError(f"unknown tool: {name!r}")
        case _:
            raise ValueError(f"unroutable message: {msg!r}")
```

One `match` performs dispatch, destructuring, type-guarding, and capture together. The equivalent
Java is a chain of `instanceof`, `get("...")`, and null checks, or a Jackson deserialize followed
by a switch. The `int(s)` sub-pattern both requires the value to be an `int` and binds it,
combining shape and type validation in one clause. Treat this as the syntactic gate; semantic
validation still belongs in your anti-corruption layer (patterns ch03).

---

## Tiered notes

**Senior developer.** Reach for `@contextmanager` first: a generator with one `yield` is simpler
than a two-method class for the common case. Always wrap the `yield` in `try/finally` (or
`try/except/else`) or the teardown leaks on an exception. For `match`, remember that a bare name
in a pattern is a capture, not a comparison: `case OK:` binds everything to `OK`. To compare
against a constant, use a dotted name (`case Status.OK:`) or a literal. This catches most Java
developers once.

**Operations and platform.** Context managers are where you place deterministic resource
lifecycle: connection pools, file handles, locks, and OpenTelemetry spans
(`with tracer.start_as_current_span(...)`). `ExitStack` is the tool when the number of resources
is dynamic, such as a fan-out to N backends. For observability, a `@contextmanager` timer or span
wrapper around a code block costs almost nothing and gives you per-block latency without
scattering start and stop calls.

**Architecture.** The transaction context manager makes the transaction boundary explicit and
composable. Unlike Spring's proxy-based `@Transactional`, there is no self-invocation gotcha and
no hidden AOP. The trade-off is that there is no declarative cross-cutting; you write the `with`
where you mean it. `match` is well suited to a request-routing or command-dispatch boundary (CQRS
handlers, tool-call routers), but it is not a replacement for polymorphism. If behavior varies
per type and lives with the type, use classes; if dispatch logic is centralized and the data is
plain records (JSON, DTOs), use `match`.

**Applied to ML and LLM systems.** These two features pair well around an LLM call. A
`@contextmanager` wraps the request so that latency, token usage, and cost land in your trace
even on an exception (enter starts the timer; exit's `finally` records everything). And `match`
is a clean way to walk an Anthropic-style `response.content`, a list of typed blocks, dispatching
`text` versus `tool_use` without a chain of `isinstance` and `.get()` checks. The `int()` and
`str()` sub-patterns also serve as the type gate on tool inputs (ch03 of the patterns book:
validate at the boundary).

```python
import contextlib, time

@contextlib.contextmanager
def llm_span(model: str, usage_sink: list):
    span = {"model": model, "tokens": 0, "cost_usd": 0.0, "ok": False}
    start = time.perf_counter()
    try:
        yield span                                   # body fills in span["tokens"]
        span["ok"] = True
    finally:                                         # records on success AND error
        span["latency_ms"] = (time.perf_counter() - start) * 1000
        span["cost_usd"] = span["tokens"] / 1_000_000 * 25.0   # $25/Mtok output (Opus 4.8)
        usage_sink.append(span)

trace: list[dict] = []
with llm_span("claude-opus-4-8", trace) as span:
    # stand-in for response.content from client.messages.create(...)
    blocks = [
        {"type": "text", "text": "Booking that flight now."},
        {"type": "tool_use", "name": "book_flight", "input": {"dest": "Tokyo", "pax": 2}},
    ]
    span["tokens"] = 727                              # response.usage.output_tokens
    for block in blocks:
        match block:
            case {"type": "text", "text": str(t)}:
                print(f"text → {t}")
            case {"type": "tool_use", "name": str(name), "input": dict(args)}:
                print(f"call → {name}({args})")      # dispatch to your tool runner
            case {"type": kind}:
                raise ValueError(f"unhandled block: {kind!r}")

print(trace[0])   # {'model': 'claude-opus-4-8', 'tokens': 727, ..., 'ok': True}
```

---

## Senior reflexes

- For cleanup that always runs, use a `with` block rather than a hand-written `try/finally`. If
  it is paired setup and teardown, it is a context manager.
- If you are writing a class with only `__enter__` and `__exit__`, use `@contextmanager` instead,
  unless the manager needs to hold real state or be reused as an object.
- Replace `try/except: pass` with `with contextlib.suppress(Err):`, which expresses the same
  intent in one clearly scoped line.
- For a variable number of resources to clean up, use `ExitStack` (Python's `defer`).
- For a chain of `isinstance` or dict-key checks that dispatch on shape, use `match` with class
  and mapping patterns and guards.
- For a loop with a `found` flag that you check afterwards, use `for…else`.
- For routing an LLM tool-call or a JSON command, use `match` on the dict shape, with `int()` and
  `str()` sub-patterns as the type gate.

---

## Anti-patterns and gotchas

- **A `@contextmanager` generator with no `try/finally`.** An exception in the with-body skips the
  teardown entirely, leaking connections and leaving state unrestored. The `try` is required.
- **Returning truthy from `__exit__` by accident.** A truthy value suppresses the exception
  silently, which hides bugs. Return `False` or `None` unless you intend to swallow it.
- **Writing `case Status:` expecting a constant comparison.** A bare capitalized name is still a
  capture pattern; it matches anything and binds it. Use `Status.OK`, a literal, or
  `case x if x == STATUS`.
- **A `match` without a `case _:` fallback when the input is untrusted.** A `match` that falls
  through with no matching case simply does nothing; it is silent rather than an error. Add an
  explicit wildcard that raises.
- **Using `match` to dispatch on a single type's behavior.** That is polymorphism in disguise;
  put the method on the class. `match` is for centralized dispatch over plain records.
- **Putting too much in a `try` body and skipping `try…else`.** Only the lines that can raise the
  expected exception belong in `try`; the success-path code goes in `else` so it is not
  accidentally caught.
- **Forgetting that mapping patterns match a subset.** `case {"type": "x"}` succeeds even if the
  dict has 20 other keys. Do not assume an exhaustive shape; add the keys you actually require.

---

## Practice

1. **Retrying transaction manager.** Extend `unit_of_work` into a `@contextmanager` that retries
   the whole block up to N times on a transient `OperationalError` (deadlock or serialization
   failure), with exponential backoff, rolling back between attempts and committing on the first
   success. Write a test using a fake pool that fails twice and then succeeds. (Cross-reference
   ch26 for real SQLAlchemy sessions.)

2. **Tool-call router.** Given LLM tool-call payloads of the form `{"tool": str, "args": dict}`,
   write a `route(payload)` using `match` that handles at least four tools, validates argument
   types via `int()`, `str()`, and sequence sub-patterns and guards, rejects unknown tools with a
   clear error, and returns a normalized result dict. Add a malformed-payload test (missing `args`,
   wrong types) and confirm each lands on the right `case`. (Cross-reference patterns ch03;
   structured generation produces exactly these payloads.)

3. **`ExitStack` fan-out.** Write a function that opens connections to a runtime-determined list of
   backend services, runs a health check against each, and guarantees all connections close in LIFO
   order even if one check raises. Then rewrite a `try/except: pass` cleanup somewhere in your code
   using `contextlib.suppress`, and convert one loop-with-a-flag into `for…else`.

Next: [19. Concurrency Models and the GIL](19-concurrency-gil.md)
