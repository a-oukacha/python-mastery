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
