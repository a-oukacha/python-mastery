# 15. Inheritance, MRO and Mixins

Java provides one superclass plus any number of interfaces, and `super.foo()` resolves at
compile time to a fixed parent. Python does not maintain that split. It supports real multiple
inheritance of classes, and `super()` is dynamic: it follows a per-class linearized chain (the
MRO) rather than "the parent." Once `super()` is understood to mean "the next class in this
instance's MRO," cooperative multiple inheritance and mixins become straightforward, and the
long-standing advice to favor composition becomes easier to justify.

## The idea

Python supports multiple inheritance for classes, and resolves name conflicts with a
deterministic algorithm called C3 linearization, which produces every class's method
resolution order (`Cls.__mro__`). `super()` does not call "the parent"; it calls the next
class in the MRO of the receiver's type. That single fact explains the diamond problem,
cooperative `super()`, and why mixins (small, behavior-adding classes never instantiated
alone) are the idiomatic, and arguably the only defensible, use of multiple inheritance.

Multiple inheritance is a sharp tool that you will mostly read (Django, the standard library,
DRF) and rarely write. When it is warranted, prefer a mixin. When even that feels heavy,
prefer composition (ch. 11) or dependency injection (ch. 25). Inheritance couples;
composition delegates.

## From Java

| Java | Python | Where it breaks |
|---|---|---|
| `class C extends A` (exactly one superclass) | `class C(A, B, ...)` (any number of base classes) | MI is legal *and used*; no `interface` keyword needed |
| `implements I1, I2` for multiple types | bases can be ABCs **or** `typing.Protocol` (ch. 14) | "interface" is a role, not a language construct |
| `interface` default methods (Java 8+) reuse code | **mixin** classes carry concrete methods | mixins are pure convention; no keyword, named `...Mixin` |
| `super.foo()`: static, the declared parent | `super().foo()`: dynamic, *next in MRO* | `super()` may call a **sibling** class you never extended |
| Constructor auto-calls `super()` no-arg ctor | `__init__` does **not** auto-call `super().__init__()` | forget it and base init silently never runs |
| Diamond impossible for classes (single inh.) | diamond is routine; C3 linearizes it | the same base runs **once**, in a computed order |
| `final` class/method since forever | `@typing.final` (PEP 591), a checker-only hint | not enforced at runtime |

**Where it breaks, concretely.** A Java engineer reads `super().save()` as "call my parent's
`save`." In Python, with `class CrudService(TimestampMixin, AuditMixin, BaseService)`, that
`super()` inside `TimestampMixin.save` calls `AuditMixin.save`, a class that `TimestampMixin`
knows nothing about. The chain is decided by the concrete class's MRO, not by
`TimestampMixin`'s own bases. This is cooperative dispatch, and it is why every link in the
chain must call `super()` with a compatible signature or the chain silently breaks.

## Core mechanics

### Multiple inheritance and `__mro__`

```python
class Root:
    def ping(self): print("ping in Root")
    def pong(self): print("pong in Root")


class A(Root):
    def ping(self):
        print("ping in A"); super().ping()   # next in MRO, not necessarily Root
    def pong(self):
        print("pong in A"); super().pong()


class B(Root):
    def ping(self):
        print("ping in B"); super().ping()
    def pong(self):
        print("pong in B")                    # NOTE: no super() — drops the chain


class Leaf(A, B):
    def ping(self):
        print("ping in Leaf"); super().ping()


print([c.__name__ for c in Leaf.__mro__])
# ['Leaf', 'A', 'B', 'Root', 'object']
```

The diamond `Leaf(A, B)`, where both extend `Root`, is resolved by C3 into one flat order:
`Leaf, A, B, Root, object`. `Root` appears once, after both children.

```python
Leaf().ping()
# ping in Leaf → ping in A → ping in B → ping in Root
```

Note the result: inside `A.ping`, `super().ping()` activated `B.ping`, even though `A`
extends only `Root`. `super()` walks the MRO of the receiver (`Leaf`), not `A`'s own parents.
That is the central point.

```python
Leaf().pong()
# pong in A → pong in B   (B.pong has no super(), so Root.pong NEVER runs)
```

A non-cooperative method (one that omits `super()`) breaks the chain for every class after it
in the MRO. This is the most common cause of a base class's logic not running.

### `super()` is dynamic and depends on the final class

```python
class U:
    def ping(self):
        print("ping in U")
        super().ping()          # U alone: AttributeError — object has no ping


class LeafUA(U, A):             # U is unrelated to A/Root
    def ping(self):
        print("ping in LeafUA")
        super().ping()


print([c.__name__ for c in LeafUA.__mro__])
# ['LeafUA', 'U', 'A', 'Root', 'object']
LeafUA().ping()
# ping in LeafUA → ping in U → ping in A → ping in Root
```

`U.ping`'s `super().ping()` has no target on its own, but inside `LeafUA` it cooperatively
reaches `A.ping`. `U` is a mixin: meant to be combined, its `super()` resolves against whatever
it is mixed into. Java has no equivalent, because a default method's `super` binds statically
to its declaring interface.

### C3 fails loudly on inconsistent orderings

```python
class X: ...
class Y(X): ...
try:
    class Bad(X, Y): ...        # X before Y, but Y subclasses X — contradiction
except TypeError as e:
    print(e)  # Cannot create a consistent method resolution order (MRO) for bases X, Y
```

C3 guarantees a class precedes its parents (monotonicity) and preserves your base order where
consistent. When it cannot satisfy both, it refuses at class-creation time rather than at
runtime.

### Mixins must come first

```python
import collections

class UpperCaseMixin:
    """Case-insensitive string keys. Pure behavior, no state."""
    def __setitem__(self, key, item):
        super().__setitem__(self._fold(key), item)

    def __getitem__(self, key):
        return super().__getitem__(self._fold(key))

    @staticmethod
    def _fold(key):
        return key.upper() if isinstance(key, str) else key


class UpperDict(UpperCaseMixin, collections.UserDict):  # mixin FIRST
    pass


d = UpperDict()
d["abc"] = 1
print(d["AbC"], list(d.keys()))   # 1 ['ABC']
```

If you wrote `class UpperDict(collections.UserDict, UpperCaseMixin)`, `UserDict`'s
`__setitem__` would win in the MRO and the mixin would never fold keys. Mixins go to the left
so they sit early in the MRO and are reached first via `super()`.

### Subclassing built-ins is a trap

```python
class DoppelDict(dict):                 # subclassing the C-level builtin directly
    def __setitem__(self, key, value):
        super().__setitem__(key, [value] * 2)

dd = DoppelDict(one=1)                   # __init__ IGNORES our __setitem__
print(dd)                                # {'one': 1}      ← not duplicated!
dd["two"] = 2                            # [] operator DOES call it
print(dd)                                # {'one': 1, 'two': [2, 2]}
dd.update(three=3)                       # update() ALSO ignores it
print(dd)                                # {'three': 3, ...}  ← not duplicated!
```

Built-ins written in C do not reliably call your Python overrides. The fix is to subclass
`collections.UserDict`, `UserList`, or `UserString`; written in Python, they behave
consistently.

## In practice

**A microservice base layer.** Several CRUD microservices need shared cross-cutting behavior:
timestamps and structured logging. The Java reflex is a `BaseService` superclass plus
interfaces with default methods. The Pythonic equivalent is a thin base plus cooperative
mixins.

```python
from datetime import datetime, UTC
from typing import Any, Protocol
import logging

logger = logging.getLogger("svc")


class Repository(Protocol):              # ch. 14 — structural interface, not a base class
    def insert(self, record: dict[str, Any]) -> str: ...


class BaseService:
    """Concrete root of the cooperative chain. MUST sit last among the bases."""
    def __init__(self, repo: Repository, **kwargs: Any) -> None:
        super().__init__(**kwargs)       # absorbs leftover kwargs, ends at object()
        self.repo = repo

    def create(self, record: dict[str, Any]) -> str:
        return self.repo.insert(record)


class TimestampMixin:
    """Adds created_at. No instance state of its own."""
    def create(self, record: dict[str, Any]) -> str:
        record = {**record, "created_at": datetime.now(UTC).isoformat()}
        return super().create(record)    # next in MRO — NOT 'the parent'


class LoggingMixin:
    """Structured logging around create. Cooperative."""
    def create(self, record: dict[str, Any]) -> str:
        logger.info("create.start", extra={"keys": sorted(record)})
        rid = super().create(record)
        logger.info("create.done", extra={"id": rid})
        return rid


class OrderService(LoggingMixin, TimestampMixin, BaseService):
    """Aggregate class: combine behaviors, add nothing of its own."""


print([c.__name__ for c in OrderService.__mro__])
# ['OrderService', 'LoggingMixin', 'TimestampMixin', 'BaseService', 'object']

class InMemoryRepo:
    def insert(self, record): print("INSERT", record); return "id-1"

OrderService(repo=InMemoryRepo()).create({"item": "widget"})
# log create.start → TimestampMixin adds created_at → BaseService.insert → log create.done
```

`create` flows from `LoggingMixin` to `TimestampMixin` to `BaseService` purely because of
`OrderService.__mro__`. No mixin names another. Reorder the bases and the behavior composes
differently: flexible, but a hazard if the order is load-bearing and undocumented.

**Composition usually wins.** This works, but the same behavior is often cleaner as decorators
or injected collaborators (ch. 25, DI). Logging and timestamping are not "is-a OrderService";
they are services it uses. A composed design such as `OrderService(repo, clock, log)`
delegating to plain objects is testable without tracking the MRO, and it does not break when
someone adds a fourth mixin in the wrong position. Use mixins when a framework expects them
(Django, DRF), and prefer composition when you own the design.

## Tiered notes

**Senior developer.** Zero-argument `super()` works only inside a normal `class` body, where
the compiler injects the `__class__` cell it needs. It returns a proxy bound to the next MRO
entry after the defining class, computed against the receiver's MRO. Always call
`super().__init__(**kwargs)` and let `**kwargs` flow down so that cooperative `__init__` chains
do not fail when a link takes extra arguments. Name mixins with a `Mixin` suffix, since that is
the only signal Python gives.

**Operations and platform.** Deep MRO chains make stack traces longer and harder to triage:
one logical `create` can show six frames across mixins. Keep chains shallow.
`__init_subclass__` (ch. 23) lets a base run validation or registration at subclass-definition
time, for example auto-registering every service subclass into a plugin registry at import,
which moves failures to startup rather than the first request and gives a fleet a useful
fail-fast property.

**Architecture.** The Fluent Python rule separates the two reasons to inherit. Interface
inheritance ("is-a", subtyping) maps to ABCs or `Protocol`. Implementation inheritance (reuse)
maps to mixins, and even then composition is preferable. Tall trees mean tight coupling, where
a base change ripples into every leaf. MI of ABCs is fine, since those are interfaces; MI of
stateful concrete classes is where designs decay. If you cannot draw the MRO on a whiteboard,
your reviewer cannot either.

**Applied to ML and LLM systems.** Agent and chain frameworks tempt deep trees such as
`BaseAgent`, `ToolAgent`, `RetryingToolAgent`, `CachingRetryingToolAgent`. Each layer
hard-codes the next and the hierarchy ossifies: you cannot have retries without tools, or swap
memory per agent. Compose instead. An `Agent` holds its collaborators (an LLM client, a tool
registry, a memory) wired in at construction; behaviors become objects you mix per instance
rather than ancestors baked into a type. Reserve a mixin for the rare genuinely cross-cutting
concern.

```python
from dataclasses import dataclass, field

class LLM:                                     # stub collaborator
    def complete(self, prompt: str) -> str: return f"<reply to {prompt!r}>"

class Memory:                                  # stub collaborator
    def __init__(self): self.turns: list[str] = []
    def add(self, t: str) -> None: self.turns.append(t)

class TokenCountingMixin:                       # rare justified mixin: pure cross-cutting state
    tokens: int = 0
    def run(self, prompt: str) -> str:
        self.tokens += len(prompt.split())
        return super().run(prompt)              # cooperative — next in MRO

@dataclass
class Agent:                                     # HOLDS collaborators, doesn't inherit them
    llm: LLM
    memory: Memory
    tools: dict[str, object] = field(default_factory=dict)
    def run(self, prompt: str) -> str:
        self.memory.add(prompt)
        return self.llm.complete(prompt)

class MeteredAgent(TokenCountingMixin, Agent):  # mixin FIRST, ch.-pattern intact
    pass

a = MeteredAgent(llm=LLM(), memory=Memory())
print(a.run("summarize the diff"))              # <reply to 'summarize the diff'>
print(a.tokens, len(a.memory.turns))            # 3 1  — counted + remembered, no deep tree
```

## Senior reflexes

- When reading `super()`, do not think "parent"; think "next in `type(self).__mro__`." Print
  the MRO before reasoning about any MI hierarchy: `[c.__name__ for c in Cls.__mro__]`.
- When writing a reusable behavior class, make it a mixin: a `Mixin` suffix, no `__init__`
  state, one focused concern, and every method calls `super()`. Then ask whether composition
  would be simpler, which it usually is.
- For a cross-cutting concern such as logging, timing, or auth, the first option to consider is
  a decorator or an injected collaborator, not a mixin or a base class.
- For a `dict` or `list` with custom behavior, use `UserDict` or `UserList` rather than
  subclassing the builtin directly.
- If a `super()` chain skips a class, look for a link that forgot to call `super()`; it
  truncated the chain for everything downstream.
- For `TypeError: Cannot create a consistent MRO`, your base-class order contradicts the
  inheritance graph. Reorder bases or flatten the hierarchy.

## Anti-patterns and gotchas

- **Reading `super()` as "the parent."** It is the next MRO entry of the concrete class, often
  a sibling mixin. Java intuition fails here and produces bugs that are hard to trace.
- **Forgetting `super().__init__()`.** Python does not auto-chain constructors. Base init
  silently never runs and attributes go missing far from the cause.
- **A mixin that omits `super()` in an overridden method.** It silently severs the cooperative
  chain, so every class after it in the MRO is skipped.
- **Mixins listed last, or stateful.** Listed last, they land late in the MRO and get
  overridden, so the mixin appears to do nothing; mixins go first. With `__init__` or
  attributes they fight the constructor chain, so keep mixins stateless and push state into the
  concrete class.
- **Subclassing `dict`, `list`, or `str` directly.** Built-in C methods ignore your overrides.
  Use `collections.User*`.
- **Inheriting for reuse when the relationship is "uses-a".** If it is not genuinely "is-a",
  that is composition (ch. 11) or DI (ch. 25) in the guise of inheritance, and it will couple
  you.
- **Deep MI trees you wrote yourself.** Reading framework MI is fine; authoring four-level
  diamond hierarchies is a maintenance liability that nobody can reason about.

## Practice

1. **MRO forensics.** Define `Service(LoggingMixin, TimestampMixin, BaseService)` and
   `Service2(TimestampMixin, LoggingMixin, BaseService)`. Print both `__mro__` values, call
   `create` on each, and explain, in terms of the MRO, why the log line and `created_at` appear
   in different orders. Then remove `super().create()` from `TimestampMixin` and observe exactly
   which classes stop running.

2. **Builtin versus UserDict.** Implement `CaseInsensitiveHeaders` for an HTTP service, once
   subclassing `dict` and once `collections.UserDict`, with a test that does `update()` and
   `__init__` with mixed-case keys. Show that the `dict` version fails to fold keys on `update`
   and init, that the `UserDict` version works, and explain why.

3. **Mixin to composition refactor.** Reimplement `OrderService`'s timestamping and logging as
   injected collaborators (a `Clock` protocol and a `Logger`) passed into the constructor
   instead of mixins (ch. 25). Compare lines of code, ease of unit-testing the timestamp logic
   in isolation, and what happens when a teammate adds a third concern. Argue which you would
   ship.

Next: [16. Operator Overloading and Sequences](16-operator-overloading.md)
