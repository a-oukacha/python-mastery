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

## Tiered notes

**Senior developer.** Prefer `X | None` over `Optional[X]`, builtin `list[int]` over `typing.List[int]`, and `collections.abc` (`Callable`, `Iterable`, `Sequence`, `Mapping`) over the deprecated `typing` aliases. Use `reveal_type(x)` while developing; it is a pseudo-function mypy understands, which you delete afterward because it errors at runtime. Annotate signatures and public boundaries first; local variables are usually inferred. Use `type` aliases for readability: `type Json = dict[str, "Json"] | list["Json"] | str | int | float | bool | None`.

**Operations and platform.** mypy is the type compiler. Make it a required CI gate, or the hints rot. A minimum viable `pyproject.toml`:

```toml
[tool.mypy]
python_version = "3.12"
strict = true                    # turns on the full strict bundle
warn_unused_ignores = true
warn_redundant_casts = true
```

`strict = true` bundles `disallow_untyped_defs`, `disallow_any_generics`, `warn_return_any`, and more. Adopt it gradually on a legacy codebase with per-module overrides rather than scattering `# type: ignore`. Ship `py.typed` (an empty marker file) in your package so downstream consumers see your hints. Consider `pyright` (faster, used by VS Code and Pylance) alongside or instead of mypy.

**Architecture.** Types serve as architectural contracts without a separate IDL. A `Protocol` is a port (in hexagonal architecture or DDD) defined by capability rather than lineage. Adapters conform by shape, which removes the "implement this interface across three repositories" coupling Java imposes. Decide team-wide whether you are a typed shop. Gradual typing's flexibility is also its liability: a codebase that is 40% annotated lies about the other 60%. Put `Protocol`s next to the domain they serve, version them like API contracts, and treat a mypy error in CI as a failed build.

**Applied to ML and LLM systems.** The LLM boundary is the fuzziest seam in the system, so type it to make the fuzziness checkable. A `TypedDict` pins the shape of a chat message (mypy rejects a misspelled `role` before the API ever sees it), and a `Protocol` makes the provider swappable: Anthropic, OpenAI, a local model, or a `FakeLLM` in tests all satisfy `LLMClient` structurally, so your agent code depends on the shape rather than the SDK. No network or SDK is involved; the contract is the point.

```python
from typing import Literal, Protocol, TypedDict

Role = Literal["user", "assistant", "system"]   # closed set — "agent" won't type-check

class Message(TypedDict):                        # the wire shape of one chat turn
    role: Role
    content: str

class LLMClient(Protocol):                        # the port: any provider that fits the shape
    def complete(self, messages: list[Message]) -> str: ...

class FakeLLM:                                    # a test double — no `implements`, just the method
    def complete(self, messages: list[Message]) -> str:
        return f"(fake reply to {len(messages)} msgs, last role={messages[-1]['role']})"

def run_agent(llm: LLMClient, prompt: str) -> str:   # depends on the Protocol, swap freely
    history: list[Message] = [
        {"role": "system", "content": "You are concise."},
        {"role": "user", "content": prompt},
    ]
    return llm.complete(history)

print(run_agent(FakeLLM(), "Summarize type hints in one line."))
# Swap FakeLLM for a real `AnthropicLLM` (model="claude-opus-4-8") in prod — run_agent never changes.
# A typo like {"role": "agnet", ...} is a mypy error, not a 4am production 400.
```

## Senior reflexes

- "Does this run with the types?" is the wrong question. The runtime ignores them. The question is whether `mypy --strict` is green. If mypy is not in CI, you have docstrings, not types.
- Reach for `X | None`, not `Optional`, and handle the `None` branch. mypy narrows after an `if x is not None:` guard.
- Accept abstract, return concrete. Parameter types should be `Iterable`, `Sequence`, or `Mapping`; return types should be `list` or `dict`. Widen inputs, narrow outputs.
- Define a `Protocol` before a base class. Reach for structural typing first, and inherit only for shared implementation, not for shared type (ch14).
- Treat an `Any` in a signature as a hole. It does not mean "anything"; it means the checker is switched off. Replace it with `object` plus narrowing, a `Protocol`, or a generic `T`.
- Use `reveal_type()` to debug inference, then delete it before committing.

## Anti-patterns and gotchas

- **Believing hints are enforced.** `def f(x: int)` then `f("s")` runs fine until something uses `x` as an int. The hint is inert. The failure is that you ship "validated" code that validates nothing because mypy never ran.
- **`Any` as Java's `Object`.** `Any` silences the checker and propagates: one `Any` return type makes every caller `Any`. Use `object` for "truly any object," then narrow with `isinstance`.
- **`cast()` as a runtime cast.** `cast(User, x)` does nothing at runtime, with no check and no conversion. The failure is that mypy goes green and production throws `AttributeError` on the wrong object. Cast only when you genuinely know more than the checker.
- **Hints with no checker in CI.** Annotations that everyone trusts and nothing verifies are worse than no hints, because they mislead. Wire mypy into the pipeline.
- **Mutating a `Sequence` parameter.** `Sequence` signals read-only; if you call `.append`, you need `list` (a `MutableSequence`). Picking too narrow a parameter type also needlessly rejects valid callers, for example demanding `list` when `Iterable` would do.
- **`# type: ignore` with no code.** Blanket ignores hide real errors and never expire. Use `# type: ignore[error-code]` with `warn_unused_ignores`. And drop `typing.List`, `Dict`, and `Optional` in favor of `list`, `dict`, and `X | None`.

## Practice

1. **Make the contract real.** Take the `OrderSummaryService` above, drop it in a file, and run `mypy --strict`. Now introduce three bugs and confirm mypy catches each: (a) pass a `UserId` where an `OrderId` is expected, (b) set an `Order.status` to `"refunded"`, (c) return `result` (the `Completion`) instead of `result.text` from `summarize_user`. Then prove the runtime does not care by deleting the mypy step and running the broken code, and observe which bugs crash and which pass silently.

2. **Generic repository.** Write `class Repository[T]` with `get(self, id: str) -> T | None`, `save(self, item: T) -> None`, and `all(self) -> list[T]`, backed by an in-memory dict. Make an `OrderRepo = Repository[Order]` and a `UserRepo = Repository[User]`. Add a bounded version `def newest[T: HasCreatedAt](items: Sequence[T]) -> T` where `HasCreatedAt` is a `Protocol` with a `created_at: datetime` attribute. Verify with `reveal_type` that mypy infers the element type correctly.

3. **Type the LLM boundary.** Define a `ChatMessage` `TypedDict` (`role: Literal["system", "user", "assistant"]`, `content: str`) and an `LLMClient` `Protocol` with `chat(self, messages: Sequence[ChatMessage]) -> Completion`. Implement a `FakeLLM` and a thin `AnthropicLLM` adapter (sketch the call; do not wire real network). Confirm a `ChatMessage` with `role: "agent"` is rejected by mypy, then note in a comment where ch13 (Pydantic) would add the runtime validation this static contract cannot provide for untrusted input.

Next: [11. Patterns with First-Class Functions](11-functional-patterns.md)
