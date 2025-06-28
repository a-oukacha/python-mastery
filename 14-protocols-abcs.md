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
