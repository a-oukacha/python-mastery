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
