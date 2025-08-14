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

    # --- sequence protocol: len + indexing + slicing -------------------
    def __len__(self):
        return len(self._c)

    def __getitem__(self, key):
        if isinstance(key, slice):            # x[i:j] -> a *Vector*, not an array
            cls = type(self)
            return cls(self._c[key])
        index = operator_index(key)           # reject floats, accept __index__ types
        return self._c[index]

    def __iter__(self):
        return iter(self._c)

    # --- unary operators ----------------------------------------------
    def __abs__(self):                         # abs(v) == Euclidean norm (a scalar)
        return math.hypot(*self)
    def __neg__(self):
        return Vector(-x for x in self)
    def __pos__(self):
        return Vector(self)
```

Slicing is the subtle part. `x[1:4]`, `x[1:4:2]`, and `x[1, 2]` all route through `__getitem__`
with different argument types, because Python builds a `slice` object (or a tuple of them) for you:

```python
class Probe:
    def __getitem__(self, key): return key

p = Probe()
print(p[3])          # 3                         -> int index
print(p[1:4])        # slice(1, 4, None)         -> a slice object
print(p[1:8:2])      # slice(1, 8, 2)            -> start/stop/step
print(p[1, 4])       # (1, 4)                    -> a tuple (multi-dim, NumPy-style)
```

That is why the slice branch must build a new `Vector` via `type(self)(...)`: every built-in
sequence returns its own type when sliced, and a subclass-safe type should too. Use
`operator.index` (imported below as `operator_index`) so that `v[1.5]` raises a clear
`TypeError` instead of silently truncating.

```python
from operator import index as operator_index   # used above
```

**Infix arithmetic + reflected dispatch.** `__add__` consumes any iterable of numbers;
`zip_longest` pads the shorter operand with zeros (sensible for embeddings of differing dims):

```python
class Vector(Vector):  # conceptually "inside the class" — methods continued
    def __add__(self, other):
        try:
            pairs = zip_longest(self, other, fillvalue=0.0)
            return Vector(a + b for a, b in pairs)
        except TypeError:
            return NotImplemented              # let Python try other.__radd__

    def __radd__(self, other):                 # reflected: handles  [1,2,3] + v
        return self + other                    # '+' is commutative here

    def __sub__(self, other):
        try:
            pairs = zip_longest(self, other, fillvalue=0.0)
            return Vector(a - b for a, b in pairs)
        except TypeError:
            return NotImplemented

    def __mul__(self, scalar):                 # scalar multiply: v * 3
        try:
            factor = float(scalar)
        except TypeError:
            return NotImplemented
        return Vector(n * factor for n in self)
    __rmul__ = __mul__                          # 3 * v  -> same result
```

The dispatch for `a + b` proceeds in order: first `a.__add__(b)` unless it returns
`NotImplemented`; then `b.__radd__(a)` unless that returns `NotImplemented`; otherwise a
`TypeError`. Returning the `NotImplemented` sentinel (not raising `NotImplementedError`) is how
you signal that you do not handle this operand and the other side should be given a turn.

**The `@` operator: dot product (PEP 465).** Before 3.5 you wrote `numpy.dot(a, b)`; now `a @ b`
mirrors the math:

```python
class Vector(Vector):
    def __matmul__(self, other):
        if isinstance(other, abc.Sized) and isinstance(other, abc.Iterable):
            if len(self) == len(other):
                return sum(a * b for a, b in zip(self, other, strict=True))
            raise ValueError("@ requires vectors of equal length")
        return NotImplemented                  # goose typing: any Sized+Iterable works
    __rmatmul__ = __matmul__

va, vz = Vector([1, 2, 3]), Vector([5, 6, 7])
print(va @ vz)            # 38.0  == 1*5 + 2*6 + 3*7
print([10, 20, 30] @ vz)  # 380.0 via __rmatmul__ — list has no __matmul__
print(va @ 3)             # TypeError: unsupported operand type(s) for @
```

Note the goose typing: the code tests `abc.Sized` and `abc.Iterable`, not
`isinstance(other, Vector)`. Any list or array works as the right operand, and denying that
would be needlessly rigid. `zip(..., strict=True)` (3.10+) fails fast on a length mismatch,
matching Python's conventions.

**Equality and ordering.** Be conservative: equal only to another `Vector`, otherwise
`NotImplemented` so that Python falls back to identity. This is why `va == (1,2,3)` is `False`,
just as `[1,2] == (1,2)` is:

```python
@total_ordering                                 # synthesizes <=, >, >= from __lt__ + __eq__
class Embedding(Vector):
    def __eq__(self, other):
        if isinstance(other, Vector):
            return len(self) == len(other) and all(a == b for a, b in zip(self, other))
        return NotImplemented                   # NOT False — let identity fallback decide
    def __hash__(self):                          # __eq__ wipes inherited hash; restore it (ch12)
        return hash(tuple(self._c))
    def __lt__(self, other):                      # order by norm — a domain choice
        if isinstance(other, Vector):
            return abs(self) < abs(other)
        return NotImplemented

a, b = Embedding([3, 4]), Embedding([6, 8])
print(a == Embedding([3, 4]))   # True
print(a < b, a <= b, b > a)     # True True True   <- total_ordering filled these in
print(abs(a))                   # 5.0
```

`@total_ordering` is the direct counterpart to Java's `Comparable<T>`: define `__eq__` plus one
ordering method, and get the other three for free. As noted in ch12, the moment you define
`__eq__`, Python sets `__hash__ = None`, making instances unhashable, so restore it explicitly
if you need the object in a `set` or `dict`.

**In-place operations.** Do not write `__iadd__` for value types that are effectively
immutable. With only `__add__`, `+=` already works as `v = v + other`, rebinding to a new object,
which is what you want for a value:
