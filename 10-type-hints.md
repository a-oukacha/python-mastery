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

reveal_type(first_of([1, 2, 3]))             # mypy: Revealed type is "builtins.int"

class Box[T]:                                 # like class Box<T>
    def __init__(self, content: T) -> None:
        self.content = content

Box(1)            # inferred Box[int]
Box[str]("hi")    # explicit
# Box[int]("oops")  # mypy error: incompatible type "str"; expected "int"

def clamp[T: float](x: T, lo: T, hi: T) -> T:    # BOUNDED: T must be a subtype of float
    return min(max(x, lo), hi)                   # like <T extends Number> in Java

def max_of[T: (int, str)](xs: list[T]) -> T:     # CONSTRAINED: T is int OR str, nothing else
    return max(xs)
```

```python
# --- 5. Protocol — structural typing (full story in ch14). Duck typing, statically. ---
from typing import Protocol

class SupportsClose(Protocol):
    def close(self) -> None: ...

def shutdown(resource: SupportsClose) -> None:
    resource.close()

class DbConn:                                 # NOTE: does not `implements` anything
    def close(self) -> None: print("closed")

shutdown(DbConn())   # OK — it has close(), so it structurally IS a SupportsClose.
# This is the Go-interface / duck-typing model: fit the shape, no declaration needed.
```

```python
# --- 6. The precision tools: Literal, Final, Annotated, TypedDict, NewType ---
from typing import Literal, Final, Annotated, TypedDict, NewType

Mode = Literal["sync", "async"]              # only these exact values type-check
def run(mode: Mode) -> None: ...
# run("turbo")  # mypy error: not a valid Mode

MAX_RETRIES: Final = 3                        # reassigning later = mypy error (≈ Java final)

UserId = NewType("UserId", str)              # a distinct type that IS a str at runtime
def load(uid: UserId) -> None: ...
# load("raw")           # mypy error: str is not UserId — stops mixing up id strings
load(UserId("u_42"))    # OK

class TokenUsage(TypedDict):                  # a dict with a typed, fixed shape
    prompt_tokens: int
    completion_tokens: int
u: TokenUsage = {"prompt_tokens": 12, "completion_tokens": 8}  # checked keys/types

PositiveInt = Annotated[int, "must be > 0"]  # int + metadata; tools (Pydantic, ch13) read it
```

```python
# --- 7. Any vs object, and cast() — the two ways to talk to the checker ---
from typing import Any, cast

def loose(x: Any) -> None:
    x.anything().you.want()      # mypy: silent. Any DISABLES checking.

def strict(x: object) -> None:
    # x.upper()                  # mypy ERROR: object has no attribute upper
    if isinstance(x, str):       # narrow it first
        x.upper()                # OK here

raw: object = ["a", "b"]
names = cast(list[str], raw)     # checker now believes list[str]. NO runtime check.
# cast is a promise to mypy, not a conversion. Lie and it'll bite you at runtime.
```

## In practice

This example types a microservice's service layer, its repository interface, and an LLM client wrapper. Here the hints are the contract that lets the layers be swapped and tested.

```python
from collections.abc import Sequence
from dataclasses import dataclass
from typing import Protocol, Literal, Final, NewType

# Domain ids as distinct types — can't pass an OrderId where a UserId is wanted.
UserId = NewType("UserId", str)
OrderId = NewType("OrderId", str)

@dataclass(frozen=True)
class Order:
    id: OrderId
    user_id: UserId
    total: float
    status: Literal["pending", "paid", "shipped"]   # closed set, enforced by mypy

# --- Repository interface: a Protocol == a Spring-Data-style port, no `implements`. ---
class OrderRepository(Protocol):
    def get(self, oid: OrderId) -> Order | None: ...          # nullable read
    def list_for_user(self, uid: UserId) -> Sequence[Order]: ...
    def save(self, order: Order) -> None: ...

# A concrete adapter satisfies the port STRUCTURALLY — having the methods is enough.
class InMemoryOrders:
    def __init__(self) -> None:
        self._db: dict[OrderId, Order] = {}
    def get(self, oid: OrderId) -> Order | None:
        return self._db.get(oid)
    def list_for_user(self, uid: UserId) -> list[Order]:      # list <: Sequence ✓
        return [o for o in self._db.values() if o.user_id == uid]
    def save(self, order: Order) -> None:
        self._db[order.id] = order

# --- LLM client wrapper: a typed boundary around a non-deterministic dependency. ---
class TokenUsage(TypedDict):
    prompt_tokens: int
    completion_tokens: int

@dataclass(frozen=True)
class Completion:
    text: str
    usage: TokenUsage

class LLMClient(Protocol):                                    # the port we depend on
    def complete(self, prompt: str, *, max_tokens: int = 512) -> Completion: ...

class OrderSummaryService:
    """Depends on ABSTRACTIONS (Protocols), exactly like constructor injection in Spring."""
    def __init__(self, repo: OrderRepository, llm: LLMClient) -> None:
        self._repo: Final = repo
        self._llm: Final = llm

    def summarize_user(self, uid: UserId) -> str:
        orders = self._repo.list_for_user(uid)               # typed -> autocomplete + checks
        if not orders:
            return "No orders."
        lines = "\n".join(f"{o.id}: {o.total:.2f} ({o.status})" for o in orders)
        result = self._llm.complete(f"Summarize these orders:\n{lines}")
        return result.text

# Wiring: any object with the right shape works. A fake LLM for tests is just a class.
class FakeLLM:
    def complete(self, prompt: str, *, max_tokens: int = 512) -> Completion:
        return Completion(text="2 orders, all paid.",
                          usage={"prompt_tokens": 20, "completion_tokens": 6})

service = OrderSummaryService(repo=InMemoryOrders(), llm=FakeLLM())
print(service.summarize_user(UserId("u_1")))
```

The payoff is the same as in Java: the service depends on the `OrderRepository` and `LLMClient` interfaces, so you inject a real adapter in production and a fake in tests. The difference is that nobody writes `implements`, and the guarantee holds only when `mypy --strict` is green in CI. Chapter 13 previews Pydantic, which turns these same hints into runtime-validated models, closing the gradual-typing gap exactly where untrusted data (HTTP bodies, LLM JSON) enters. Chapter 24 covers FastAPI, which reads the same hints at runtime to build request validation and OpenAPI. That is a rare case where Python hints do have a runtime effect, because a framework chose to read them.

