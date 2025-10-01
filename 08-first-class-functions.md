# 08. Functions as First-Class Objects

## The idea

In Java, the unit of behavior is the object: to pass code around you wrap it in a
type (`Function`, `Runnable`, a `@FunctionalInterface`). In Python the function is the object.
You assign it, pass it, return it, store it in a dict, and attach attributes to it, with no wrapper, no
interface, and no `new`. "First-class" means a function has every right that any other value has. Once you
internalize that, much of Python's design (callbacks, registries, decorators, strategies) stops
looking like magic and starts looking like ordinary plumbing.

A function in Python is a value of type `function`. `len`, `lambda x: x+1`, a method, a class, and an
object with `__call__` are all callables, meaning things the `()` operator accepts. The whole chapter is
one consequence of that: when behavior is a value, you build systems by moving behavior around
instead of subclassing to inject it. Decorators (ch. 09) are the main application; here we lay the
machinery they stand on.

---

## From Java

| Java | Python | Notes |
|---|---|---|
| `@FunctionalInterface interface Fn` | *(nothing)* | any callable works; no interface to declare |
| `Function<T,R>` | a function / lambda | `f(x)` instead of `f.apply(x)` |
| `Supplier<T>` | `Callable[[], T]` (a zero-arg callable) | `s()` instead of `s.get()` |
| `Consumer<T>` | `Callable[[T], None]` | `c(x)` instead of `c.accept(x)` |
| `BiFunction<A,B,R>` | a 2-arg function | `operator.add` is one |
| method reference `String::toUpperCase` | bound/unbound method, or `str.upper` | `str.upper` is a plain callable |
| `() -> compute()` lambda | `lambda: compute()` | Python lambda is *expression-only* |
| `x -> { stmt; return y; }` block lambda | not allowed; use `def` | no statements in a lambda body |
| `stream().map(f).filter(p)` | `[f(x) for x in xs if p(x)]` | comprehension beats `map`/`filter` |
| `Function.identity()` | `lambda x: x` (or `operator` fns) | |
| object implementing `Function` | class with `__call__` | a *callable instance* with state |
| `Predicate<T>` registry `Map<String,Fn>` | `dict[str, Callable]` | the tool-registry pattern below |

**Where the analogy breaks.** Java's functional types are a retrofit: the JVM has no function
values, so `Function<T,R>` is an interface and a lambda is sugar for an anonymous class implementing
it. The type is the contract, so `Function` and `Supplier` are different types even though both wrap
zero-or-one-argument code. Python has none of that. There is one type, `function`, and whether something fits is
answered at call time by arity and duck typing, not by a nominal interface. The practical consequences are
threefold. First, Python has no `@FunctionalInterface` because there is nothing to annotate: every def is already
a value. Second, Python's `lambda` is deliberately restricted to a single expression, so you cannot port a
Java block-lambda, and the language is steering you toward a named `def`. Third, a Java method reference like
`obj::method` carries the receiver; in Python `obj.method` is a bound method (a distinct callable
that remembers `self`), while `Cls.method` is an unbound function you must pass `self` to, a
distinction with no Java equivalent. Treat Java's `Function`, `Supplier`, and `Consumer` as documentation of
intent that you will express with `typing.Callable`, not as types you must instantiate.

---

## Core mechanics

### Functions are objects: assign, store attributes, introspect

```python
def factorial(n):
    """returns n!"""
    return 1 if n < 2 else n * factorial(n - 1)

f = factorial                  # assign — no wrapper, no .apply
print(f(5))                    # 120
print(factorial.__name__)      # 'factorial'
print(factorial.__doc__)       # 'returns n!'
print(type(factorial))         # <class 'function'>

factorial.calls = 0            # hang an arbitrary attribute on it (frameworks rely on this)
print(factorial.calls)         # 0
```

### Higher-order functions: take a function, return a function

```python
fruits = ['strawberry', 'fig', 'apple', 'cherry', 'raspberry', 'banana']
print(sorted(fruits, key=len))                  # sort by length
print(sorted(fruits, key=lambda w: w[::-1]))    # sort by reversed spelling

def make_multiplier(factor):
    def multiply(x):            # returns a function
        return x * factor
    return multiply

triple = make_multiplier(3)
print(triple(10))               # 30
```

### `lambda` and its deliberate limits

```python
add = lambda a, b: a + b        # legal, but PEP 8 says: just use def
print(add(2, 3))                # 5

# The body is ONE expression. These are syntax errors:
#   lambda x: x = 1             # no assignment statement
#   lambda x: (print(x); x)    # no multiple statements
#   lambda x: return x         # no return statement
```

Fluent Python, quoting Fredrik Lundh, offers a rule: if a lambda is hard to read, name it. Write a comment for
what it does, turn the comment into a name, convert it to a `def`, and delete the comment. Lambdas earn their
keep only as throwaway arguments to higher-order functions.

### The nine flavors of callable

`callable(obj)` is the only safe test. Nine kinds of object accept `()`:

```python
class Adder:
    def __call__(self, a, b): return a + b      # 6. callable instance
def gen():            yield 1                    # 7. generator function
async def coro():     return 1                   # 8. native coroutine function
async def agen():     yield 1                    # 9. async generator function

checks = [
    lambda x: x,        # 1. user-defined function (def or lambda)
    len,                # 2. built-in function (C)
    dict.get,           # 3. built-in method (C)
    Adder.__call__,     # 4. method (defined in a class body)
    Adder,              # 5. class — calling it runs __new__ then __init__
    Adder(),            # 6. instance with __call__
    gen, coro, agen,    # 7,8,9
]
print([callable(c) for c in checks])   # all True
print(callable("not a function"))      # False
```

### Callable instances: a function with state

A class with `__call__` is the function-with-memory pattern, and the object-oriented root of decorators:

```python
import random
class BingoCage:
    def __init__(self, items):
        self._items = list(items)        # local copy: no side effects on caller's list
        random.shuffle(self._items)
    def __call__(self):                  # invoke the instance like a function
        try:
            return self._items.pop()
        except IndexError:
            raise LookupError('pick from empty BingoCage')

bingo = BingoCage(range(3))
print(bingo())          # e.g. 1   — never repeats, unlike random.choice
print(callable(bingo))  # True
```

### `operator`: operators as functions (replaces one-trick lambdas)

```python
from functools import reduce
from operator import mul, itemgetter, attrgetter, methodcaller

print(reduce(mul, range(1, 6)))              # 120  — instead of lambda a,b: a*b

rows = [('Tokyo', 'JP', 36.9), ('Delhi', 'IN', 21.9), ('Mexico', 'MX', 20.1)]
print(sorted(rows, key=itemgetter(1)))       # sort by field 1 (country code)
cc_pop = itemgetter(1, 2)                     # multiple indices -> tuple
print(cc_pop(rows[0]))                        # ('JP', 36.9)

upcase = methodcaller('upper')               # like obj::method, by name
print(upcase('hello'))                        # 'HELLO'
hyphen = methodcaller('replace', ' ', '-')   # freezes extra args too
print(hyphen('a b c'))                        # 'a-b-c'
```

### `functools.partial`: freeze arguments (Java's currying, built in)

```python
from functools import partial
from operator import mul
import unicodedata

triple = partial(mul, 3)               # bind first positional arg
print(triple(7))                       # 21
print(list(map(triple, range(1, 5))))  # [3, 6, 9, 12]

nfc = partial(unicodedata.normalize, 'NFC')   # adapt 2-arg fn to 1-arg callback
print(nfc('café') == nfc('café'))  # True — both normalize to 'café'
print(triple.func, triple.args)               # <built-in function mul> (3,)
```

### Closures and `nonlocal`: free variables that outlive their scope

```python
def make_averager():
    count = 0
    total = 0
    def averager(value):
        nonlocal count, total      # without this, `count += 1` makes a NEW local -> UnboundLocalError
        count += 1
        total += value
        return total / count
    return averager

avg = make_averager()
print(avg(10), avg(20), avg(30))   # 10.0 15.0 20.0  — state lives in the closure
print(avg.__code__.co_freevars)    # ('count', 'total')
print([c.cell_contents for c in avg.__closure__])  # [3, 60.0]
```

A free variable is a name used in `averager` but bound in the enclosing scope. Reading it works
automatically; rebinding an immutable value (`count += 1`) requires `nonlocal`, or Python treats it as a
brand-new local and raises `UnboundLocalError`. This is the most common closure trap for Java developers, because Java's
captured locals are effectively final, so you never encounter it there.

### `map`/`filter` vs comprehensions: prefer the comprehension

```python
nums = range(6)
print(list(map(lambda n: n*n, filter(lambda n: n % 2, nums))))  # [1, 9, 25]
print([n*n for n in nums if n % 2])                             # [1, 9, 25]  — clearer, no lambdas
```

---

## In practice: an LLM tool registry with pluggable handlers

A representative first-class-functions system in an LLM gateway has three parts: a tool registry (a `dict[str,
Callable]` mapping a tool name the model emits to the Python code that runs it), pluggable
strategy callbacks, and a configured callable handler that carries state across calls. This is
the runtime behind tool or function calling (LLM Architecture Patterns ch. 03). The schema is the
contract; this is the dispatch.

```python
from __future__ import annotations
from dataclasses import dataclass, field
from functools import partial, reduce
from operator import add
from typing import Any, Callable

# A tool is just a callable. The registry is just a dict name -> callable.
ToolFn = Callable[..., Any]
REGISTRY: dict[str, ToolFn] = {}

def tool(name: str) -> Callable[[ToolFn], ToolFn]:
    """Register a function as an LLM tool under `name` (preview of ch.09 decorators)."""
    def register(fn: ToolFn) -> ToolFn:
        REGISTRY[name] = fn
        return fn                      # return the function unchanged — it's still first-class
    return register

@tool("get_weather")
def get_weather(city: str) -> str:
    return f"{city}: 21°C, clear"

@tool("sum_numbers")
def sum_numbers(values: list[float]) -> float:
    return reduce(add, values, 0.0)    # operator.add instead of a lambda

def dispatch(tool_call: dict[str, Any]) -> Any:
    """Run a model-emitted tool_use {'name':..., 'args':{...}} against the registry."""
    fn = REGISTRY.get(tool_call["name"])
    if fn is None:
        raise LookupError(f"unknown tool: {tool_call['name']!r}")
    return fn(**tool_call["args"])      # behavior selected by data, not by an if/elif ladder

print(dispatch({"name": "get_weather", "args": {"city": "Lyon"}}))
print(dispatch({"name": "sum_numbers", "args": {"values": [1, 2, 3]}}))
```

**Functions as strategies.** A retry policy is behavior, so pass it as a callable, with no `RetryStrategy`
interface and no subclassing:

```python
def call_with_retry(fn: ToolFn, *args, should_retry: Callable[[Exception], bool], tries: int = 3):
    for attempt in range(1, tries + 1):
        try:
            return fn(*args)
        except Exception as exc:
            if attempt == tries or not should_retry(exc):
                raise

is_transient = lambda e: isinstance(e, (TimeoutError, ConnectionError))   # the strategy, as a value
# call_with_retry(model.complete, prompt, should_retry=is_transient)
```

**A configured callable as a handler.** When a callback needs both configuration and state, such as a token
budget enforced across every model call, reach for `__call__` rather than a closure. It is introspectable,
testable, and carries its config explicitly:

```python
@dataclass
class BudgetedHandler:
    """A pluggable callback that meters token spend across calls — a callable with state."""
    max_tokens: int
    spent: int = field(default=0)

    def __call__(self, prompt: str, model_fn: ToolFn) -> str:
        cost = len(prompt.split())               # toy estimate
        if self.spent + cost > self.max_tokens:
            raise RuntimeError(f"budget exceeded: {self.spent}+{cost} > {self.max_tokens}")
        self.spent += cost
        return model_fn(prompt)

handler = BudgetedHandler(max_tokens=10)          # configured once
fake_model = partial(str.format, "answer to: {}") # a model stub via partial
print(handler("explain first class functions", fake_model))
print(f"spent={handler.spent}")                   # state persists on the instance
```

The registry, the strategy callback, and the callable handler are the same idea applied three ways:
behavior is a value you store, pass, and configure. In Java each would be an interface, an
implementation class, and DI wiring; in Python it is a dict, a parameter, and a dataclass with
`__call__`.

---

## Tiered notes

**Senior developer.** Prefer a comprehension over `map`/`filter` with `lambda`; it reads better and
skips the lambda. Keep `map`/`filter` for when you already have a named function (`map(json.loads,
lines)`). Reach for `operator` (`itemgetter`, `attrgetter`, `methodcaller`, `mul`, `add`) before
writing a one-trick lambda; `key=itemgetter(1)` says "sort by field 1" more clearly than `key=lambda r:
r[1]`. Know the difference between bound and unbound: `obj.method` is a bound method (a callable carrying `self`) you
can drop straight into a registry, while `Cls.method` is the plain function.

**Operations and platform.** A `partial` keeps `.func`, `.args`, and `.keywords`, which makes it debuggable and
picklable for multiprocessing in a way a `lambda` is not. Lambdas and local closures cannot be
pickled, which silently breaks `ProcessPoolExecutor` and Celery task arguments. For an ML or batch pipeline
that fans work across processes, build per-worker callables with `partial(process, config=cfg)`, never
with a closure. Callable instances pickle fine if their attributes do, which is another reason to
prefer `__call__` over a closure for stateful handlers crossing a process boundary.

**Architecture.** The registry-of-callables is the Strategy pattern and a command
dispatch table with the ceremony removed. Where Java reaches for a `Map<String, Handler>` plus an
interface plus Spring `@Component` scanning, Python uses a module-level dict and a decorator. The
trade-off is that you lose compile-time guarantees that every entry conforms (there is no interface to enforce
arity), so the boundary where model output meets your registry is where you validate the call
shape (ch. 03's anti-corruption layer). First-class functions make wiring trivial, which is exactly why
the validation must be deliberate.

**Applied to ML and LLM systems.** LLM tool calling is a registry of callables. The model never runs your
code; it emits a `tool_use` block (`{"name": ..., "input": {...}}`), you look the name up in a
`dict[str, Callable]` and call `fn(**block["input"])`, then feed the return value back as the
`tool_result`. The dict is the contract between model and runtime, with no `if/elif` ladder and no
`switch`. This is provider-agnostic: the block shape above is what the Anthropic Messages API
returns in `response.content`, so the same `dispatch` drives a real agent loop unchanged.

```python
from typing import Any, Callable

TOOLS: dict[str, Callable[..., Any]] = {}            # the registry — name -> callable

def register(name: str) -> Callable[[Callable], Callable]:
    def wrap(fn: Callable) -> Callable:
        TOOLS[name] = fn                             # store the function; return it unchanged
        return fn
    return wrap

@register("get_weather")
def get_weather(city: str) -> str:
    return f"{city}: 21°C, clear"

@register("add")
def add(a: float, b: float) -> float:
    return a + b

def dispatch(tool_use: dict[str, Any]) -> Any:       # tool_use = a model's tool_use block
    fn = TOOLS.get(tool_use["name"])
    if fn is None:                                    # validate at the model/runtime boundary
        return {"error": f"unknown tool: {tool_use['name']!r}"}
    return fn(**tool_use["input"])                    # behavior selected by data, not control flow

# What the model emits; you dispatch and return the result for the next turn:
print(dispatch({"name": "get_weather", "input": {"city": "Lyon"}}))  # Lyon: 21°C, clear
print(dispatch({"name": "add", "input": {"a": 2, "b": 3}}))          # 5.0
print(dispatch({"name": "nope", "input": {}}))                       # {'error': "unknown tool: 'nope'"}
```

---

## Senior reflexes

- When you need to inject behavior, the first instinct is to pass a function or callable as a parameter, not to
  define an ABC and a subclass. Strategy is a parameter in Python.
- To dispatch on a string or type, reach for a `dict[str, Callable]`, not an `if/elif` ladder or a
  `match`. Adding a case means adding a dict entry, often via a `@register` decorator.
- A lambda longer than roughly one clause is a warning sign. Name it with `def`. If a lambda has a conditional and
  a method call, it is a function in disguise.
- `lambda a, b: a + b` is a warning sign too. That is `operator.add`. Reaching for `operator` and `itemgetter` is the
  habit that separates Pythonic code from Java-ported code.
- For a callback with config or memory, use a closure for one small captured value, and a callable class
  (`__call__`) the moment there is real state or you want to test, introspect, or pickle it.
- To adapt an N-argument function to an M-argument callback API, use `functools.partial` immediately, rather than writing a
  wrapper lambda.

---

## Anti-patterns and gotchas

- Calling a function value with `.apply()`, `.get()`, or `.accept()`. This is Java muscle memory. A
  Python callable is invoked with `f(x)` directly. There is no `apply`.
- Late-binding closures in a loop. The classic case:
  ```python
  handlers = [lambda: i for i in range(3)]
  print([h() for h in handlers])     # [2, 2, 2] — NOT [0,1,2]!
  ```
  Each lambda closes over the variable `i`, not its value at creation. Fix it with a default argument
  (`lambda i=i: i`) or `partial(operator.itemgetter, i)`. Java's "effectively final" rule prevents
  this entirely, so it surprises Java developers.
- `UnboundLocalError` from rebinding a free variable. `count += 1` inside a nested function
  without `nonlocal` creates a new local and raises. Mutating a captured list or dict works without
  `nonlocal` (you are not rebinding the name); rebinding an int or str requires it.
- The block-lambda habit. Trying to cram statements into a `lambda` (assignment, `try`, multiple
  lines). Python will not allow it, and that is a signal to write a `def`, not to fight the syntax.
- Pickling a lambda or closure across processes. `ProcessPoolExecutor(...).map(lambda x: ..., xs)`
  fails with `PicklingError`. Use a module-level function or a `partial` of one.
- Mutable default argument. In `def add(x, items=[])` the list is created once at def time
  and shared across calls (it is an attribute of the function object). Use `items=None` then
  `items = items or []`. This is a first-class-functions trap because the default lives on the function
  value.

---

## Practice

1. **Tool registry, finished.** Extend the `@tool` registry: add `list_tools()` returning sorted
   names, and a `dispatch_safe(call)` that catches `LookupError`/`TypeError` (wrong args) and returns
   a structured `{"error": ...}` instead of raising. This is the anti-corruption boundary for model-emitted
   tool calls (ch. 03). Verify that a bad tool name and a missing argument both yield clean error dicts.

2. **Strategy via callables.** Write `process_batch(items, *, transform, keep)` where `transform` and
   `keep: Callable[[Any], bool]` are passed in. Call it once with lambdas, once with
   callables built from `operator` and `partial` (for example `keep=partial(operator.lt, 0)`), and once passing a
   bound method. Confirm all three produce the same result, demonstrating that any callable fits.

3. **Closure vs callable handler.** Implement a rate limiter two ways: (a) `make_limiter(max_calls)`
   returning a closure using `nonlocal`, and (b) a `RateLimiter` dataclass with `__call__`. Pickle
   both with `pickle.dumps`; observe that the closure fails and the instance succeeds. Write one sentence
   on when you would still pick the closure (answer: trivial state that never crosses a process boundary).

---

Next: [09. Decorators in Depth](09-decorators.md)
