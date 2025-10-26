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

