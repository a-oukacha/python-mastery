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

