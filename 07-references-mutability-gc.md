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

A tuple freezes the references it holds, not the objects they point to:

```python
t1 = (1, 2, [30, 40])
t2 = (1, 2, [30, 40])
print(t1 == t2)        # True
t1[-1].append(99)      # mutate the list INSIDE the "immutable" tuple — legal
print(t1)              # (1, 2, [30, 40, 99])
print(t1 == t2)        # False — value changed; identity of t1[-1] never did
```

This is why a tuple containing a list is unhashable: its hash would change. `final` in Java
freezes the variable binding; a Python tuple freezes the slots. Neither freezes what lies behind the
reference.

### Copies are shallow by default

```python
import copy

original = [1, [10, 20], (30, 40)]
shallow  = list(original)        # or original[:] or copy.copy(original)
deep     = copy.deepcopy(original)

original[1].append(99)           # mutate the shared inner list
print(shallow[1])   # [10, 20, 99]  — shallow copy SHARES the inner list
print(deep[1])      # [10, 20]      — deep copy duplicated it
```

`list(x)`, `x[:]`, and `copy.copy(x)` duplicate only the outer container; inner mutable objects stay
shared. `copy.deepcopy(x)` recursively duplicates everything (and handles reference cycles without
looping forever). Deep copy is correct but expensive, so use it deliberately.

### Call by sharing: arguments are object-references

```python
def f(a, b):
    a += b           # for a list, += is in-place (mutates); for an int/tuple, += rebinds locally
    return a

nums = [1, 2]
f(nums, [3, 4])
print(nums)          # [1, 2, 3, 4]  — caller's list was MUTATED

x = 1
f(x, 2)
print(x)             # 1  — int is immutable; the local `a` was rebound, caller untouched
```

A function can mutate any mutable object you hand it, but it cannot rebind your variable to a
different object. This is the same as Java reference types, except that in Python it is the only mode.

### The mutable default argument trap (the most common Java-developer gotcha)

Default values are evaluated once, when the `def` runs (at module import), not on each call. A
mutable default becomes a single shared object that survives across every call:

```python
def add_item(item, bucket=[]):       # 🚩 ONE list, created at def-time, shared forever
    bucket.append(item)
    return bucket

print(add_item("a"))   # ['a']
print(add_item("b"))   # ['a', 'b']   ← surprise: last call's data is still here
print(add_item.__defaults__)          # (['a', 'b'],) — the ghost lives on the function object
```

The `=None` sentinel fix (idiomatic, mandatory):

```python
def add_item(item, bucket=None):
    if bucket is None:               # is None, not == None
        bucket = []                  # fresh list per call
    bucket.append(item)
    return bucket
```

The same applies to `{}`, `set()`, `dict()`, dataclass instances, and Pydantic models, in short to
anything mutable. For dataclasses the fix has a name: `field(default_factory=list)` (ch13).

### `del`, reference counting, and the cyclic GC

```python
import weakref

a = [1, 2]
b = a
del a            # del removes the LABEL a, not the object — b still holds it
print(b)         # [1, 2]

s = {1, 2, 3}
ender = weakref.finalize(s, lambda: print("...gone"))  # weakref doesn't keep s alive
del s            # last strong reference dropped → refcount hits 0 → object freed NOW → prints "...gone"
```

CPython's primary GC is reference counting: every object tracks how many references point at it,
and the instant that count reaches zero the object is destroyed immediately and deterministically. A
secondary generational cyclic collector runs periodically to catch reference cycles
(`a` points to `b`, which points back to `a`) that refcounting alone can never reclaim. `__del__` is a finalizer
hook, not a destructor you call, and it fires at an unpredictable time (or not at all on
interpreter exit), so never rely on it for resource release; use `with` and context managers (ch10).

### Small-int and string interning surprises

```python
a = 256; b = 256
print(a is b)        # True  — CPython pre-caches ints in [-5, 256]
a = 257; b = 257
print(a is b)        # False — outside the cache, distinct objects (REPL; may differ in a script)
x = "hello"; y = "hello"
print(x is y)        # True  — identifier-like literals are interned
print("a"*20 is "a"*20)  # False — runtime-built strings usually aren't
```

This is why `is` for value comparison is dangerous: `if count is 256` happens to work, while
`if count is 257` silently does not. Never depend on interning. Always use `==` for values.

---

## In practice: an ML feature-accumulator that corrupts batches

A feature-engineering stage in an ML pipeline accumulates extracted features per batch. A Java developer
writes the convenient default and ships it:

```python
# 🚩 BROKEN — the default list is shared across EVERY call
def build_features(row: dict, acc: list[float] = []) -> list[float]:
    acc.append(row["price"])
    acc.append(row["qty"] * row["price"])
    return acc

batch_1 = [{"price": 10.0, "qty": 2}, {"price": 5.0, "qty": 1}]
batch_2 = [{"price": 99.0, "qty": 3}]

feats_1 = [build_features(r) for r in batch_1]   # each call appends to the SAME acc
feats_2 = [build_features(r) for r in batch_2]
print(feats_1[-1])   # [10.0, 20.0, 5.0, 5.0]      ← batch 1 already contaminated
print(feats_2[-1])   # [10.0, 20.0, 5.0, 5.0, 99.0, 297.0]  ← batch 2 inherits batch 1's features!
```

Every row's features leak into the next, and `feats_2` contains `feats_1`'s data. Locally, with one
warm-up call, it appears fine; the corruption only shows under load when batches interleave. This is
the "works on my machine" memory bug in its natural habitat.

The fix is the `None` sentinel, giving a fresh accumulator per call and no shared state:

```python
def build_features(row: dict, acc: list[float] | None = None) -> list[float]:
    if acc is None:
        acc = []                       # a new list every invocation
    acc.append(row["price"])
    acc.append(row["qty"] * row["price"])
    return acc
```

The same lesson applies to defensive copying of a config object handed around the pipeline. A stage that
stores a caller's mutable list aliases it, so later mutations bleed back into the caller:

```python
class FeatureStage:
    def __init__(self, columns: list[str] | None = None) -> None:
        # copy the incoming list so our internal handling can't mutate the caller's config
        self.columns = list(columns) if columns is not None else []

shared_cfg = ["price", "qty"]
stage = FeatureStage(shared_cfg)
stage.columns.append("discount")   # without the copy, this would also mutate shared_cfg
print(shared_cfg)                  # ['price', 'qty'] — caller's config intact
```

If a stage publishes a config dict consumed by multiple downstream stages and one of them mutates it, all
of them see the change: a distributed-state bug dressed up as a single process.

---

## Tiered notes

**Senior developer.** Internalize that names are labels and objects own the value. When two variables seem
to share changes, your first move is `print(a is b)` and `id(a), id(b)` to confirm aliasing rather than something stranger.
Treat `is` as reserved for `None` and sentinels; if you ever write `is` against an `int` or `str`,
that is a bug even if it passes today. Use `copy.deepcopy` only when you genuinely need independent
nested state. Most of the time a shallow copy at the boundary plus immutability inside is cheaper
and clearer.

**Operations and platform.** Memory in a long-lived Python service is dominated by refcounting,
which is deterministic: objects die the moment their last reference drops, so memory profiles are
more predictable than the JVM's. The exception is reference cycles, which are reclaimed only by the cyclic
collector; under tight latency budgets you can tune or pause it with the `gc` module
(`gc.disable()` and `gc.collect()` around hot paths). The mutable-default bug is a slow memory leak in
disguise: a module-level shared list that grows every request until the process runs out of memory. Watch RSS over uptime, not
just per request.

**Architecture.** Call by sharing plus shared mutable defaults means a function's state can
silently outlive a single call, which is the opposite of the stateless-service model you bring from Spring.
Prefer immutability at boundaries (frozen dataclasses, tuples, `default_factory`) so that shared state
is impossible by construction rather than by discipline. The aliasing-versus-copy decision is an
anti-corruption-layer decision: when you accept a mutable collection across a module or service
boundary, copy it on the way in to own your state, or document clearly that you mutate it.

**Applied to ML and LLM systems.** A large tensor, KV-cache, or embedding matrix lives exactly as long as any
reference does, and one stray reference in a list, dict, or closure pins gigabytes of CPU or GPU RAM.
This is the "trains locally, runs out of memory in production" bug: the per-batch array never dies because something still
points at it. Scope large arrays as tightly as possible, then use `del` and `gc.collect()` after each batch
to force the refcount to zero immediately rather than at some indeterminate later moment.

```python
import gc
import numpy as np

def run_batch(n: int) -> float:
    big = np.empty((n, 4096), dtype=np.float32)   # ~1.5 GB at n=100_000 — a stray ref pins all of it
    result = float(big.mean())
    del big                                       # drop the only reference → refcount 0 → freed
    gc.collect()                                  # reclaim any cycle holding it too
    # torch.cuda.empty_cache()                    # GPU: return freed blocks to the driver, not just torch
    return result

print(run_batch(100_000))   # array is gone before the next batch allocates — flat memory profile
```

Watch for the closure or list trap: `callbacks.append(lambda: big.sum())` or `cache[key] = big` keeps
`big` alive past the `del`. If it must persist, store the result, not the tensor.

---

## Senior reflexes

- If a default value is `[]`, `{}`, `set()`, or any object, change it to `=None` plus an
  in-body `if x is None: x = ...`. This is a reflex, not a judgment call.
- When two variables change together unexpectedly, suspect aliasing first. Use `a is b` or `id()` to
  confirm, then copy at the right layer.
- When storing a caller's list or dict on `self`, use `list(x)` or `dict(x)` unless you intend to mutate
  theirs. When in doubt, copy.
- When comparing to a value, use `==`. When comparing to `None` or a sentinel, use `is`. Never use `is` on an int or str.
- For nested mutable state you need to fork independently, use `copy.deepcopy`, and remember it is not
  free.
- For resource cleanup (files, sockets, sessions), use `with` or a context manager, never `__del__`.

---

## Anti-patterns and gotchas

- Mutable default argument (`def f(x, items=[])`). The default is evaluated once at `def` time and
  shared across calls, so state bleeds and leaks. The fix is the `=None` sentinel. This is the most common
  Java-developer Python bug.
- `is` for value comparison (`if x is 256`, `if name is "admin"`). This works by accident via
  interning and fails silently outside the cached range. The fix is `==`.
- Assuming `tuple` or `final` means deeply immutable. A tuple or frozen container with a mutable member
  still mutates through that member (and becomes unhashable). The fix is to make the contents immutable too.
- Aliasing a caller's collection onto `self` and then mutating it. This violates the principle of least
  astonishment, because the caller's data changes or disappears. The fix is to copy on ingest.
- Shallow-copying when you needed a deep copy. `list(x)` looks like isolation but shares inner mutable
  objects. The fix is `copy.deepcopy` for nested state.
- Relying on `__del__` for cleanup. It fires at unpredictable times, may not run at all, and breaks
  on reference cycles. The fix is context managers.
- Returning the same shared object from repeated calls (the accumulator bug). The corruption
  is invisible locally and only surfaces under concurrent or interleaved load, the textbook "works on
  my machine" case.

---

## Practice

1. **Reproduce and fix the accumulator.** Write `build_features(row, acc=[])` exactly as in the
   broken example, run it across two batches, and show the cross-batch contamination in the output.
   Then fix it with the `=None` sentinel and prove isolation. Inspect `build_features.__defaults__`
   before and after the broken version to see the residual state on the function object.

2. **Alias vs copy in a pipeline config.** Build a `FeatureStage` that stores a `columns: list[str]`
   passed by a caller. Demonstrate (a) the bug when you store the list directly and then `.append`
   to `self.columns`, and (b) the fix with `list(columns)`. Then make `columns` a default parameter and
   apply the mutable-default fix too. As a further step, switch `FeatureStage` to a frozen dataclass with
   `field(default_factory=list)` (ch13) and explain why that makes both bugs impossible.

3. **Identity, interning, and copy depth.** Without running it, predict each result, then verify:
   `256 is 256`, `257 is 257`, `"py" is "py"`, `("a"*5) is ("a"*5)`, and for
   `cfg = {"a": [1, 2]}`, whether `copy.copy(cfg)["a"] is cfg["a"]` against
   `copy.deepcopy(cfg)["a"] is cfg["a"]`. Explain each in terms of identity, interning, and shallow
   versus deep copy.

Next: [08. Functions as First-Class Objects](08-first-class-functions.md)
