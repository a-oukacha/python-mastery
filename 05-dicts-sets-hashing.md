# 05. Dicts, Sets and Hashing

In Java the `HashMap` is one data structure among many that you reach for. In Python the `dict` is closer to the runtime itself. Every namespace, every keyword argument, every object's attributes, and every JSON payload is a dict underneath. Understanding the dict and the hash contract behind it means understanding the foundation the rest of the language is built on.

## The idea

A Python `dict` is a hash table, the same data structure as Java's `HashMap`, but the language relies on it far more heavily. Module globals, class bodies, instance attributes (`obj.__dict__`), and `**kwargs` are all dicts. CPython is heavily optimised for dict, so learning to think in dicts and sets is learning to think in idiomatic Python.

Two guarantees are worth internalising up front, because they differ from Java:

1. **Insertion order is preserved** (a language guarantee since 3.7). A `dict` always behaves like Java's `LinkedHashMap`. There is no unordered-by-default `HashMap` equivalent.
2. **A key must be hashable.** This means it implements `__hash__` and `__eq__` under the same contract as Java's `hashCode`/`equals`, and violating it corrupts your map in the same way.

Sets are the same hash table with the values discarded: O(1) membership, automatic deduplication, and a small algebra (`|`, `&`, `-`, `^`) that replaces whole loops.

---

## From Java

| Java | Python | Note |
|---|---|---|
| `HashMap<K,V>` (unordered) | `dict` | dict is always insertion-ordered; there is no unordered variant |
| `LinkedHashMap` | `dict` | the default dict already *is* this |
| `TreeMap` (sorted) | `dict(sorted(d.items()))` or `sortedcontainers.SortedDict` | no built-in sorted map; sort a view |
| `Map.getOrDefault(k, d)` | `d.get(k, default)` | identical intent |
| `map.computeIfAbsent(k, f)` | `d.setdefault(k, f())` / `defaultdict(f)` | setdefault evaluates the default eagerly |
| `map.merge(k, 1, Integer::sum)` | `Counter` / `c[k] += 1` | Counter is the idiomatic tally |
| `HashSet<T>` | `set` | mutable, O(1) membership |
| `Set.of(...)` (immutable) | `frozenset(...)` | hashable, can be a dict key or set member |
| `set.retainAll(b)` | `a & b` | intersection as an operator |
| `set.addAll(b)` | `a | b` | union as an operator |
| `equals` + `hashCode` | `__eq__` + `__hash__` | same contract, same failure mode if broken |
| `Collections.unmodifiableMap` | `types.MappingProxyType(d)` | read-only view, not a copy |

**Where it breaks:**

- There is no "fast unordered" dict. Java developers reach for `HashMap` and only upgrade to
  `LinkedHashMap` when they need order. In Python you always get order at no cost, and you can rely
  on it for config precedence, JSON round-trips, and reproducible output.
- `hashCode`/`equals` is not optional boilerplate that the IDE generates. In Python you usually get
  it without effort from `@dataclass(frozen=True)` or a `NamedTuple`. When you write it by hand and get it
  wrong, the failure is silent: keys appear to disappear from the dict. This is the same bug class as in Java, covered
  in depth in ch12.
- `{}` is an empty dict, not an empty set. The empty set is `set()`. This catches most people once.
- Mutable values as keys fail loudly. `{[1,2]: "x"}` raises `TypeError: unhashable type: 'list'`.
  Java allows you to key on a mutable object, with predictably bad results; Python refuses at construction time.

---

## Core mechanics

### dict literals, comprehensions, and the core roles

```python
a = {"model": "gpt", "temp": 0.0}
b = dict(model="gpt", temp=0.0)              # kwargs -> dict (the **kwargs trick)
c = dict([("model", "gpt"), ("temp", 0.0)])  # from (k, v) pairs
d = dict.fromkeys(["a", "b", "c"], 0)        # {'a': 0, 'b': 0, 'c': 0}

# dict comprehension — the idiomatic transform/filter (no loop + put())
lengths = {tok: len(tok) for tok in ["the", "cat", "sat"]}   # {'the':3,'cat':3,'sat':3}
long_only = {t: n for t, n in lengths.items() if n > 2}

# **kwargs IS a dict; merging dicts with | and |= (3.9+)
config = {"temp": 0.0, "top_p": 1.0} | {"temp": 0.7}   # new dict, right wins
config |= {"top_p": 0.9}                                # in-place (like putAll)
```

### get, setdefault, and defaultdict: three approaches to a missing key

```python
from collections import defaultdict

# .get — read with a fallback, NEVER mutates
counts = {"the": 2}
counts.get("cat", 0)        # 0  (KeyError-free read)

# .setdefault — read-or-insert in ONE hash lookup (vs Java's two-step contains+put)
index = {}
for word, pos in [("the", 1), ("cat", 2), ("the", 5)]:
    index.setdefault(word, []).append(pos)
# {'the': [1, 5], 'cat': [2]}

# defaultdict — the factory runs automatically on missing-key ACCESS
groups = defaultdict(list)
groups["nouns"].append("cat")     # key created on the fly, no KeyError
# defaultdict(int) is the manual Counter; c[k] += 1 just works from 0
```

Note that `defaultdict` inserts on read. `dd["typo"]` creates `"typo"` with an empty value simply by
accessing it. If you only want to read, use `.get` or `dict(dd)`. This is the Python equivalent of
`computeIfAbsent` firing when you did not intend it to.

### __missing__: customise the miss on a dict subclass

```python
class StrKeyDict(dict):
    """Look keys up as strings: d[1] finds d['1']."""
    def __missing__(self, key):
        if isinstance(key, str):     # the isinstance guard prevents infinite recursion
            raise KeyError(key)
        return self[str(key)]

d = StrKeyDict({"1": "one", "2": "two"})
d[1]          # 'one'  — __missing__ coerced int->str
```

`__missing__` is only invoked by `d[k]` (via `__getitem__`); `.get` and `in` do not trigger it
unless you override them too. This inconsistency in the standard library is a genuine source of surprise (Fluent Python ch3).

### The hashable contract: the direct Java parallel

```python
# Hashable: stable __hash__ for life + __eq__. Equal objects MUST hash equal.
hash((1, 2, (3, 4)))          # ok: tuple of hashables
# hash((1, 2, [3, 4]))        # TypeError: unhashable type: 'list'

# You almost never write this by hand — frozen dataclasses generate it correctly:
from dataclasses import dataclass

@dataclass(frozen=True)        # frozen => __hash__ + __eq__ auto-generated, immutable
class TokenSpan:
    doc_id: str
    start: int
    end: int

seen = {TokenSpan("d1", 0, 3), TokenSpan("d1", 0, 3)}
len(seen)                      # 1 — value equality + matching hash => dedup works
```

The contract is identical to Java's: if `a == b` then `hash(a) == hash(b)`, and the hash must not
change while the object is a key. Break it, by mutating a key after insertion or by writing `__eq__` without a
matching `__hash__`, and lookups fail silently. This is the same failure as the Java `equals`-without-`hashCode` case.
Implementing this by hand is covered in ch12; the data-model `__dunder__` machinery is covered in ch03.

### Sets and the algebra

```python
a = {"the", "cat", "sat"}
b = {"the", "dog", "ran"}

a | b          # union           {'the','cat','sat','dog','ran'}
a & b          # intersection    {'the'}
a - b          # difference      {'cat','sat'}
a ^ b          # symmetric diff  {'cat','sat','dog','ran'}

"cat" in a     # O(1) membership — the reason sets exist

# Dedup while preserving first-seen order (set loses order; dict.fromkeys keeps it)
items = ["b", "a", "b", "c", "a"]
list(set(items))                       # deduped, ORDER NOT GUARANTEED
list(dict.fromkeys(items))             # ['b', 'a', 'c'] — deduped AND ordered
```

This distinction matters: `x in some_list` is O(n), while `x in some_set` is O(1). A membership check
inside a loop over a list is a quadratic cost that is easy to overlook. Convert the list to a set first.

---

## In practice: an NLP vocabulary and term-frequency pipeline

This example builds the front end of an NLP pipeline: tokenize a corpus, deduplicate the vocabulary, count term
frequencies, and group documents by language. Each collections type has a role to play here.

```python
from collections import Counter, defaultdict
import re

DOCS = {
    "doc1": ("en", "the cat sat on the mat the cat ran"),
    "doc2": ("en", "a dog ran and the dog sat"),
    "doc3": ("fr", "le chat le chien le chat"),
}

WORD_RE = re.compile(r"\w+")

def tokenize(text: str) -> list[str]:
    return WORD_RE.findall(text.lower())

# 1) Term frequency across the whole corpus — Counter is the tally tool.
corpus_tf: Counter[str] = Counter()
for _lang, text in DOCS.values():
    corpus_tf.update(tokenize(text))          # .update ADDS to existing counts

print(corpus_tf.most_common(3))               # [('the', 4), ('cat', 2), ('ran', 2), ...]
print(corpus_tf["dog"])                       # 2 — missing keys read as 0, never KeyError

# 2) The vocabulary is a SET — unique terms, O(1) membership, free dedup.
vocab: set[str] = set(corpus_tf)              # iterating a Counter yields its keys
print(len(vocab), "unique terms")
print("chat" in vocab)                        # True, O(1)

# 3) Group documents by language with defaultdict — no "if key not in" dance.
by_lang: dict[str, list[str]] = defaultdict(list)
for doc_id, (lang, _text) in DOCS.items():
    by_lang[lang].append(doc_id)
print(dict(by_lang))                          # {'en': ['doc1','doc2'], 'fr': ['doc3']}

# 4) Per-document term frequency — dict comprehension over Counters.
doc_tf: dict[str, Counter[str]] = {
    doc_id: Counter(tokenize(text)) for doc_id, (_lang, text) in DOCS.items()
}

# 5) Set algebra answers real questions in one line each:
en_vocab = set().union(*(doc_tf[d] for d in by_lang["en"]))
print("en-only terms:", en_vocab - {"the", "a"})         # stopword removal via difference

# 6) Counter arithmetic: drop stopwords with subtraction.
stopwords = Counter({"the": 999, "a": 999, "le": 999, "and": 999})
