# 07. References, Mutability, Copies and GC

In Java you already carry a half-correct version of this model: references point at
objects, and primitives are values. Python keeps the references half and discards the rest.
There are no primitives, every name is a label, and the most damaging beginner trap in
the language, the mutable default argument, follows directly from how Python evaluates `def`. Get
this chapter wrong and you ship a service that works locally and silently corrupts state in production.

## The idea

A Python variable is not a box that holds a value. It is a label bound to an
object that lives somewhere on the heap. Assignment never copies a value into a variable; it
re-points a label. Two labels can sit on the same object (aliasing), and if that object is
mutable, a change through one label is visible through the other. Every distinction in this chapter,
identity versus equality, shallow versus deep copy, how arguments are passed, and when the GC reclaims memory,
is a consequence of that one fact.

```
   a = [1, 2, 3]          b = a                  a.append(4)
   ┌───┐                  ┌───┐  ┌───┐           ┌───┐  ┌───┐
   │ a │──▶ [1,2,3]       │ a │  │ b │           │ a │  │ b │
   └───┘                  └─┬─┘  └─┬─┘            └─┬─┘  └─┬─┘
                            └──▶ [1,2,3] ◀──┘       └─▶ [1,2,3,4] ◀─┘   ← one object, two labels
```

---

## From Java

| Java mental model | Python reality | Where it bites |
|---|---|---|
| `int x = 1;` stores the value in `x` | `x = 1` binds label `x` to an `int` object | there are no primitives; `1` is a heap object too |
| `Foo a = new Foo(); Foo b = a;` gives two refs, one object | `a = Foo(); b = a` is identical: two labels, one object | the only part of your intuition that transfers cleanly |
| `==` compares refs, `.equals()` compares value | `is` compares identity, `==` compares value (calls `__eq__`) | `==`/`is` are swapped relative to Java's `==`/`.equals()` |
| `final` makes the reference unreassignable | tuples make the container unreassignable, not its contents | a `tuple` holding a `list` still mutates |
| primitives passed by value; objects by reference-value | everything by "call by sharing" (object-reference) | mutating a passed `list` mutates the caller's |
| default param values don't exist (overloading instead) | default values evaluated once at `def` time | the mutable-default trap, with no Java equivalent to warn you |
| `System.gc()` hint plus generational GC | refcounting (immediate) plus cyclic GC (cycles only) | objects often die deterministically, unlike on the JVM |

**Where it breaks:** the Java statement "objects are passed by reference" leads you to expect that
reassigning a parameter inside a method rebinds the caller's variable. It does not, in Java or
Python. Java developers then over-correct and assume Python copies arguments defensively. It does
not. Python does exactly what Java does for reference types, and since Python has no primitives,
that reference-type behavior is now universal. The trap is that `int`, `str`, and `tuple` feel like
primitives because they are immutable, so you never notice, until you pass a `list` and your caller's
data mutates underneath them.

---

## Core mechanics

### Identity vs equality (`is`, `==`, `id()`), see ch02

```python
charles = {"name": "Charles L. Dodgson", "born": 1832}
lewis = charles                 # alias: a second label on the SAME object
alex  = {"name": "Charles L. Dodgson", "born": 1832}  # a separate, equal object

print(lewis is charles)   # True  — same identity (same id())
print(alex == charles)    # True  — equal value (dict.__eq__)
print(alex is charles)    # False — different objects
print(id(charles) == id(lewis))  # True  — id() is the object's identity (its address in CPython)
```

As a rule of thumb, use `==` for value and `is` only for singletons. In practice that means `is None` and
`is not None`, plus sentinels (`SENTINEL = object()`). `is` is faster (a raw pointer compare that cannot
be overloaded), but using it for value equality is a bug waiting on the interner, described below.

### The relative immutability of tuples

