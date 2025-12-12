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

```python
v = Vector([1, 2, 3]); alias = v
v += Vector([4, 5, 6])     # new object: v -> Vector([5.0, 7.0, 9.0])
print(alias)               # Vector([1.0, 2.0, 3.0])  -- original untouched
```

## In practice

Consider an ML feature service computing cosine similarity between query and document
embeddings. The operator-rich style makes the formula read like the textbook:

```python
def cosine_similarity(q: Vector, d: Vector) -> float:
    denom = abs(q) * abs(d)          # |q| * |d|  -- __abs__ then float __mul__
    return (q @ d) / denom if denom else 0.0     # dot product over norms

query = Embedding([0.12, 0.88, 0.47])
docs  = [Embedding([0.10, 0.90, 0.50]), Embedding([0.99, 0.01, 0.10])]
ranked = sorted(docs, key=lambda d: cosine_similarity(query, d), reverse=True)
```

`(q @ d) / (abs(q) * abs(d))` is cosine similarity, written exactly as the math, with no
`.dot()`, `.norm()`, or `.divide()` noise. That readability is what NumPy productized: `q @ d`
and `np.linalg.norm(q)` over n-dimensional arrays, in optimized C.

**The build-versus-buy call.** Write your own operator-rich type only for a small, fixed,
domain-meaningful value object where the operators clarify intent and the data is tiny. Once you
have real arrays, real batches, or performance pressure, use NumPy: a pure-Python `@` is O(n)
interpreted-loop slow, while `np.ndarray.__matmul__` is BLAS-backed and vectorized over millions
of elements (ch04). The lesson of this chapter is not to build your own Vector for production. It
is to understand the dunders so that NumPy's API is no longer opaque and you can debug it.

```python
import numpy as np
Q = np.array([0.12, 0.88, 0.47])
D = np.array([[0.10, 0.90, 0.50], [0.99, 0.01, 0.10]])
sims = (D @ Q) / (np.linalg.norm(D, axis=1) * np.linalg.norm(Q))  # whole batch at once
```

## Tiered notes

**Senior developer.** Always return `NotImplemented` (the singleton), never `False` and never a
raised exception, when an infix or comparison dunder does not recognize an operand type.
Returning `False` from `__eq__` is incorrect; returning `NotImplemented` lets dispatch try the
other operand and only then fall back to identity. Infix and unary operators must be pure: build
a new object and never mutate `self`.

**Operations and platform.** Operator-rich pure-Python types are a quiet performance trap in hot
paths, since each `a @ b` is an interpreted generator loop. If a profiler points at your
`Vector.__matmul__` under load, that is the signal to move the math into NumPy (vectorized, and
releasing the GIL during BLAS calls) or push it to the model server. Do not micro-optimize the
dunder; change the substrate.

**Architecture.** Overloaded operators are an API contract. `==` must stay consistent with
`__hash__` (equal objects, equal hashes, ch12) or you corrupt `set` and `dict` membership.
`@total_ordering` must rest on a total order, or `sorted()` produces nonsense. Treat the operator
set on a domain type the way you would treat `equals`/`hashCode`/`compareTo` contracts in Java,
except that here a violation fails silently (wrong deduplication, wrong ranking) rather than at
compile time.

**Applied to ML and LLM systems.** `@` (matmul) is the embedding and attention operator, so
semantic search is one matmul rather than a custom `Vector` class. Normalize the corpus matrix
`E` and query `q` once, then `E @ q` gives every cosine similarity in a single vectorized
operation, with no Python loop and no dunders of your own. This is why you rarely write your own
vector type for retrieval: NumPy's `@` is already the dot product, BLAS-backed and batched over
the whole corpus.

```python
import numpy as np

def normalize(M: np.ndarray) -> np.ndarray:        # unit vectors -> dot == cosine
    return M / np.linalg.norm(M, axis=-1, keepdims=True)

E = normalize(np.array([                            # corpus of 4 embeddings (dim 3)
    [0.10, 0.90, 0.50], [0.99, 0.01, 0.10],
    [0.12, 0.85, 0.49], [0.20, 0.20, 0.96],
]))
q = normalize(np.array([0.12, 0.88, 0.47]))         # the query embedding

scores = E @ q                                      # all 4 cosine sims, one matmul
top = np.argsort(-scores)[:2]                       # top-2 nearest, no Python loop
print(np.round(scores, 3))                          # [1.    0.175 0.999 0.648]
print(top.tolist(), np.round(scores[top], 3))       # [0, 2] [1.    0.999]
```

## Senior reflexes

- When writing `a.add(b)` on a value type, reach for `__add__` if `+` is unambiguous for the
  domain (vectors, money, intervals). If it is not, keep the named method; clarity is worth more
  than brevity.
- If a mixed-type `+` fails in one direction, where `v + [1,2]` works but `[1,2] + v` raises, you
  forgot `__radd__`. For commutative operations, `__radd__ = __add__` (or `return self + other`)
  is the fix.
- If `==` returns surprising results across types, your `__eq__` returns `False` instead of
  `NotImplemented`. Switch it, and let the identity fallback handle the rest.
- If defining `__eq__` made the type unhashable, that is expected, because `__eq__` nulls
  `__hash__`. Add `__hash__` back, over the same fields, if the object goes in a set or dict.
- If vector math is slow at scale, stop hand-rolling it; `import numpy as np` and vectorize.
- The first move for a sequence type is to implement `__len__` and `__getitem__` (with the
  `slice` branch). Iteration, `in`, and slicing largely follow from those two.

## Anti-patterns and gotchas

- **Mutating an operand in an infix dunder.** Code such as
  `def __add__(self, o): self._c += ...; return self` causes aliasing bugs and breaks `a + b`
  semantics. Infix operations return new objects. Only `__iadd__` may mutate, and only for
  genuinely mutable types.
- **Returning `False` or raising instead of `NotImplemented`.** This defeats reflected dispatch
  and the identity fallback, so `a == b` misbehaves across types. Return the sentinel, and do not
  confuse it with `NotImplementedError`, the exception for abstract stubs, which crashes the
  operation if raised.
- **Forgetting `__hash__` after `__eq__`.** Instances silently become unhashable, and
  `set(vectors)` raises `TypeError` at runtime, far from the cause (ch12).
- **Overloading for cleverness.** `pipeline | step` has a clear meaning; `user @ role` and
  `order + discount` are puzzles. If a reader cannot predict the result, use a named method.
- **Slicing that returns the wrong type.** A `__getitem__` that delegates a slice straight to the
  inner array returns an `array`, not a `Vector`, which breaks downstream `@` and `abs()`. Wrap
  it in `type(self)(...)`.
- **Writing your own type at production scale.** A pure-Python `Vector` for batched embeddings is
  correct but far too slow. That is NumPy's role; your type is a teaching and glue object.

## Practice

1. **Embedding distance metrics.** Extend `Embedding` with `__sub__` and a `distance(other)`
   helper, then implement Euclidean distance as `abs(a - b)`. Add `__rmatmul__`-backed support so
   that `weights @ embedding` works where `weights` is a plain `list`. Verify that
   `[1,2,3] @ Embedding([1,1,1]) == 6.0`.

2. **A sliceable token window.** Build a `TokenWindow(sequence)` for an NLP pipeline supporting
   `len()`, integer indexing, and slicing that returns a `TokenWindow` rather than a list. Make
   `+` concatenate two windows and `==` compare contents. Confirm that `window[2:5]` is itself a
   `TokenWindow` and that `window[1.0]` raises `TypeError` (use `operator.index`).

3. **NumPy crossover.** Reimplement `cosine_similarity` for a batch of document embeddings as a
   single NumPy expression, `(D @ q) / (norms * |q|)`. Benchmark it against a Python loop over your
   `Embedding` type for 10k documents with `timeit`, and write one sentence explaining the gap;
   that is the build-versus-buy line in numbers (ch04, ch31).

Next: [17. Iterators, Generators and Lazy Pipelines](17-iterators-generators.md)
