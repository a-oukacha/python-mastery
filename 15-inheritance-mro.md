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
