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

```python
a = np.array([1.0, 2.0, 3.0, 4.0])
b = np.array([10.0, 20.0, 30.0, 40.0])

a + b          # array([11., 22., 33., 44.])  -> elementwise, one C kernel
a * 2          # array([2., 4., 6., 8.])      -> scalar broadcast
np.exp(a)      # ufunc: exp applied to every element in C
a > 2          # array([False, False,  True,  True])  -> boolean mask
a[a > 2]       # array([3., 4.])  -> masked selection, no loop
a.sum(), a.mean(), a.max()         # reductions in C
np.dot(a, b), a @ b                # dot product: 1*10+2*20+... = 300.0
```

A ufunc (universal function) is a vectorized C kernel: `np.exp`, `np.sqrt`, `np.maximum`, and the
arithmetic operators. `+` on two ndarrays is a ufunc call. You almost never need to write the loop.

### Broadcasting: align shapes without copying

Broadcasting stretches a smaller array across a larger one without materializing copies, as long as
each dimension is equal or one of them is 1:

```python
m = np.arange(12).reshape(3, 4)      # shape (3, 4)
col_means = m.mean(axis=0)           # shape (4,)  -> mean of each column
centered  = m - col_means            # (3,4) - (4,) broadcasts over rows
                                      # NO explicit loop, NO temp copy of col_means

row = np.array([1, 2, 3])            # (3,)
colv = row.reshape(3, 1)             # (3,1)
row + colv                            # (3,) + (3,1) -> (3,3) outer-sum grid
```

`axis` is the key argument for reductions on 2-D data: `axis=0` collapses rows (a per-column result),
and `axis=1` collapses columns (a per-row result). Get this wrong and your feature normalization quietly
normalizes the wrong direction.

### dtype, copy vs view: the memory gotchas

```python
big = np.ones(1_000_000, dtype=np.float64)   # 8 MB
small = big.astype(np.float32)               # 4 MB — half the RAM, enough for most models
print(big.nbytes, small.nbytes)              # 8000000 4000000

# Slicing returns a VIEW (shares memory) — mutation leaks back:
arr = np.arange(6)
sl = arr[1:4]          # view onto arr
sl[0] = 99
print(arr)             # [ 0 99  2  3  4  5]  <- original changed!
print(sl.base is arr)  # True -> it's a view; .base is None means it's a copy
safe = arr[1:4].copy() # explicit copy when you need isolation

# object dtype is the silent killer — falls back to Python objects, no C speedup:
bad = np.array([1, "two", 3.0])   # dtype('<U32') or object -> NOT a fast numeric array
print(bad.dtype)                  # everything coerced; vectorized math is gone
```

An `object` dtype means NumPy is storing Python object pointers again, so you have lost every performance
benefit and are back to interpreted speed. Always check that `.dtype` is a real numeric type.

### pandas: vectorized tabular feature work

```python
import pandas as pd

df = pd.DataFrame({
    "tokens": [12, 340, 58, 901],
    "doc_id": ["a", "b", "c", "d"],
    "text":   ["Hello", "  WORLD ", "café", "RAG"],
})

# Vectorized column math — operates on the whole Series in C, like a + b above:
df["log_tokens"] = np.log1p(df["tokens"])      # one vectorized call
df["is_long"]    = df["tokens"] > 100          # boolean Series, no loop

# Vectorized string ops via the .str accessor (recall ch06 — Unicode-aware):
df["clean"] = df["text"].str.strip().str.lower()   # strip + lowercase, vectorized

# Filtering with a boolean mask, not a loop:
long_docs = df[df["tokens"] > 100]
```

Avoid `iterrows` and `apply` when a vectorized op exists. `df.apply(f, axis=1)` and `for _, row in
df.iterrows():` run a Python-level loop over rows, the pandas equivalent of the cardinal mistake. Reach
for them only when there is genuinely no vectorized form, which is rare.

---

## In practice: vectorizing a RAG retrieval core

Consider the retrieval step of a RAG system (see `../llm-architecture-patterns-home/`). You have an embedding
matrix `E` of shape `(N, D)`, with `N` chunks each a `D`-dim vector, and a query vector `q` of shape
`(D,)`. You want the top-k chunks by cosine similarity. Here is the Java-reflex version against the
vectorized version, with timings.

```python
import numpy as np, time

rng = np.random.default_rng(0)
N, D = 50_000, 768                       # 50k chunks, 768-dim embeddings (float32 — half the RAM)
E = rng.random((N, D), dtype=np.float32)
q = rng.random(D).astype(np.float32)

# --- The cardinal sin: a Python loop over the matrix (Java muscle memory) ---
def cosine_loop(E, q):
    qn = q / np.linalg.norm(q)
    sims = np.empty(len(E), dtype=np.float32)
    for i in range(len(E)):              # <-- 50,000 interpreter iterations
        row = E[i]
        sims[i] = row @ qn / np.linalg.norm(row)
    return sims

# --- The vectorized version: push the whole thing into C ---
def cosine_vectorized(E, q):
    En = E / np.linalg.norm(E, axis=1, keepdims=True)   # normalize every row, broadcast
    qn = q / np.linalg.norm(q)
    return En @ qn                       # (N, D) @ (D,) -> (N,)  one matmul = N dot products

t0 = time.perf_counter(); s1 = cosine_loop(E, q);       t_loop = time.perf_counter() - t0
t0 = time.perf_counter(); s2 = cosine_vectorized(E, q); t_vec  = time.perf_counter() - t0

print(f"loop:       {t_loop*1000:8.1f} ms")
print(f"vectorized: {t_vec*1000:8.1f} ms   ({t_loop/t_vec:.0f}x faster)")
assert np.allclose(s1, s2, atol=1e-5)    # same answer

# Top-k retrieval — argpartition (O(N)) beats full sort for k << N:
k = 5
top = np.argpartition(-s2, k)[:k]        # indices of the k largest, unsorted
top = top[np.argsort(-s2[top])]          # then sort just those k
print("top-k chunk ids:", top, "scores:", s2[top])
```

A typical result is that the loop runs in hundreds of milliseconds while the vectorized matmul runs in a few,
a 50 to 100 times gap on the same hardware for the same answer. The vectorized form is also one line of intent
("normalize rows, then matmul"), which is the real architectural payoff: it reads as the math.

### The NLP front of the pipeline: tokenize, embed, batch

Before retrieval you turn text into vectors. Tokenization splits text into subword units (BPE; recall
ch06, where bytes and Unicode matter and `"café"` is not 4 ASCII chars). Then you batch the chunks through
the embedding model (recall ch17, batching for throughput) rather than embedding one at a time:

```python
def chunk_text(text: str, size: int = 200, overlap: int = 40) -> list[str]:
    """Sliding-window chunks (token counts in real code; chars here for illustration)."""
    step = size - overlap
    return [text[i:i + size] for i in range(0, len(text), step)]

def fake_embed(batch: list[str]) -> np.ndarray:
    """Stand-in for a model call. Real: tokenizer + model.encode(batch)."""
    rng = np.random.default_rng(abs(hash("".join(batch))) % (2**32))
    return rng.random((len(batch), 768), dtype=np.float32)

def embed_corpus(chunks: list[str], batch_size: int = 64) -> np.ndarray:
    """Batch for throughput, then vstack into one (N, D) matrix — the retrieval index."""
    mats = [fake_embed(chunks[i:i + batch_size])
            for i in range(0, len(chunks), batch_size)]
    return np.vstack(mats)               # one contiguous matrix, ready for cosine_vectorized

chunks = chunk_text("café au lait " * 500)
E = embed_corpus(chunks)
print(E.shape, E.dtype)                  # (..., 768) float32
```

The loop over batches is fine, because it is small (N/64 iterations) and each iteration does heavy C work.
The loop you must never write is the one over individual elements or rows of the array.

---

## Tiered notes

**Senior developer.** The single most useful debugging habit is printing `arr.shape` and
`arr.dtype` constantly. Most NumPy bugs are a shape mismatch (broadcasting did something you did not
intend) or a dtype surprise (an `object` array, or float64 where you wanted float32). When a vectorized
op gives the wrong answer, it is almost always the wrong `axis`. Cross-check against ch16: NumPy's
operators are operator overloading at scale, since `a @ b` is `a.__matmul__(b)` and a vectorized `__add__`
runs the C kernel. The ndarray is the canonical example of the vector type you saw built by hand.

**Operations and platform.** dtype is a capacity-planning decision. A 1M by 768 float64 index is
roughly 6 GB; float32 halves it to roughly 3 GB, and most embedding models are trained and served in float32 (or even
fp16) anyway, so pick the dtype deliberately. NumPy releases the GIL during heavy C kernels, so big
matmuls do parallelize across threads even on CPython, but only the C part; the Python loop version
holds the GIL the whole time. Watch peak RSS, because an unintended copy (or an `object` dtype) can exceed your
memory budget quietly. Pin `numpy` and `pandas` versions in the lockfile, since broadcasting and dtype-promotion
rules have shifted across major versions.

**Architecture.** Vectorize first, then reach for a specialized store. A NumPy matmul over a few
hundred-thousand vectors is fast enough to serve directly, so you do not need a vector database on day one.
The decision boundary arrives when N grows past what fits in RAM, or when you need ANN (approximate nearest
neighbor) sub-linear search; then move to FAISS or a vector DB. Until then, the vectorized in-memory
matrix is simpler, has no extra moving part, and is the baseline you must beat. The build-vs-buy question here
is NumPy versus a vector DB, and the answer is usually NumPy until it stops scaling.

**Applied to ML and LLM systems.** The retrieval core of RAG is normalize-once, matmul, partial-sort. Do not
re-normalize per query: store the index already unit-length (float32), so cosine similarity collapses
to a single `E @ q`. Then for top-k never `np.sort` the whole score vector (O(N log N)); `np.argpartition`
is O(N), guaranteeing only that the k largest land in the tail, which is all you need before a small final sort.

```python
import numpy as np

rng = np.random.default_rng(0)
N, D, k = 100_000, 768, 5
raw = rng.random((N, D), dtype=np.float32)

# Normalize ONCE at index-build time; store the unit-length matrix:
E = raw / np.linalg.norm(raw, axis=1, keepdims=True)   # (N, D) float32, ||row|| == 1

# Query time: normalize q, then cosine == one matmul (no per-row norm):
q = rng.random(D).astype(np.float32)
q /= np.linalg.norm(q)
scores = E @ q                                          # (N,) cosine sims, one C kernel

# O(N) top-k: argpartition drops the k largest into the tail, then sort just those k:
top = np.argpartition(scores, -k)[-k:]                 # k largest indices, unsorted
top = top[np.argsort(scores[top])[::-1]]               # sort only k, descending
print(top, scores[top])                                # chunk ids + similarities
```

---

## Senior reflexes

- When you see a `for` over an array, stop. Ask what the whole-array expression is before typing the
  loop body. The loop is the smell; the vectorized form is the fix.
- For `df.iterrows()` or `df.apply(axis=1)`, reach for a vectorized column op or a `.str`/`.dt` accessor
  first. Row-wise apply is the pandas cardinal mistake in disguise.
- For a wrong numeric answer from a 2-D op, check `axis`. `axis=0` (down columns) versus `axis=1` (across
  rows) is the usual culprit.
- When memory grows unexpectedly, check `.dtype` and whether you made a copy. The float64 default and accidental
  copies are the two usual suspects; `astype(np.float32)` and views fix most of it.
- For cosine search, normalize rows once (`/ np.linalg.norm(E, axis=1, keepdims=True)`),
  after which it is a single `E @ q`. Never loop the rows.
- When data changes unexpectedly, it was a view. Slicing shares memory; add `.copy()` when you need
  isolation.

---

## Anti-patterns and gotchas

- The Python `for` over an ndarray. The cardinal mistake. Correct, and 10 to 100 times too slow because each
  iteration pays the interpreter tax. Replace it with a whole-array expression.
- `iterrows` or row-wise `apply` for something vectorizable. The same mistake in pandas form. Use `df["a"] +
  df["b"]`, not a loop, and `df["x"].str.lower()`, not `apply`.
- Ignoring the float64 default. `np.array([...])` of floats is float64; your model wants float32.
  This doubles memory and bus traffic for nothing. Set `dtype=` at creation.
- Accidental `object` dtype. Mixing types (`np.array([1, "x"])`) or non-numeric data quietly
  produces an `object` array, back to interpreted speed with no vectorization. Always verify `.dtype`.
- View-versus-copy confusion. Mutating a slice mutates the parent, because it is a view; expecting a copy and
  getting a view, or the reverse, corrupts data. Use `.copy()` to be explicit, and check `.base`.
- Wrong `axis`. Normalizing or aggregating along the wrong axis gives plausible-but-wrong numbers
  that pass every type check, a silent correctness bug. Verify against `.shape`.
- Re-normalizing inside the hot loop. Computing `np.linalg.norm(row)` per row in a loop is the
  slow path; normalize the whole matrix once with broadcasting, then matmul.

---

## Practice

1. **Beat the loop (ML pipeline).** Build a `(100_000, 384)` float32 random embedding matrix and a
   query vector. Write `cosine_loop` and `cosine_vectorized`, assert they agree with `np.allclose`, and
   print the speedup ratio. Then add top-k with `np.argpartition`. The goal is to observe the gap of 50 times or more and the
   one-line vectorized form on your own machine.

2. **De-loop a feature table (ML pipeline).** Given a `DataFrame` of `[doc_id, raw_text, token_count]`,
   add columns `clean_text` (strip and lowercase via `.str`), `log_tokens` (`np.log1p`), and `is_long`
   (`token_count > median`), without `iterrows` or `apply`. Then write the `iterrows` version and
   time both to prove the vectorized one wins.

3. **Chunk, batch, embed, retrieve (NLP pipeline).** Implement `chunk_text` with overlap, batch the
   chunks through a `fake_embed` stand-in (recall ch17 batching), `vstack` into an index matrix, and run
   the vectorized cosine search to return the top-3 chunks for a query. Verify the index is `float32`
   and contiguous (`.flags['C_CONTIGUOUS']`). As a bonus, handle a `"café"`-style non-ASCII chunk and
   confirm it survives the pipeline (recall ch06).

Next: [32. Capstone: LLM-Backed Microservice](32-capstone.md)
