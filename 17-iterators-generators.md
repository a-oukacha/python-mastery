# 17. Iterators, Generators and Lazy Pipelines

An iterator is a value you do not have yet. A generator is the cheapest way to produce one: a
function that pauses on `yield`, returns one item, and resumes where it left off. Chaining
generators yields a streaming pipeline that processes a multi-gigabyte corpus in constant memory,
because the whole dataset never exists at once. This is one of Python's largest ergonomic
advantages over Java, and it has no direct equivalent there.

## The idea

Everything you loop over in Python with `for`, including a list, a file, a `dict`, a `range`, or
a network socket, is an iterable: an object that can hand you an iterator via `iter()`. The
iterator is the cursor; it implements `__next__()`, returning the next item or raising
`StopIteration` when exhausted. The `for` statement is sugar over `iter()`, `next()`, and a
`try/except StopIteration`.

You rarely write that protocol by hand. You write a generator function: any `def` with a `yield`
in its body. Calling it returns a generator object (a lazy iterator) that runs your code only as
items are pulled. The key property is laziness: work happens on demand, one item at a time, so an
infinite or 50-gigabyte stream costs the same memory as a single element. Compose generators end
to end and each stage pulls from the previous one, forming a pipeline where data flows item by
item and is never materialized in full.

---

## From Java

| Java | Python | Note |
|---|---|---|
| `Iterable<T>` / `iterator()` | `__iter__()` returns an iterator | same split: iterable produces iterators |
| `Iterator<T>` `hasNext()`/`next()` | `__next__()` + `StopIteration` | no `hasNext`; you call `next()` and catch the stop |
| `for (T x : coll)` | `for x in coll:` | both call the iterator protocol behind the curtain |
| `Stream<T>` (lazy, single-use) | generator (lazy, single-use) | both consumed once; re-iterate means rebuild |
| `.map()/.filter()/.collect()` | genexp / `itertools` / `list()` | terminal op corresponds to `list()`/`sum()`/`for` |
| `Stream.iterate()` infinite | `itertools.count()` / `while True: yield` | both can be unbounded |
| `flatMap` | `yield from` / `chain.from_iterable` | flatten nested streams |
| *(nothing)* | **`yield`** | Java has no coroutine-style generator function |

**Where it breaks.** Java's `Stream` is lazy, but you build it with a fluent chain of method
calls and a finite set of operators. There is no `yield`: to write a custom lazy source in Java
you implement `Spliterator` or `Iterator` by hand, a stateful class with explicit cursor fields.
Python's `yield` lets you write the logic linearly and the runtime handles the state machine, so
a 30-line `Spliterator` becomes a 3-line generator. The second trap is that a Python generator,
like a `Stream`, is exhausted after one pass, yet it looks like a collection because `for` works
on it. Loop over the same generator twice and the second loop sees nothing, silently. Java's
compiler at least refuses to reuse a consumed `Stream` (`IllegalStateException`); Python simply
returns empty results.

---

## Core mechanics

### The protocol by hand: what `for` actually does

```python
s = "ABC"
it = iter(s)            # iterable -> iterator
while True:
    try:
        print(next(it))  # pull one item
    except StopIteration:
        break            # exhausted
# A / B / C
```

An iterable has `__iter__`; an iterator has `__next__` and an `__iter__` that returns `self`.
That self-return is why you can use `for` over an iterator directly.

```python
from collections.abc import Iterator, Iterable
print(isinstance(iter([]), Iterator))  # True
print(isinstance([], Iterable))        # True
print(isinstance([], Iterator))        # False  -- a list is iterable, not an iterator
```

### A generator function: the easy way

Any function with `yield` is a generator factory. Calling it runs no code; it returns a paused
generator object.

```python
def gen_AB():
    print("start")
    yield "A"
    print("middle")
    yield "B"
    print("end")

g = gen_AB()            # nothing printed yet — body hasn't run
print(next(g))          # start \n A
print(next(g))          # middle \n B
print(next(g))          # end -> then StopIteration
```

Execution suspends at each `yield` and resumes on the next `next()`. Local state, including
variables and loop position, is preserved between resumes. That is the state machine you would
hand-code in Java, generated for you.

### Lazy `Sentence`: only reads what is pulled (cf. ch04, sequences)

```python
import re, reprlib

class Sentence:
    def __init__(self, text):
        self.text = text
    def __repr__(self):
        return f"Sentence({reprlib.repr(self.text)})"
    def __iter__(self):
        for match in re.finditer(r"\w+", self.text):  # finditer is lazy; findall is eager
            yield match.group()

print(list(Sentence("The quick brown fox")))  # ['The', 'quick', 'brown', 'fox']
```

`re.finditer` yields matches on demand; if the caller only takes the first word, the rest of the text
is never scanned.

### Generator expressions, genexp (cf. ch02, comprehensions)

A genexp is a listcomp with parentheses: the same syntax, a lazy result. Use it for streaming, and
use a listcomp only when you actually need the whole list in memory.

```python
nums = (x * x for x in range(1_000_000) if x % 2)  # builds nothing
print(next(iter(nums)))   # 1 — first item computed on demand
total = sum(x * x for x in range(1_000_000))        # drop the parens inside a call
```

### Infinite streams stay finite to use

```python
import itertools

evens = (n for n in itertools.count(0, 2))          # 0,2,4,... forever
first5 = list(itertools.islice(evens, 5))           # [0, 2, 4, 6, 8] — bounded slice
```

`count` never ends; `islice` is the lazy `LIMIT`. You can hold an infinite generator and only
ever realize the slice you ask for.

### `yield from`: delegate to a subgenerator (Java's `flatMap`)

```python
def chain(*iterables):
    for it in iterables:
        yield from it          # flatten: drive each sub-iterable in turn

print(list(chain("AB", range(2))))   # ['A', 'B', 0, 1]
```

`yield from sub` pauses the outer generator and lets `sub` yield straight through to the consumer
until it is exhausted, then resumes. It also propagates a subgenerator's `return` value, which
matters for classic coroutines (ch21 covers async generators).

### The `itertools` toolkit (Python's `Stream` operators)

```python
import itertools as it

it.count(10, 5)                 # 10, 15, 20, ...    infinite counter
it.chain(a, b, c)               # concatenate iterables lazily
it.islice(src, 2, 10, 2)        # lazy slice: start, stop, step
it.groupby(sorted_rows, key)    # runs of consecutive equal keys (input must be sorted by key!)
g1, g2 = it.tee(src, 2)         # two independent iterators over one source (buffers!)
```

Note that `groupby` only groups adjacent equal keys, so sort by the key first, exactly as SQL
`GROUP BY` needs an `ORDER BY` for streaming. `tee` buffers items consumed by one branch but not
the other, so two branches that drift far apart can exhaust memory.

---

## In practice: a streaming NLP corpus pipeline (cf. ch31, ML/NLP)

A 40-gigabyte `corpus.jsonl` (one JSON document per line) must be read, cleaned, tokenized, and
batched for a model without ever loading the file into memory. Each stage is a generator that
pulls from the previous one. Data flows one document at a time, and memory stays flat regardless
of file size.

```
file lines ──▶ read_jsonl ──▶ clean ──▶ tokenize ──▶ batched ──▶ model.encode
 (40 GB on    (1 dict at     (1 str)   (1 list of    (1 list of   (one batch
  disk)        a time)                  tokens)       N docs)       in RAM)
   └── lazy ──────┴────────────┴──────────┴────────────┴──── each stage pulls one item upstream ──┘
```

```python
import json, re, itertools
from collections.abc import Iterator

def read_jsonl(path: str) -> Iterator[dict]:
    with open(path, encoding="utf-8") as f:
        for line in f:                       # iterating a file = lazy line-by-line, never .read()
            line = line.strip()
            if line:
                yield json.loads(line)

def clean(docs: Iterator[dict]) -> Iterator[str]:
    for doc in docs:
        text = doc.get("text", "")
        text = re.sub(r"\s+", " ", text).strip().lower()   # normalize whitespace + case
        if text:                                            # filter empties (Stream.filter)
            yield text

def tokenize(texts: Iterator[str]) -> Iterator[list[str]]:
    for text in texts:
        yield re.findall(r"[a-zà-ÿ0-9]+", text)             # map: str -> list[str]

def batched(items: Iterator, size: int) -> Iterator[list]:
    it = iter(items)
    while batch := list(itertools.islice(it, size)):        # pull `size` at a time, lazily
        yield batch                                         # stop when islice yields nothing

# Compose the pipeline — still NOTHING has executed; it's a recipe, not a run.
pipeline = batched(tokenize(clean(read_jsonl("corpus.jsonl"))), size=512)

for batch in pipeline:                       # the for loop is what *drives* the whole chain
    embeddings = model.encode(batch)         # only 512 docs live in RAM at once
    store(embeddings)
```

The whole pipeline holds one document per stage plus one batch in memory, a few megabytes,
whether the file is 40 megabytes or 40 gigabytes. In Java you would reach for `Files.lines()` (a
lazy `Stream<String>`) and chain `.map().filter()`, then hand-roll the batching with a custom
`Collector` or a `Spliterator`, because `Stream` has no built-in `batched`. Here `batched` is six
lines, reusable, and reads top to bottom.

Python 3.12+ ships `itertools.batched(iterable, n)`; use it instead of the hand-rolled version
above in real code. The hand-rolled one is shown to make the `islice` mechanic explicit.

**Senior developer.** Type the stages with `Iterator[X]` (or `Iterable[X]` for inputs you only
loop once). It documents the pipeline as a data-flow contract and lets `mypy` catch a stage wired
to the wrong upstream, the equivalent of a typed `Stream<T>` signature.

---

## Tiered notes

**Senior developer.** Prefer a genexp over a listcomp as soon as the result is only iterated,
not indexed or reused: `sum(x*x for x in data)` allocates nothing, while
`sum([x*x for x in data])` builds a throwaway list. Generators are also the idiomatic way to
implement `__iter__`, since a three-line generator method replaces an entire hand-written
iterator class. Reach for `itertools` before writing a loop; `chain`, `islice`, `groupby`,
`takewhile`, and `dropwhile` cover most stream shaping and are implemented in C.

**Operations and platform.** Laziness is a lever on memory and latency. A streaming pipeline
gives you constant RSS and a time-to-first-item near O(1) rather than loading everything before
starting: the pod's memory limit no longer scales with input size, and a stuck downstream stage
applies natural backpressure because it stops pulling. But laziness defers errors. A malformed
line on row 9,000,000 only fails when the consumer reaches it, often far from the source, so wrap
stages to log failures with context rather than surfacing a bare `JSONDecodeError` deep in a
`for` loop. Remember too that a generator holds resources, such as an open file, until it is
exhausted or closed, so do not leak file handles by abandoning a half-consumed pipeline.

**Architecture.** Generators are Python's answer to unbounded data and pipeline decomposition.
Each stage is independently testable (feed it a list, assert the output list), swappable, and
reusable, so the same `clean` and `tokenize` stages serve training, inference, and evaluation.
This is the Pipes-and-Filters pattern with the filters as pure generators. The trade-off against
an eager batch is that you lose random access and multi-pass (a stream is one-shot), and
debugging a deep lazy chain is harder because there is no intermediate snapshot to inspect. When
you need both, materialize a checkpoint stage to disk (Parquet) and resume lazily from there.

**Applied to ML and LLM systems.** An LLM completion is a generator. Tokens arrive incrementally
over the wire, so you `yield` each one the instant it lands, which is what powers the live typing
effect in a chat UI without buffering the full reply. The same laziness scales the other way: to
embed a large corpus, build a generator pipeline and slice it with `itertools.batched(stream, 32)`
so that only one batch sits in RAM, never the whole dataset.

```python
import itertools
from collections.abc import Iterator

def fake_llm_stream(prompt: str) -> Iterator[str]:      # stand-in for an LLM API stream
    for tok in f"answer to {prompt} arrives token by token".split():
        yield tok                                       # each token the instant it decodes

def as_chunks(tokens: Iterator[str]) -> Iterator[str]:
    for tok in tokens:
        yield tok + " "                                 # forward live — never hold the full reply

for chunk in as_chunks(fake_llm_stream("hi")):
    print(chunk, end="", flush=True)                    # renders progressively, like a chat box
print()

corpus = (f"doc-{i}" for i in range(1000))              # lazy: could be 40 GB on disk
for batch in itertools.batched(corpus, 32):             # 3.12+: 32 docs per embed call
    pass  # embeddings = model.encode(batch)            # only one batch lives in memory
print(f"last batch size: {len(batch)}")                 # 1000 % 32 -> 8
```

---

## Senior reflexes

- If the input might be large or infinite, use a generator, not a list. Default to lazy and
  materialize with `list()` only when you have decided you need it all.
- If you are looping only to accumulate or transform, feed a genexp into `sum`, `any`, `max`, or
  `set`, or use an `itertools` one-liner. The explicit loop is usually unnecessary.
- If you need the first N items, a window, or a slice of a stream, use `itertools.islice`, never
  `list(stream)[:n]`, which drains the whole thing first.
- To flatten nested iterables, use `yield from` or `chain.from_iterable`, not nested loops.
- For a custom `__iter__`, write a generator method (`for ...: yield`), never a hand-rolled
  iterator class with index fields.
- To group adjacent records, use `itertools.groupby` after sorting by the key. If it returns
  incorrect groups, you forgot the sort.

---

## Anti-patterns and gotchas

- **Re-iterating an exhausted generator.** A generator yields once. Assigning `gen = (...)` and
  then looping over `gen` twice leaves the second loop empty, silently. If you need multiple
  passes, store a list, rebuild the generator by calling the factory again, or use
  `itertools.tee`.
- **Calling `list(huge_lazy_thing)` defensively.** Wrapping a streaming source in `list()`
  defeats the purpose and exhausts the pod's memory. Keep it lazy until the last possible moment.
- **Calling `len()` or indexing a generator.** `len(gen)` and `gen[0]` raise `TypeError`, because
  a generator has no length and no random access. Use `next()`, `islice`, or convert
  deliberately.
- **Using `groupby` without sorting.** It groups consecutive equal keys only. Unsorted input
  yields fragmented groups and no error, a common data bug.
- **Mutating the source mid-iteration.** Changing a `list` or `dict` while iterating it raises
  `RuntimeError: dictionary changed size during iteration` or skips elements. Iterate a copy.
- **Misunderstanding `return value` inside a generator.** `return x` in a generator does not yield
  `x`; it sets `StopIteration.value`, retrievable only via `yield from`. New developers expect
  `return` to emit a final item, and it does not.
- **Swallowing `StopIteration` inside a generator.** Per PEP 479, a `StopIteration` that bubbles
  out of a generator body becomes a `RuntimeError`. Do not let a `next()` inside a generator leak
  its stop; guard it with a default, as in `next(it, sentinel)`.

---

## Practice

1. **Streaming log analytics (microservice).** Given a multi-gigabyte access log, write a
   generator pipeline that parses lines, filters for status at or above 500, and groups by
   endpoint, emitting `(endpoint, error_count)` in constant memory. Verify with `tracemalloc`
   that peak memory is independent of file size. (Hint: sort or cluster by endpoint first for
   `groupby`.)

2. **Infinite token stream (NLP).** Build `cycle_corpus(paths)` that endlessly re-reads a list of
   corpus files (use `itertools.cycle` over the file list and `chain` per file), then layer
   `shuffle_buffer` (a generator holding a sliding buffer of N items, yielding random ones) and
   `batched`. This is the shape of a real training data loader. Prove that it never terminates and
   never grows past the buffer.

3. **`yield from` tree walk.** Represent a JSON config as nested dicts and lists, then write a
   single generator `walk(node, path=())` that yields `(dotted.path, leaf_value)` for every scalar
   leaf, delegating into sub-nodes with `yield from`. Compare your line count to an equivalent
   Java recursive `Spliterator`.

Next: [18. Context Managers, with and match](18-context-managers-match.md)
