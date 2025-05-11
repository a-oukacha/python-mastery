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
