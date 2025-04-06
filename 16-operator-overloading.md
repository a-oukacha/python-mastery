# 16. Operator Overloading and Sequences

In Java, math on domain types is expressed as method calls: `a.add(b)`, `a.dot(b)`,
`a.equals(b)`, `a.compareTo(b)`. Python lets you bind those operations to the actual operators
`+`, `@`, `==`, `<`, `[]` through dunder methods, so a `Vector` or `Embedding` reads like the
math it models. This is why `numpy` and `pandas` feel native rather than bolted on: `a @ b` is
the dot product. The discipline is to overload only when the operator's meaning is unambiguous.

## The idea

Operator overloading lets `+`, `*`, `@`, `==`, `<`, `abs()`, `[]`, and `len()` work on your own
objects by implementing the special methods (dunders) the interpreter dispatches to. When
Python evaluates `a + b`, it does not look for an `add` method; it calls `a.__add__(b)`.
`len(x)` calls `x.__len__()`. `x[2:5]` calls `x.__getitem__(slice(2, 5, None))`. The operator
is syntax; the dunder is the behavior you provide (ch03, the data model).

Python constrains this deliberately so that it cannot be abused into illegibility:

- You cannot invent new operators (no `<=>`, no `:::`), only overload existing ones.
- You cannot change operators for built-in types (`int.__add__` is off-limits).
- A few operators cannot be overloaded at all: `is`, `and`, `or`, `not` (but bitwise `&`, `|`, `~` can).

That constraint is what allows a sliceable, addable `Embedding` type to exist and remain
readable, because the operators still mean roughly what a reader expects.

## From Java

| Concern | Java | Python |
|---|---|---|
| Add two domain objects | `a.add(b)` (no `+` overload, except `String`) | `a + b`, via `__add__` |
| Subtract / multiply | `a.subtract(b)` / `a.multiply(s)` | `a - b` / `a * s`, via `__sub__` / `__mul__` |
| Dot product / matmul | `a.dot(b)`, libraries' `Matrix.multiply` | `a @ b`, via `__matmul__` (PEP 465) |
| Value equality | `a.equals(b)` + `hashCode()` | `a == b`, via `__eq__` (+ `__hash__`, ch12) |
| Ordering | `implements Comparable<T>` + `compareTo` | `__lt__`/`__eq__` (+ `@total_ordering`) |
| Negation / magnitude | `a.negate()`, `a.norm()` | `-a` / `abs(a)`, via `__neg__` / `__abs__` |
| In-place add | `a = a.add(b)` (immutable) | `a += b`, via `__iadd__` or falling back to `__add__` |
| Indexing / slicing | `list.get(i)`, `subList(i, j)` | `x[i]`, `x[i:j]`, via `__getitem__` |
| Length | `list.size()` | `len(x)`, via `__len__` |

**Where it breaks.** Java has no operator overloading. `+` on objects is a `String`-only special
case that the language hard-codes. The reflex of a Java engineer is therefore that operators are
for primitives and objects use methods. In Python that reflex is half right: overloading exists,
but it is governed by an asymmetric dispatch mechanism with no Java analog. `a + b` tries
`a.__add__(b)`; if that returns the sentinel `NotImplemented`, Python tries the reflected
`b.__radd__(a)`. There is no `compareTo` returning -1, 0, or 1 either: ordering is built from
`__lt__` and `__eq__`, and equality falls back to identity (`is`), not a `TypeError`, when types
do not match. Misunderstanding that is the classic Java-developer bug here.

## Core mechanics

A small `Vector` (an embedding, conceptually) grounded in Fluent Python ch16. Every operator
returns a new object and never mutates an operand, which is the cardinal rule of infix and unary
operators.

```python
from __future__ import annotations
import math
from array import array
from collections import abc
from functools import total_ordering
from itertools import zip_longest

class Vector:
    __slots__ = ("_c",)                       # ch12: compact, attribute-locked

    def __init__(self, components):
        self._c = array("d", components)      # array of C doubles

    def __repr__(self):
        return f"Vector({list(self._c)!r})"
