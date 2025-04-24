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
