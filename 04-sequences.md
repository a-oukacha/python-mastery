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
