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
print(sys.getsizeof(vec_list) + sum(sys.getsizeof(x) for x in vec_list))  # +24 B/float boxed

# ✅ array.array: contiguous packed doubles, like a C double[]. ~8 bytes/element, zero boxing.
vec_arr = array("f", (0.1 * i for i in range(DIM)))   # 'f' = 4-byte float32 (model dtype)
print(vec_arr.itemsize, len(vec_arr))                 # 4 768

# ✅ NumPy: the real answer. Typed, contiguous, and VECTORIZED.
batch = np.zeros((32, DIM), dtype=np.float32)         # 32 vectors, one block of memory
batch[0] = np.frombuffer(vec_arr, dtype=np.float32)   # zero-copy load from the array
normed = batch / np.linalg.norm(batch, axis=1, keepdims=True)  # whole batch, in C, no Python loop
```

The list is wrong and the array or NumPy is right for the following reasons:

| | `list[float]` | `array('f')` | `np.ndarray(float32)` |
|---|---|---|---|
| Layout | pointers to boxed floats | packed bytes | packed bytes, n-D |
| Bytes / 768-vec (f32) | ~25–30 KB | ~3 KB | ~3 KB |
| Element-wise math | Python loop | Python loop | vectorized in C, releases GIL |
| Slicing | copy | copy | view (zero-copy) |
| Fits the model API | no (must convert) | almost | yes (tensors expect this) |

```python
# token-id batches: ids are ints, batches are ragged -> deque to stream + pad, array per row
import collections
window = collections.deque(maxlen=4096)        # rolling context window, O(1) eviction
for tok in token_stream:
    window.append(tok)                          # drops oldest automatically when full
ids = array("q", window)                        # 8-byte ints, ready to hand off / memmap
```

```python
# memoryview: reinterpret the SAME bytes without copying — reshape a flat buffer to a matrix
buf = array("f", range(6))
mv  = memoryview(buf).cast("f", [2, 3])         # view as 2x3, shares memory with buf
mv[0, 0] = 99.0                                 # writes straight through to buf
```

The general rule is that a Python `list` is for heterogeneous, reference-oriented data (records,
objects, mixed types). The moment your sequence becomes "N numbers of the same type that I will do
math on," you have left `list` territory: use `array.array` for storage and I/O, and NumPy for
computation. NumPy is the gateway, because every ML and tensor library (PyTorch, JAX, scikit-learn)
speaks ndarray (ch16, ch31).

---

## Tiered notes

**Senior developer.** Prefer a comprehension when you are building a list, and prefer a generator
expression when you are feeding an aggregate (`sum`, `max`, `any`, `"".join(...)`) or a large stream,
since it never materializes the intermediate. Use a `tuple` for any sequence you do not intend to
mutate: it signals fixed length to the reader, is hashable (usable as a dict key or set member, ch05),
and is cheaper to allocate. A multi-field sort uses a tuple key: `key=lambda r: (r.priority, -r.score,
r.name)`.

**Operations and platform.** Switching from `list[float]` to `array` or NumPy is a real
memory-footprint lever for pods. A 10M-double `array` is 80 MB flat, while the equivalent `list` is
several hundred MB and fragments the heap. `array.tofile`/`fromfile` and `numpy.save`/`load` (with
`mmap_mode='r'`) let you persist and memory-map feature stores so a dataset larger than RAM still
streams. Binary load is roughly 60 times faster than parsing floats from text, which matters for
cold-start model warmup.

**Architecture.** The container-versus-flat distinction is a contract decision. Expose flat numeric
buffers (ndarray, `memoryview`) at hot internal boundaries (batching, feature transforms) for
zero-copy and vectorization, and expose records (tuples or Pydantic models) at API boundaries for
clarity and validation. `memoryview` is your no-copy-across-subsystems primitive, the Python analog of
passing a `ByteBuffer` slice instead of `Arrays.copyOfRange`. Do not let a `list` of boxed numbers sit
on a hot path; it is a latent scaling problem.

**Applied to ML and LLM systems.** Token-id sequences and batches are numbers plus math, so they
belong in a typed NumPy array (`int32` or `float32`), not a `list[list[int]]`. But requests have
different lengths, and a model wants a rectangular tensor, so a real batch needs padding to a common
length plus an attention mask telling the model which positions are real. Pre-fill an `int32` matrix
with the pad id, copy each sequence into its row, and set the mask:

```python
import numpy as np

batch = [[101, 7592, 102], [101, 2129, 2024, 2017, 102], [101, 9, 102, 1]]
pad_id, max_len = 0, max(len(seq) for seq in batch)

ids  = np.full((len(batch), max_len), pad_id, dtype=np.int32)   # (B, T), one packed block
mask = np.zeros((len(batch), max_len), dtype=np.int32)          # 1 = real token, 0 = pad
for i, seq in enumerate(batch):
    ids[i, :len(seq)]  = seq
    mask[i, :len(seq)] = 1

print(ids.shape, ids.dtype, ids.nbytes)   # (3, 5) int32 60  -> B*T*4 bytes, contiguous
print(ids)                                # padded rows, ready for the model / GIL-free C ops
print(mask)                               # the model attends only where mask == 1
```

A `list[list[int]]` here is a pointer array of pointer arrays of boxed ints (about 28 bytes per int
plus the pointers), ragged and unvectorizable, whereas the `int32` matrix is one flat `B*T*4`-byte
buffer you can hand straight to PyTorch or JAX (`torch.from_numpy`) with zero copying. Use the
smallest dtype the vocabulary allows (`int32` for a vocabulary below 2^31, or even `int16` or `uint8`
for tiny vocabularies); this saves memory and bandwidth directly.

---

## Senior reflexes

- "N numbers of one type with math on them" is not a `list`. Reach for `np.ndarray`, or `array.array`
  if you need only storage and I/O with no dependencies.
- When building a list with an explicit `for` and `append`, first ask whether it is a comprehension.
  If you are only summing, joining, or any-ing it, make it a generator expression and drop the list
  entirely.
- For queue or both-ends work, use `collections.deque`, never `list.pop(0)`, which is O(n) and shifts
  the whole list every call.
- When sorting by more than one field, return a tuple from `key`. For a descending numeric field
  inside a multi-key sort, negate it (`-score`) instead of reaching for `reverse`.
- When you need a clone, use `a[:]` or `list(a)`, but remember it is shallow, so nested mutables are
  shared.
- When about to write `x = mylist.sort()`, stop. `.sort()` returns `None`; you want `sorted(mylist)`.

---

## Anti-patterns and gotchas

- **`[[0] * cols] * rows` for a matrix.** Every row is the same list object, so writing one writes
  all. The result is silent data corruption in a grid or batch buffer. Fix: `[[0] * cols for _ in
  range(rows)]`.
- **Catching `list.sort()`'s return value.** `top = data.sort()` sets `top = None`, and the next line
  `None.append(...)` fails far from the cause. In-place methods return `None` by convention.
- **`list.pop(0)` or `list.insert(0, x)` as a queue.** Each is O(n), because the whole array shifts.
  Under load this is a hidden quadratic cost. Use `deque`.
- **A `list[float]` on a numeric hot path.** It works in tests but runs out of memory or is 10 to 100
  times slower in production versus NumPy. The boxing cost is invisible until scale exposes it.
- **Mutable items in a tuple.** `t = (1, 2, [30, 40]); t[2] += [50, 60]` both mutates the inner list
  and raises `TypeError`, because augmented assignment is not atomic. Such a tuple is also unhashable
  and therefore unusable as a dict key. Keep tuples entirely immutable.
- **Assuming a slice is a view.** `list`, `tuple`, and `str` slices copy, so mutating the slice does
  not touch the original (and you paid for the copy). NumPy slices are views, the opposite default.
  Know which sequence you hold.
- **Reaching for a linked list.** There is no linked list worth using. The answer is `list` or
  `deque`.

---

## Practice

1. **Batch builder (ML).** Write `build_batch(vectors, dim)` that takes an iterable of equal-length
   float sequences and returns a single `np.ndarray` of shape `(n, dim)` and dtype `float32`. Then add
   `l2_normalize(batch)` that normalizes each row using vectorized NumPy (no Python loop). Compare
   `sys.getsizeof` of the equivalent `list[list[float]]` against the ndarray's `nbytes` for n=1000,
   dim=768, and quantify the boxing cost.

2. **Rolling context window (NLP).** Implement a bounded token buffer with `collections.deque(maxlen=N)`
   that ingests a stream of token ids and always holds the last N. Prove that appending past capacity
   evicts from the front in O(1), then materialize the current window into an `array('q', ...)` ready
   to hand to a model. Contrast the cost with a `list`-based version using `list.pop(0)`.

3. **Multi-field ranking (microservice).** Given `services = [(name, region, p99_ms, error_rate), ...]`,
   return the worst 5 by a single `sorted(..., key=...)` call: error rate descending, then p99
   descending, then name ascending. Do it with a tuple key (no `Comparator`, and no `reverse=True` for
   the ascending tie-breaker; negate the descending fields instead). Then rewrite the selection as a
   generator expression feeding `heapq.nlargest` and note when that beats a full sort.

Next: [05. Dicts, Sets, and Hashing](05-dicts-sets-hashing.md)
