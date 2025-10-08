# 14. Protocols, ABCs and Duck Typing

In Java an interface is a name that you must `implements`. In Python the interface is a shape: if your object has the methods, it already fits. Python gives you four ways to talk about what an object can do, ranging from trusting the runtime to enforcing a contract, and `typing.Protocol` is the one that changes how a Java engineer designs. It is an interface satisfied by structure rather than by declaration. Your `SqlRepo` and `MongoRepo` can both be a `Repository` without ever importing it.

## The idea

Python has four distinct ways to express "this object plays the role X," and they trade flexibility against enforcement:

1. **Duck typing.** No declaration and no check. You call `obj.save(x)`; if it works, it works. The interface is implicit and lives in your head and the documentation.
2. **Goose typing.** Runtime checks against an ABC (`abc.ABC`). `isinstance(obj, Repository)` is fine as long as `Repository` is an ABC. Classes either subclass it or are registered with `.register()` as virtual subclasses.
3. **Static duck typing.** `typing.Protocol` (PEP 544), an interface defined by shape, verified by the type checker (mypy or pyright), with no inheritance. This is Go-style structural subtyping.
4. **Nominal typing.** Subclassing for real (`class SqlRepo(BaseRepo)`). This is the Java default; in Python it is one option among four, and usually not the first you reach for.

The key point for a Java engineer is the third one. A `Protocol` lets you define `Repository` once and have any class with the right methods satisfy it, including third-party classes you cannot modify and test fakes you write inline. There is no `implements`. The conformance is discovered, not declared.

---

## From Java

| Java | Python | Note |
|---|---|---|
| `interface Repository { … }` | `class Repository(Protocol): …` | Java is nominal; Protocol is structural |
| `class SqlRepo implements Repository` | `class SqlRepo:` *(no base)* | conformance by shape; the type checker discovers it |
| `abstract class BaseRepo` | `class BaseRepo(abc.ABC)` | ABC is close to an abstract class (shared impl + enforced contract) |
| `abstract void save(T t);` | `@abstractmethod def save(self, t): ...` | cannot instantiate until overridden |
| `default` method on interface | concrete method on an ABC | inheritable implementation |
| `instanceof Repository` | `isinstance(obj, Repository)` *(ABC only)* | only meaningful for ABCs and `@runtime_checkable` Protocols |
| `@Override` (checked by `javac`) | nothing, or mypy if you opt in | runtime ignores declared types entirely |
| compile fails if you do not implement | runtime fails when you call the missing method | "AttributeError-driven development" |

**Where it breaks.** In Java, the question of whether `X` implements `Repository` is answered at compile time by the `implements` clause, and the JVM enforces it. In Python there is no such concept at runtime. The interpreter never checks declared types; it only does duck typing (`getattr` plus call). A `Protocol` is a static-only construct: it exists for mypy and pyright and disappears at runtime, unless you add `@runtime_checkable`, and even then `isinstance` checks only method names, not signatures. So the Java reflex of "declare the interface, the compiler guarantees conformance" splits into two separate tools: `Protocol` (static, structural, optional) and ABC (runtime, nominal or registered, enforced at instantiation). Choosing the wrong one is the classic Java-in-Python mistake.

---

## Core mechanics

### 1. Duck typing: no ceremony at all

```python
def render(component) -> str:
    return component.draw()          # works if `component` has `.draw()`. Period.

class Button:
    def draw(self) -> str: return "[ OK ]"

class Chart:
    def draw(self) -> str: return "📊"

print(render(Button()))   # [ OK ]
print(render(Chart()))    # 📊   — no shared base, no interface, no import
```

The interface is the set of methods you happen to call. It is flexible and has zero coupling, but it is invisible to tooling, and the failure is a runtime `AttributeError` deep in the call stack.

### 2. Goose typing: an ABC with an enforced contract

```python
import abc

class Tombola(abc.ABC):                     # an "abstract base class" ≈ Java abstract class
    @abc.abstractmethod
    def load(self, items): ...              # subclass MUST override

    @abc.abstractmethod
    def pick(self): ...

    def loaded(self) -> bool:               # CONCRETE method — like a Java `default` method
        return bool(self.inspect())

    def inspect(self):                       # concrete, built on the abstract ones
        items = []
        while True:
            try: items.append(self.pick())
            except LookupError: break
        self.load(items)
        return tuple(items)

class BingoCage(Tombola):                     # nominal subclassing
    def __init__(self, items): self._items = list(items)
    def load(self, items): self._items.extend(items)
    def pick(self):
        if not self._items: raise LookupError("empty")
        return self._items.pop()

cage = BingoCage([1, 2, 3])
print(cage.loaded())              # True — inherited concrete method

# Enforcement happens at INSTANTIATION, not at call:
class Broken(Tombola):
    def load(self, items): ...    # forgot pick()
# Broken()  -> TypeError: Can't instantiate abstract class Broken with abstract method pick
```

ABCs also support virtual subclasses: register an unrelated class as conforming, so `isinstance` passes without inheritance. This is the goose-typing escape hatch for code you do not own:

```python
@Tombola.register          # decorator form
class TumblingDrum:
    def load(self, items): ...
    def pick(self): ...

print(issubclass(TumblingDrum, Tombola))   # True (virtual)
print(isinstance(TumblingDrum(), Tombola)) # True
# NOTE: register() does NOT check the methods exist — it's your promise.
```

### 3. Static duck typing: `typing.Protocol`

```python
from typing import Protocol, runtime_checkable

class SupportsClose(Protocol):
    def close(self) -> None: ...          # body is `...` — it's a shape, not an impl

def shutdown(resource: SupportsClose) -> None:
    resource.close()

class DbConn:                              # NO base class. Does not import SupportsClose.
    def close(self) -> None: print("connection closed")

shutdown(DbConn())                         # mypy: ✓  runtime: ✓
```

`DbConn` satisfies `SupportsClose` purely because it has a `close()` with a matching signature. The type checker discovers this; there is no `implements`. This is structural subtyping, as in Go's interfaces and TypeScript's structural types. To allow `isinstance` at runtime, add the decorator:

```python
@runtime_checkable
class SupportsClose(Protocol):
    def close(self) -> None: ...

print(isinstance(DbConn(), SupportsClose))   # True — but ONLY checks the name `close` exists,
                                             # NOT the signature. Static checking is the real guard.
```

### 4. Nominal: subclassing (covered fully in ch15)

```python
class JsonLogger:
    def log(self, msg: str) -> None: print(f'{{"msg": "{msg}"}}')

class AuditLogger(JsonLogger):             # real inheritance: IS-A, shares impl + identity
    def log(self, msg: str) -> None:
        super().log(f"AUDIT: {msg}")       # Java's `super` — the nominal default
```

**Senior developer.** The standard library provides ready-made interfaces in `collections.abc`, including `Iterable`, `Sized`, `Container`, `Sequence`, and `Mapping`. Type a parameter as `Iterable[str]` instead of `list[str]` and you accept generators, sets, and tuples. This is the Python equivalent of typing a Java parameter as `Iterable<String>` rather than `ArrayList<String>`: the same instinct, with broader reach.

---

## In practice: a microservice with `Protocol`-based ports

Consider an order service. The application core should depend on abstractions, not on Postgres, Mongo, or a specific LLM vendor. In Java you would declare interfaces and `@Autowired` the implementations. In Python, define Protocols as your ports, and the adapters conform by shape.

```python
from typing import Protocol, runtime_checkable
from dataclasses import dataclass

@dataclass(frozen=True)
class Order:
    id: str
    customer: str
    total_cents: int

# ---- PORTS: defined by shape, no implementation, no base class to extend ----
class Repository(Protocol):
    def get(self, id: str) -> Order | None: ...
    def save(self, order: Order) -> None: ...

@runtime_checkable
class LLMClient(Protocol):
    def complete(self, prompt: str, *, max_tokens: int = 256) -> str: ...

# ---- ADAPTERS: neither imports nor subclasses Repository. They just MATCH. ----
class SqlRepo:
    def __init__(self, dsn: str) -> None: self._dsn = dsn; self._rows: dict[str, Order] = {}
    def get(self, id: str) -> Order | None: return self._rows.get(id)
    def save(self, order: Order) -> None: self._rows[order.id] = order

class MongoRepo:
    def __init__(self, uri: str) -> None: self._uri = uri; self._docs: dict[str, Order] = {}
    def get(self, id: str) -> Order | None: return self._docs.get(id)
    def save(self, order: Order) -> None: self._docs[order.id] = order

# ---- The application core depends only on the Protocols (dependency inversion) ----
class OrderService:
    def __init__(self, repo: Repository, llm: LLMClient) -> None:
        self._repo = repo                 # mypy enforces: any arg must match Repository's shape
        self._llm = llm

    def summarize(self, order_id: str) -> str:
        order = self._repo.get(order_id)
        if order is None:
            raise KeyError(order_id)
        prompt = f"Summarize order {order.id}: €{order.total_cents/100:.2f} for {order.customer}"
        return self._llm.complete(prompt, max_tokens=64)

# ---- Injection: SQL in prod, Mongo elsewhere, a FAKE in tests — all conform structurally ----
class FakeLLM:                            # a test double: zero ceremony, no base class
    def complete(self, prompt: str, *, max_tokens: int = 256) -> str:
        return "FAKE SUMMARY"

repo = SqlRepo("postgres://...")
repo.save(Order("o-1", "Ayman", 4200))
svc = OrderService(repo, FakeLLM())
print(svc.summarize("o-1"))              # FAKE SUMMARY
print(isinstance(FakeLLM(), LLMClient))  # True — @runtime_checkable smoke-test in a unit test
```

Compare the Java version: `SqlRepo`, `MongoRepo`, and your Mockito fake would each need `implements Repository`. Here, none of them know `Repository` exists. The port lives in the core, and the adapters are coupled to nothing. This is hexagonal architecture with the coupling cost removed, and it is why `Protocol` is the natural fit for dependency injection (ch25): wire concrete classes at the composition root, and the type checker proves each one fits the port.

**Operations and platform.** A `Protocol` is the cleanest seam for contract tests. Write one `pytest` suite parametrized over `[SqlRepo(), MongoRepo(), FakeRepo()]` that asserts the round-trip behavior. Every adapter, including third-party ones, runs the same contract, and CI catches the day a driver upgrade changes the behavior of `save()`. The Protocol names the contract; the shared test verifies it.

---

## Tiered notes

**Senior developer.** Default to duck typing for internal glue, and reach for `Protocol` the moment an interface crosses a module or team boundary or you want mypy to police it. Keep Protocols small, one or two methods (`SupportsClose`, `Repository`), in keeping with Go's idiom of tiny interfaces. A fat Protocol that mirrors a whole class is a smell: it couples consumers to methods they do not use, violating Interface Segregation. As a naming convention, use `Supports*` for capability Protocols and plain role nouns (`Repository`, `LLMClient`) for ports.

**Operations and platform.** Protocols are type-time only; they add no runtime cost and do not appear in stack traces or `__mro__`. That is an advantage: there is no import-time coupling between core and adapters, so your build graph stays a DAG. Run `mypy --strict` (or pyright) in CI, because it is the only thing that enforces structural conformance, since the interpreter will not. Treat a Protocol change like an API change: it can silently break every conforming adapter, and only the type checker will tell you.

**Architecture.** The decision is `Protocol` versus ABC, and it is a real trade-off:
- `Protocol` gives loose coupling and no shared implementation. It is ideal for ports and for typing code you do not own (a vendor SDK client, a stdlib object). Conformance is structural and retroactive; you can declare that an existing class fits without touching it.
- ABC is the choice when you need shared implementation (concrete "default" methods every subclass inherits) together with hard enforcement (the class cannot be instantiated until abstract methods are overridden), or when you genuinely need reliable `isinstance` for dispatch. ABCs create nominal coupling, because subclasses import the base.
- `.register()` is the bridge: keep an ABC for `isinstance` dispatch but admit unrelated classes as virtual subclasses without inheritance.

As a rule of thumb, use a Protocol for what an object can do and an ABC for what it is and shares. Most service boundaries want Protocols.

**Applied to ML and LLM systems.** Type your call sites against an `LLMClient` Protocol, never a concrete vendor SDK. The provider adapters (Anthropic, OpenAI, a local vLLM endpoint) and your deterministic `FakeLLM` all match the shape, and none of them inherit or import it, so you swap providers in production and inject a canned-response double in eval or CI without touching a single call site. Structural typing makes the seam free, and mypy proves each adapter fits.

```python
from typing import Protocol

class LLMClient(Protocol):
    def complete(self, prompt: str) -> str: ...   # the port — a shape, not a base class

class AnthropicClient:                             # real adapter; no base class, no import of LLMClient
    def __init__(self, model: str = "claude-opus-4-8") -> None:
        import anthropic                           # pip install anthropic
        self._client = anthropic.Anthropic()       # reads ANTHROPIC_API_KEY from the env
        self._model = model

    def complete(self, prompt: str) -> str:
        msg = self._client.messages.create(
            model=self._model, max_tokens=1024,
            messages=[{"role": "user", "content": prompt}],
        )
        return next(b.text for b in msg.content if b.type == "text")

class FakeLLM:                                      # eval/CI double — zero ceremony, deterministic
    def __init__(self, canned: dict[str, str]) -> None: self._canned = canned
    def complete(self, prompt: str) -> str: return self._canned.get(prompt, "FAKE: " + prompt[:20])

def summarize(llm: LLMClient, text: str) -> str:   # depends only on the Protocol
    return llm.complete(f"Summarize in one line: {text}")

fake = FakeLLM({"Summarize in one line: hello world": "a greeting"})
print(summarize(fake, "hello world"))              # a greeting — no network, fully reproducible
# In prod: summarize(AnthropicClient(), "hello world")  # same call site, real provider
```

---

## Senior reflexes

- When defining an interface for a boundary, use a small `typing.Protocol` in the core module, not an ABC or a base class.
- When typing a third-party object you cannot modify, use a `Protocol`. It conforms structurally and you never touch their code, whereas an ABC would require `.register()` or subclassing.
- When every implementation should share a method, use an ABC with a concrete method (Java's `default`). That shared code is the only reason to prefer ABC over Protocol.
- When forbidding the instantiation of an incomplete subclass, use `abc.ABC` plus `@abstractmethod`. It fails at construction rather than at call, which is the closest you get to compile-time checking in Python.
- When you need `isinstance` at runtime, use an ABC or a `@runtime_checkable` Protocol, but remember that the Protocol check verifies only method names, not signatures. For "is it iterable or hashable," prefer the duck test (`iter(obj)`, `hash(obj)`) over `isinstance`.
- A base class with no shared code and only `@abstractmethod`s is an interface wearing an ABC costume. Make it a `Protocol` and delete the inheritance from every adapter.

---

## Anti-patterns and gotchas

- **Porting Java interfaces verbatim as base classes.** Writing `class Repository(ABC)` and forcing every adapter to `class SqlRepo(Repository)` recreates Java's nominal coupling for no benefit when there is no shared implementation. Use a `Protocol`; the adapters should not import the port at all.
- **Trusting `@runtime_checkable` `isinstance` for correctness.** It checks that the method names exist, not their signatures, parameters, or return types. `isinstance(x, Repository)` passing does not mean `x.save(order)` will accept your argument. Static checking is the real guard; the runtime check is a smoke test at best.
- **`.register()` without conforming.** `Repository.register(BadClass)` makes `isinstance` lie, because `register` performs no method check. You have promised conformance, and nothing verifies it until the missing method fails at runtime.
- **Fat Protocols.** A Protocol with ten methods forces every consumer's argument to provide all ten, and every fake to stub all ten. Split by capability (ISP). Tiny Protocols compose; large ones calcify.
- **Expecting the interpreter to enforce types.** Type hints and Protocols are not enforced at runtime; Python does duck typing only. Without mypy or pyright in CI, a `Protocol` is documentation that lies the moment someone ignores it. There is no `javac` here unless you install one.
- **Reaching for `isinstance` where duck typing is cleaner.** `try: obj.read()` (EAFP) is more Pythonic and more accurate than `if isinstance(obj, Readable)`. Goose typing is for when `hasattr` would be clumsy or wrong (magic methods), not for your default control flow.

---

## Practice

1. **Ports and adapters.** Take the `OrderService` above and add a third adapter, `RedisRepo`, that conforms to `Repository` without importing it. Then write a `pytest` fixture parametrized over `[SqlRepo, MongoRepo, RedisRepo]` running one shared contract test (a save-then-get round-trip). Run `mypy --strict` and confirm it accepts all three at the `OrderService(...)` call site.

2. **Protocol versus ABC decision.** You are designing a `Notifier` abstraction with `EmailNotifier`, `SlackNotifier`, and a `RetryingNotifier` that wraps another notifier and retries on failure. The retry logic is shared. Decide whether to use a Protocol, an ABC, or both layered. Implement your choice and justify it in two sentences. The hint is that shared implementation is the tell.

3. **Runtime-checkable gotcha.** Define `@runtime_checkable class LLMClient(Protocol)` with `complete(self, prompt: str, *, max_tokens: int) -> str`. Write a `BadClient` whose `complete` takes no arguments. Show that `isinstance(BadClient(), LLMClient)` returns `True` but calling `svc.summarize(...)` raises `TypeError`. Explain in one line why the runtime check did not save you, and what would have.

---

See also: ch10 (type hints and the `Protocol` teaser), ch13 (data classes and the `Order` value object), ch15 (inheritance and MRO, the nominal path in depth), and ch25 (dependency injection, wiring these ports).

Next: [15. Inheritance, MRO and Mixins](15-inheritance-mro.md)
