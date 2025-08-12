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

