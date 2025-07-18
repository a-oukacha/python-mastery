# 04. Sequences

In Java you pick a collection class (`ArrayList`, `LinkedList`, `int[]`) and the type system tracks
the element type for you. In Python you pick a memory layout, and the default one, `list`, is a
growable array of pointers to boxed objects, which is the wrong choice for a million floats. Mastering
sequences is largely a matter of learning when `list` is the right answer and when it is a 10x memory
and speed cost that goes unnoticed until production runs out of memory.

## The idea

Python's sequence types split on two axes. The first is container versus flat: a container holds
references to objects of any type (`list`, `tuple`, `collections.deque`), whereas a flat sequence
holds packed machine values in one contiguous block (`str`, `bytes`, `array.array`, `numpy.ndarray`).
The second is mutable versus immutable: `list`, `bytearray`, `array`, and `deque` can change in place,
whereas `tuple`, `str`, and `bytes` cannot.

A `tuple` plays two roles that Java keeps separate. It is both a record (fixed fields where position
carries meaning, like a `record` or a row) and an immutable list (the same data, frozen). A `list` is
your `ArrayList`. When the elements are numbers, neither is right: `array.array` and NumPy give you the
`int[]` or `double[]` you actually wanted, contiguous and unboxed.

---

## From Java

| Java | Python | Note |
|---|---|---|
| `new ArrayList<>()` | `[]` / `list()` | growable array of references; same amortized O(1) append |
| `new LinkedList<>()` | `collections.deque` | Python has **no** general linked list; deque for both-ends ops |
| `int[]`, `double[]` | `array.array('q', ...)`, `array('d', ...)` | typed, contiguous, unboxed |
| `record Point(int x, int y)` | `tuple` / `NamedTuple` (ch05-adjacent) | tuple = the lightweight record |
| `List.of(1,2,3)` (immutable) | `(1, 2, 3)` | tuple = the immutable list |
| `stream().map(f).filter(p).collect(toList())` | `[f(x) for x in xs if p(x)]` | comprehension = the eager Stream |
| lazy `Stream` | generator expression `(f(x) for x in xs)` | lazy, one-pass (ch17) |
| `Arrays.sort(a, cmp)` | `list.sort(key=...)` / `sorted(it, key=...)` | **key function**, not a comparator |
| `Collections.sort` returns void | `list.sort()` returns `None`; `sorted()` returns new list | in-place vs copy |
| `arr[1..3]` (no slicing) | `a[1:3]`, `a[::-1]`, `a[::2]` | slicing is first-class, end-exclusive |
| `Comparator.comparing(...).thenComparing(...)` | `key=lambda r: (r.a, r.b)` | tuple key = multi-field sort |

**Where it breaks:**

- **`list` is not `int[]`.** A `list[float]` of a million doubles stores a million `PyObject*`
  pointers, each pointing to a separately heap-allocated boxed `float` (about 24 bytes plus the 8-byte
  pointer). That is roughly 5 to 10 times the memory of a C `double[]` and destroys cache locality.
  Java autoboxes too, but you had `double[]` as an escape hatch from day one and used it reflexively.
  In Python the default hides the cost.
- **There is no `LinkedList`.** Reaching for one is a Java reflex. In Python you use `deque` for
  queue and stack operations at both ends, and `list` for everything else.
- **Sorting takes a `key`, not a `Comparator`.** There is no two-argument compare function. You map
  each item to a sort key (often a tuple), and the comparison is then natural ordering on the keys.
  This decorate-sort approach is both faster and simpler than comparators.
- **Slicing is a copy** for `list`, `tuple`, and `str`: `a[:]` is a shallow clone, not a view. NumPy
  slices, by contrast, are views. Knowing which is which prevents both bugs and needless copies.

---

## Core mechanics

```python
# --- tuple as record: position is meaning, order matters, length is fixed ---
city, year, pop, area = ("Tokyo", 2003, 32_450, 8014)   # parallel unpacking
lax = (33.9425, -118.408056)
lat, lon = lax                                            # no index noise

# tuple as immutable list: same data, frozen + hashable + cheaper
WEEKDAYS = ("Mon", "Tue", "Wed", "Thu", "Fri")           # never mutated -> tuple
# WEEKDAYS[0] = "X"   # TypeError: 'tuple' object does not support item assignment
```

```python
# --- list comprehension = eager Stream.map/filter/collect, in one expression ---
prices = [10, -3, 22, 0, 7]
positive = [p for p in prices if p > 0]                   # filter
doubled  = [p * 2 for p in prices]                        # map
grid     = [(r, c) for r in range(2) for c in range(3)]   # cartesian / flatMap

# generator expression = LAZY Stream: same syntax, () not [], one-pass, O(1) memory
total = sum(p * p for p in prices)                        # no intermediate list (ch17)
ids   = (line.strip() for line in open("ids.txt"))        # streams a huge file
```

```python
# --- unpacking: *rest, nested, swap, function args ---
first, *middle, last = [1, 2, 3, 4, 5]    # first=1, middle=[2,3,4], last=5
a, b = b, a                               # swap, no temp
records = [("Tokyo", "JP", (35.69, 139.69)), ("Delhi", "IN", (28.61, 77.21))]
for name, country, (lat, lon) in records: # nested unpacking in the loop header
    pass
def f(a, b, c): ...
args = (1, 2, 3)
f(*args)                                  # spread, like Java varargs the other way
```

```python
# --- slicing: a[start:stop:step], stop is EXCLUSIVE ---
s = [10, 20, 30, 40, 50, 60]
s[:2]        # [10, 20]      head
s[2:]        # [30,40,50,60] tail  -> s[:k] + s[k:] == s, no overlap, no off-by-one
s[::-1]      # reversed copy
s[::2]       # every other item
# named slices read like spreadsheet ranges:
DESCRIPTION = slice(6, 40)
row = "1909 Pimoroni PiBrella                      $17.50"
row[DESCRIPTION]                          # avoids magic numbers scattered in code
```

End-exclusive indexing, combined with zero-based indexing, gives three clean properties:
`len(a[:k]) == k`; `len(a[i:j]) == j - i`; and `a[:k] + a[k:] == a` splits with no overlap and no
off-by-one error. Java's `subList(from, to)` follows the same convention.

```python
# --- + and * build new sequences; the lists-of-lists trap ---
[1, 2] + [3, 4]      # [1, 2, 3, 4]   new list
[0] * 5              # [0, 0, 0, 0, 0]

# TRAP: * copies the REFERENCE, not the object
board = [["_"] * 3] * 3        # three references to the SAME inner list
board[0][0] = "X"
# board == [["X","_","_"], ["X","_","_"], ["X","_","_"]]  <- all rows mutated!
board = [["_"] * 3 for _ in range(3)]   # FIX: comprehension builds a fresh row each time
```

```python
# --- list.sort (in place, returns None) vs sorted (new list, takes any iterable) ---
data = [("svc-b", 3), ("svc-a", 3), ("svc-c", 1)]
data.sort(key=lambda r: (r[1], r[0]))     # multi-field: by count asc, then name
ranked = sorted(data, key=lambda r: r[1], reverse=True)   # copy, descending
# data.sort() returns None -> `x = mylist.sort()` is the #1 Java-dev bug here
```

```python
# --- when a list is NOT the answer ---
from array import array
import collections

vec   = array("d", (0.0 for _ in range(1_000_000)))   # 8 bytes/item, no boxing
queue = collections.deque(maxlen=1000)                # O(1) both ends; bounded ring buffer
queue.append(1); queue.appendleft(0); queue.popleft() # cheap head ops a list can't do
```

---

## In practice: feature vectors in an ML pipeline

Suppose you are building the batching layer of an inference service. Each request carries a feature
vector; you accumulate them into a batch and hand the batch to the model. The Java instinct is to
reach for a list of features, but the layout decision here is the difference between a service that
fits in its pod and one that runs out of memory under load.

```python
import sys
from array import array
import numpy as np

DIM = 768  # embedding dimension

# ❌ Naive: a Python list of floats. Each float is a boxed PyObject.
vec_list = [0.1 * i for i in range(DIM)]
print(sys.getsizeof(vec_list))                 # ~6–7 KB JUST for the pointer array...
