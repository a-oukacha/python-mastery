# 31. Python for ML/NLP

In Java you make loops fast, because the JIT compiles your `for` into tight machine code. In
NumPy and pandas you make loops disappear: you express a whole-array operation and let C-backed
kernels run the loop for you. A Python `for` over an array is the cardinal mistake of numerical Python,
running 10 to 100 times slower because every iteration pays the interpreter tax. The principle is to push the loop into
NumPy and C rather than write it in Python.

## The idea

A Python `list` is a box of pointers to heap-allocated `PyObject`s of arbitrary type (recall ch04). A
NumPy `ndarray` is one contiguous C buffer of a single fixed `dtype`. That single difference is what
matters: because the elements are typed and packed, NumPy can run the inner loop in compiled C, using
SIMD, staying cache-friendly, and avoiding per-element interpreter overhead and boxing.

You therefore stop thinking "for each element, do X" and start thinking "do X to the entire array." This
is the vectorization mindset. `a + b`, `a * 2`, `np.exp(a)`, and `matrix @ vector` are each one call
that runs a C loop over millions of elements. The retrieval core of a RAG system, namely cosine similarity
of a query vector against a million-row embedding matrix, is one matrix multiply rather than a million
dot-product loops.

For a Java engineer the trap is muscle memory. Your instinct is to iterate, and Python lets you, so
it quietly runs 50 times slower than it should. The fix is a reflex: when you see yourself writing a loop
over an array, stop and ask what the whole-array operation is.

---

## From Java

| Java / JVM | Python + NumPy/pandas | Where it breaks |
|---|---|---|
| `double[]` / `float[]`: typed, contiguous, JIT-fast loops | `np.ndarray` with a `dtype`: typed, contiguous, C-loop fast | a Python `for` over an ndarray is not JIT-compiled; it is interpreted, 10 to 100 times slower |
| `for (int i…) c[i]=a[i]+b[i];` (fast on JVM) | `c = a + b` (fast); a Python loop here is the anti-pattern | writing the loop in Python throws away the entire point of NumPy |
| ND4J / DL4J / `INDArray` for tensors | `ndarray` is the native tensor type, no extra lib | NumPy semantics (broadcasting, views) differ from ND4J, so do not transliterate |
| `Stream.map(x -> x*2)`: lazy, object-per-element | `arr * 2`: eager, one C kernel, zero boxing | streams box primitives; NumPy never boxes, a different cost model |
| Spring `JdbcTemplate` row-by-row mapping | pandas `DataFrame`: columnar, vectorized per column | `df.iterrows()` / `.apply()` reintroduce the per-row Python loop you came to avoid |
| `float` (4 B) vs `double` (8 B), explicit | `np.float32` vs `np.float64`, where the default is float64 | the default float64 quietly doubles memory versus the float32 your model probably wants |
| array copy is explicit (`Arrays.copyOf`) | slicing returns a view, not a copy | mutating a slice mutates the original, which surprises Java devs expecting copy semantics |

The big break: on the JVM, "write a loop" is correct and fast. In Python it is
correct and slow. The performance lives in the C library, reachable only through whole-array
expressions. Your most valuable Java reflex, that a loop is just a loop and the JIT handles it, is exactly
the reflex that makes your first NumPy code 50 times too slow.

---

## Core mechanics

### ndarray vs list: typed, contiguous, dtyped

```python
import numpy as np

xs = [1, 2, 3, 4]                 # list of pointers to int PyObjects
a  = np.array([1, 2, 3, 4])       # one contiguous C buffer
print(a.dtype, a.shape, a.nbytes) # int64 (4,) 32   -> 8 bytes * 4 elements

f = np.array([1.0, 2.0, 3.0])     # inferred float64 (the default — note this!)
print(f.dtype)                    # float64

# Constructors you actually use:
np.zeros((2, 3))                  # 2x3 of 0.0 (float64)
np.ones(5, dtype=np.float32)      # pick the dtype explicitly
np.arange(0, 10, 2)               # array([0, 2, 4, 6, 8])
np.linspace(0, 1, 5)             # 5 evenly spaced points in [0, 1]
np.random.default_rng(0).random((3, 4))  # 3x4 in [0,1), seeded RNG
```

### Vectorized ops and ufuncs: the loop runs in C
