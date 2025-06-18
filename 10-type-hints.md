# 10. Type Hints and Static Typing

In Java the type system is the compiler. `javac` will not produce a `.class` file if the types do not check. In Python, type hints are annotations that the runtime ignores. They enforce nothing at runtime. A separate tool, mypy, reads them and acts as a compiler, but only if you run it. Typing in Python is gradual (annotate what you want), optional (the program runs un-annotated), and erased in the same way Java generics are erased, gone at runtime. The contract is real; it is checked at CI time rather than at load time.

## The idea

Python is dynamically typed: objects have types, names do not. Type hints (PEP 484, 2014) layer an optional, static type system on top. They are a notation in the source that a checker can verify and a human can read, but the interpreter discards them. This is gradual typing: you can annotate a function here, leave one un-annotated there, and mix the two freely. An un-annotated function is implicitly typed `Any`, the escape hatch that makes any value valid.

The most important point for a Java engineer is that type hints have no effect on the runtime behavior of a Python program. They are not enforced. `def f(x: int)` will accept `f("hello")` and run.

The value is entirely out of band. A checker (mypy, pyright, or the one your IDE runs) reads the hints and flags mismatches, and you wire that checker into CI as a quality gate. Types become an executable contract for the service layer, the repository interface, and the LLM client. This is the same role interfaces play in Java, but bolted on rather than baked in.

## From Java

| Java | Python | Note |
|---|---|---|
| `javac` enforces types, will not compile otherwise | `python` ignores hints entirely | enforcement is opt-in, via mypy |
| Types checked at compile time, always | Types checked at CI time, if you run mypy | no checker means no checking |
| `String name` | `name: str` | annotation, not a declaration the runtime honors |
| `List<Integer>` | `list[int]` | builtin generics (3.9+), no `typing.List` needed |
| `Optional<User>` / `@Nullable` | `User \| None` | union with `None`; old form `Optional[User]` |
| `<T>`, `<T extends Number>` | `[T]`, `[T: Number]` (3.12) | generics; bound via `:` |
| Generics erased at runtime | hints erased at runtime | same erasure, but Python erases all hints |
| `interface Repo` (nominal, `implements`) | `Protocol` (structural, duck-typed) | no `implements` needed (ch14) |
| `Object` | `object` | top type for the checker |
| `Object` as "anything goes" cast soup | `Any` | `Any` disables checking; `object` does not |
| `(Foo) bar` cast, runtime-checked | `cast(Foo, bar)`, checker-only, no runtime check | a `cast` lie passes silently |

**Where it breaks.** The Java reflex is that the types protect you. In Python they protect you only if mypy runs and is green. A merged PR with hints but no mypy in CI gives you the documentation of a type system with none of the guarantees, which is the worst of both worlds, because readers now trust hints that nothing verified. The second trap is `cast()`. It looks like a Java cast but performs no runtime check (the object is not touched); it is a checker-only assertion that you had better be right about. The third trap is that `Any` is not Java's `Object`. `Object` makes the checker demand a cast before you call anything; `Any` makes the checker stop checking entirely. One `Any` leaking through a signature silently poisons everything downstream.

## Core mechanics

```python
# --- 1. Hints are erased & unenforced. This is the whole mental shift. ---
def greet(name: str) -> str:
    return "Hi " + name

print(greet(42))        # TypeError at RUNTIME — but from `+`, not from the hint!
# The hint `name: str` did NOTHING. The crash came from str + int.
# mypy, statically, would have flagged greet(42) before you ever ran it.
```

```python
# --- 2. Builtin generics (3.9+) + X | None (3.10+). Forget typing.List/Optional. ---
def total(prices: list[float]) -> float:
    return sum(prices)

def find_user(uid: str) -> "User | None":     # union with None == "nullable"
    ...
# `User | None` is the idiom. `Optional[User]` means the EXACT same thing,
# but reads as "optional, defaults provided" to a Java dev — it does not.
# Optional[X] === X | None. Nothing more.
```

```python
# --- 3. Program to abstract types: Callable, Iterable, Sequence ---
from collections.abc import Callable, Iterable, Sequence

def apply(fn: Callable[[int, int], int], a: int, b: int) -> int:
    return fn(a, b)                          # Callable[[ArgTypes], ReturnType]

def normalize(xs: Iterable[str]) -> list[str]:
    return [x.strip().lower() for x in xs]   # accept ANY iterable: list, gen, set...

def first(xs: Sequence[str]) -> str:         # Sequence: indexable + len, read-only intent
    return xs[0]
# Reflex (postel's law for types): accept the widest abstract type you can use
# (Iterable, Sequence, Mapping), RETURN the most concrete (list, dict). Just like
# accepting Collection<T> but returning ArrayList<T> in good Java.
```

```python
# --- 4. Generics — PEP 695 syntax (3.12). No TypeVar import needed. ---
def first_of[T](xs: list[T]) -> T:           # like Java <T> T first(List<T>)
    return xs[0]
