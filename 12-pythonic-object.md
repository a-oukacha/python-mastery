# 12. Building a Pythonic Object

A Python class is not a collection of getters and setters; it is a set of promises to the runtime. Implement the right dunder methods and your object integrates with the language: it prints usefully, compares by value, drops into a `set`, formats with `:.2f`, and rebuilds from a dict. This chapter builds that object by hand so that chapter 13 can show the machinery that generates it.

## The idea

In Java you reach for Lombok `@Data`, a `record`, or an IDE that generates `equals`, `hashCode`, and `toString`. Those exist because a well-behaved value object is tedious to write by hand and easy to get subtly wrong: forget a field in `hashCode`, and you break the `equals` contract. Python has the same problem and the same eventual answer (dataclasses, ch. 13), but the protocol underneath is a set of explicit dunder methods. A senior Python engineer needs to know what those methods promise, because the generated version is sugar over them.

A Pythonic object cooperates with the language's protocols rather than fighting them: `repr()`, `str()`, `==`, `hash()`, `format()`, unpacking, and `copy`. Build it once by hand and you will understand exactly what `@dataclass(frozen=True)` does for you, and when to drop back to hand-rolled code.

This chapter builds a `Span`, an immutable, hashable NLP value object that holds the `(text, start, end, label)` result of a tokenizer or entity recognizer.

---

## From Java

| Java / Spring | Python | Where it breaks |
|---|---|---|
| `toString()` (one method) | two methods: `__repr__` (developers) + `__str__` (users) | Java conflates them; Python splits unambiguous-for-debug from friendly-for-display |
| `equals(Object)` | `__eq__(self, other)` | `==` calls `__eq__`; identity is the separate `is` operator (Java `==`) |
| `hashCode()` | `__hash__(self)` | same contract (`a==b` implies `hash(a)==hash(b)`), but defining `__eq__` silently sets `__hash__=None` |
| `String.format` / `MessageFormat` | `__format__(self, spec)` | the object itself owns the format mini-language: `f"{span:label}"` |
| static factory `Span.of(...)` | `@classmethod from_match(cls, ...)` | `cls` is passed in, so factories are subclass-aware for free |
| `static` helper method | `@staticmethod` | rarely used in Python; a module-level function is usually better |
| `private final` field | `_x` (convention) or `__x` (name-mangled) | no enforcement; `private` is a request, not a wall |
| `final` class / immutability | `__slots__` + read-only `@property` + frozen pattern | immutability is built, not declared; nothing stops `object.__setattr__` |
| getters everywhere | bare attribute access `span.start` | adding a getter later is non-breaking via `@property` (ch. 22) |

**Where it breaks.** This trap catches every Java developer. In Java, `hashCode()` and `equals()` are independent methods that you override together by discipline. In Python, the moment you define `__eq__`, the interpreter sets `__hash__` to `None`, making your object unhashable. Your value object silently stops working in a `set` or as a `dict` key, and the failure shows up far from the cause. You must define `__hash__` explicitly, and only do so once the object is effectively immutable. This is the `__eq__`/`__hash__` contract from ch. 05, enforced by the runtime in a way Java's never is.

---

## Core mechanics

### `__repr__` versus `__str__`: two audiences

```python
class Span:
    def __init__(self, text: str, start: int, end: int, label: str = "") -> None:
        self.text = text
        self.start = start
        self.end = end
        self.label = label

    def __repr__(self) -> str:
        # For DEVELOPERS: unambiguous, ideally eval-able back into an equal object.
        cls = type(self).__name__
        return f"{cls}(text={self.text!r}, start={self.start}, end={self.end}, label={self.label!r})"

    def __str__(self) -> str:
        # For USERS / logs: friendly, lossy-OK.
        tag = f" [{self.label}]" if self.label else ""
        return f"{self.text!r}@{self.start}:{self.end}{tag}"


s = Span("Berlin", 11, 17, "GPE")
print(repr(s))   # Span(text='Berlin', start=11, end=17, label='GPE')
print(str(s))    # 'Berlin'@11:17 [GPE]
s                # in the REPL -> __repr__   Span(text='Berlin', ...)
print(s)         # print() -> __str__        'Berlin'@11:17 [GPE]
```

The `!r` conversion calls `repr()` on the field, which is why `text` shows with quotes. As a rule of thumb, `__repr__` should look like the constructor call so that `eval(repr(s))` could rebuild it, while `__str__` is what an end user or a log line wants. If you implement only one, implement `__repr__`, because `str()` falls back to it but not the reverse.

### `__eq__` and `__hash__`: the contract, together

```python
class Span:
    def __init__(self, text, start, end, label=""):
        self._text, self._start, self._end, self._label = text, start, end, label

    def _key(self) -> tuple:
        return (self._text, self._start, self._end, self._label)

    def __eq__(self, other) -> bool:
        if not isinstance(other, Span):
            return NotImplemented          # let the OTHER side try; don't force False
        return self._key() == other._key()

    def __hash__(self) -> int:
        return hash(self._key())           # hash a tuple of the same fields used in __eq__
```

Three points a Java developer must internalize:

1. Return `NotImplemented`, not `False`, when the other operand is an unknown type. This lets Python try the reflected operation (`other.__eq__(self)`), which is the symmetry the operator protocol depends on (ch. 16). Returning `False` short-circuits that.
2. `__hash__` must use the same fields as `__eq__`, or you break the contract `a == b` implies `hash(a) == hash(b)` (ch. 05) and your objects vanish from sets. Hashing a tuple of the key fields is the idiomatic single line.
3. If you define `__eq__` and omit `__hash__`, the object is unhashable. To verify:

```python
class Mutable:
    def __eq__(self, other): return True   # defined __eq__, no __hash__

hash(Mutable())   # TypeError: unhashable type: 'Mutable'
```

### Immutability so hashability is honest

A hashable object's value must never change, or it gets lost in its own `set`. We store state in `_`-prefixed fields and expose each through a read-only `@property` (full treatment in ch. 22). The constructor validates invariants and writes the private fields directly:

```python
class Span:
    __slots__ = ("_text", "_start", "_end", "_label")          # no per-instance __dict__ (see below)

    def __init__(self, text: str, start: int, end: int, label: str = "") -> None:
        if start < 0 or end < start:
            raise ValueError(f"invalid offsets: start={start}, end={end}")
        self._text, self._start, self._end, self._label = text, start, end, label

    @property                          # read-only: getter, no setter -> assignment raises
    def start(self) -> int: return self._start
    # ... text, end, label follow the same one-line pattern ...

    @property
    def length(self) -> int:           # COMPUTED, not stored — Java would write getLength()
        return self._end - self._start
```

There is no `private final` in Python. A read-only `@property` (a getter with no setter) raises `AttributeError` on assignment, and that is our enforcement layer. It is a cover on a switch, not a lock: a determined caller can still call `object.__setattr__(span, "_start", 0)`. Python's stance is that everyone involved is a consenting adult; if you reach past the property, you own the breakage.

### `__format__`: own the format mini-language

```python
    def __format__(self, spec: str = "") -> str:
        if spec == "label":
            return self._label or "O"          # 'O' = outside, IOB convention
        if spec == "iob":
            return f"{self._label or 'O'}:{self._start}-{self._end}"
        if spec == "" or spec == "s":
            return str(self)
        raise ValueError(f"unknown format spec {spec!r} for Span")

# f-strings, format(), and str.format() all delegate to __format__:
print(f"{s:label}")   # GPE
print(f"{s:iob}")     # GPE:11-17
print(format(s))      # 'Berlin'@11:17 [GPE]   (empty spec -> __str__)
```

The text after the `:` in `f"{obj:spec}"` is handed verbatim to `__format__` as `spec`. You define the vocabulary. The default object behavior is that an empty spec returns `str(self)`, and a non-empty spec on an object without `__format__` raises `TypeError`, so define it the moment you want custom display codes.

### `classmethod` (alternative constructors) versus `staticmethod`

```python
import re

class Span:
    # ... (init etc. above) ...

    @classmethod
    def from_match(cls, m: "re.Match", label: str = "") -> "Span":
        # ALTERNATIVE CONSTRUCTOR — note cls(...), so subclasses build subclass instances
        return cls(m.group(), m.start(), m.end(), label)

    @classmethod
    def from_dict(cls, d: dict) -> "Span":
        return cls(d["text"], d["start"], d["end"], d.get("label", ""))

    @staticmethod
    def overlaps(a: "Span", b: "Span") -> bool:
        # STATIC — needs neither instance nor class; a plain function in disguise
        return a.start < b.end and b.start < a.end


m = re.search(r"\bBerlin\b", "I flew to Berlin today")
span = Span.from_match(m, "GPE")           # Span(text='Berlin', start=10, end=16, label='GPE')
```

`@classmethod` receives the class as `cls`. This is the Pythonic answer to Java static factories (`Span.of(...)`, `Span.fromMatch(...)`), and it is subclass-aware: `RefinedSpan.from_dict(d)` returns a `RefinedSpan`. `@staticmethod` receives nothing special; it is a function that happens to live in the class namespace. In practice you will write `@classmethod` often and `@staticmethod` rarely, because a module-level function is usually clearer.

### `__slots__`: trade flexibility for memory

```python
class Span:
    __slots__ = ("_text", "_start", "_end", "_label")
    # ...

s = Span("Berlin", 11, 17, "GPE")
s.__dict__        # AttributeError: no per-instance dict
s.confidence = 1  # AttributeError: 'Span' object has no attribute 'confidence'
```

Declaring `__slots__` tells Python that these are the only instance attributes. It drops the per-instance `__dict__` and stores fields in a compact C array. For 10M `Span` objects in an NLP pipeline that is the difference between about 1.6 GB and a few hundred MB. The cost is that there are no dynamic attributes, which is helpful here because it makes the object more record-like. Two things to watch: `__slots__` is not fully inherited, so redeclare it in subclasses or they regain a `__dict__`, and put `"__weakref__"` in the tuple if the object must support weak references.

---

## In practice: the `Span` value object in an NLP pipeline

A tokenizer or NER stage emits `Span` objects that flow through deduplication, set operations, grouping by label, and serialization. Every one of those steps leans on the protocols above. Assume `Span` is the full class assembled in *Core mechanics* (`__slots__`, properties, `_key`, `__repr__`/`__str__`, `__eq__`/`__hash__`, `__format__`, `from_match`/`from_dict`), plus two small additions:

```python
    __match_args__ = ("text", "start", "end", "label")   # enables structural pattern matching

    def as_dict(self) -> dict:                            # JSON-friendly export, mirrors from_dict
        return {"text": self.text, "start": self.start,
                "end": self.end, "label": self.label}
```

```python
import re
from collections import defaultdict

text = "Berlin and Berlin are in Berlin"
spans = [Span.from_match(m, "GPE") for m in re.finditer(r"\bBerlin\b", text)]

# 1. dedup by VALUE (different offsets => different spans) — needs __hash__ + __eq__
unique = set(spans)                        # 3 distinct spans (different offsets)

# 2. group by label — Span is a usable dict key
by_label: dict[str, list[Span]] = defaultdict(list)
for sp in spans:
    by_label[sp.label].append(sp)

# 3. friendly logging vs precise debugging
print(spans[0])                            # 'Berlin'@0:6 [GPE]      (__str__)
print(repr(spans[0]))                      # Span(text='Berlin', ...) (__repr__)
print(f"{spans[0]:label}")                 # GPE                      (__format__)

# 4. round-trip through JSON-friendly dicts; __eq__ makes the assertion meaningful
assert [Span.from_dict(sp.as_dict()) for sp in spans] == spans

# 5. structural pattern matching, thanks to __match_args__
match spans[0]:
    case Span(label="GPE", start=s, end=e):
        print(f"geo-political entity at {s}:{e}")
```

The deduplication in step 1 works only because `Span` honors the `__eq__`/`__hash__` contract. This is the failure mode a Java developer hits when they override `equals` but forget `hashCode`, except that Python would have made the object unhashable outright if you had skipped `__hash__`.

**Defensive copying.** `Span` is immutable, so sharing references is safe and copies are free; `copy.copy(span)` can return `span` itself. The danger appears when a value object holds a mutable field, such as a `list` of sub-spans or a `dict` of attributes. In that case `__init__` must copy it on the way in, and any accessor must hand back a copy or a read-only view, or callers can mutate the internals of your "immutable" object. This is the same aliasing bug as returning your internal `List` from a Java getter instead of `Collections.unmodifiableList(...)`.

```python
class Sentence:
    __slots__ = ("_spans",)
    def __init__(self, spans):
        self._spans = tuple(spans)         # copy + freeze on the way IN
    @property
    def spans(self) -> tuple:
        return self._spans                 # tuple is immutable -> safe to hand OUT, no copy needed
```

---

## Tiered notes

**Senior developer.** Build the key fields into one `_key()` tuple and route `__eq__`, `__hash__`, and ordering through it. One source of truth means you cannot forget a field in `hashCode`, the bug that haunts hand-written Java value objects. And always return `NotImplemented` rather than `False` from `__eq__` for foreign types; that is what makes mixed-type comparison and operator reflection work (ch. 16).

**Operations and platform.** `__slots__` is a useful lever in data-heavy services such as NLP token streams, ML feature rows, and event objects. Millions of small objects with `__dict__` will quietly dominate your pod's memory and trip OOMKilled before CPU is the issue. Measure with `tracemalloc` or `pympler`, then add `__slots__` to the hot value type. Also keep `__repr__` log-safe: do not dump a 4 KB document into the repr of a `Span`. Truncate large fields, because that repr ends up in every exception traceback and structured log.

**Architecture.** A hand-rolled value object is the right call when you need behavior a generated one cannot express, such as custom `__hash__`/`__eq__` semantics, validation invariants, a format mini-language, computed properties, or strict `__slots__` memory control. For the plain "carry four fields with value equality" case, `@dataclass(frozen=True, slots=True)` (ch. 13) generates all of this correctly and is what you should reach for first. Know the manual version so you recognize what the generator emits, and so you can override one piece without abandoning the rest.

**Applied to ML and LLM systems.** In a RAG pipeline, make your `Chunk` and `Embedding` value objects frozen and hashable so they drop straight into a `set` for deduplication and also serve as a key for an embedding cache. Both uses depend on the `__eq__`/`__hash__` contract above. `@dataclass(frozen=True, slots=True)` generates both for you. Pair it with a content-derived id (a sha256 over the fields) so the same chunk has the same identity across runs, processes, and a Redis cache:

```python
from dataclasses import dataclass
from functools import lru_cache
from hashlib import sha256

@dataclass(frozen=True, slots=True)            # frozen -> __hash__ generated; slots -> compact
class Chunk:
    doc_id: str
    text: str
    page: int = 0

    @property
    def id(self) -> str:                       # content-derived & stable across runs/processes
        return sha256(f"{self.doc_id}|{self.page}|{self.text}".encode()).hexdigest()[:16]

@lru_cache(maxsize=10_000)                      # the Chunk IS the cache key — no manual key string
def embed(chunk: Chunk) -> tuple[float, ...]:
    return (float(len(chunk.text)),)           # stand-in for a real model.embed() call

raw = ["RAG joins retrieval to generation.", "RAG joins retrieval to generation."]
chunks = {Chunk("doc-1", t, page=i) for i, t in enumerate(raw)}   # set dedup via __hash__/__eq__
embed(next(iter(chunks)))                       # second identical call is a free cache hit
```

The same property, value-identity on immutable content, is what lets you deduplicate retrieved chunks, memoize expensive embedding calls, and detect whether you have already indexed something, all without a single hand-written key string. Reach for `eq=False` or `unsafe_hash` only if id-based identity is wrong here.

---

## Senior reflexes

- When writing a class that represents a value, first ask whether it is `@dataclass(frozen=True, slots=True)` (ch. 13). Hand-roll only when you need custom dunder semantics.
- When you define `__eq__`, immediately ask whether the object is hashable. If it should live in a set or be a dict key, define `__hash__` in the same edit, or you have shipped a silent regression.
- Reach for `@classmethod from_x` for every alternative constructor (`from_dict`, `from_match`, `from_bytes`). It is the Pythonic static factory and it is subclass-correct.
- If a static method never touches `cls`, ask whether it should be a module-level function. It usually should.
- Hashable means frozen. The moment you make something hashable, treat its value fields as immutable: read-only properties, `__slots__`, and no setters.
- `__repr__` is for the next engineer reading a traceback. Make it reconstruct the constructor call, because that is what shows up in tracebacks.

---

## Anti-patterns and gotchas

- **`__eq__` without `__hash__`.** The signature trap. Python sets `__hash__ = None`, the object becomes unhashable, and it silently disappears from sets and dict keys. Always pair them.
- **`__hash__` and `__eq__` using different fields.** This breaks `a==b` implies `hash(a)==hash(b)`; equal objects land in different buckets and lookups miss. Route both through one `_key()` tuple.
- **Hashing a mutable object.** If a field can change after construction, `hash()` changes too and the object is lost in its own set. Hashable implies effectively immutable.
- **`return False` for unknown types in `__eq__`.** This kills operator reflection and breaks symmetry. Return `NotImplemented`.
- **Treating `_x` or `__x` as Java `private`.** Neither is enforced. `_x` means "please do not"; `__x` is name-mangled (`_Cls__x`) to avoid subclass collisions, not to hide, and it complicates debugging and serialization. Default to a single `_x`; reserve `__x` for real name clashes in inheritance.
- **Implementing only `__str__`.** No `__repr__` means a useless `[<__main__.Span object at 0x...>]` in lists, tracebacks, and the REPL. Implement `__repr__` first.
- **Adding `__slots__` everywhere out of habit.** It blocks dynamic attributes and `@cached_property`, and it is only partly inherited. Add it where you have many instances and have measured the win.
- **Returning your internal mutable field from a getter.** Aliasing breaks immutability. Copy on the way in and on the way out, or store an immutable type such as `tuple`.

---

## Practice

1. **Hashable `Token`.** Build a `Token(text, idx, pos_tag)` value object with `__slots__`, value `__eq__`/`__hash__` via a `_key()` tuple, an eval-able `__repr__`, a user-friendly `__str__`, and a `from_dict` classmethod. Then build a `set` of tokens from a duplicated sentence and assert the count matches distinct `(text, idx)` pairs. Verify that removing `__hash__` makes `set(tokens)` raise.

2. **Format mini-language for `Span`.** Extend `Span.__format__` to support `"iob"` (emit `B-LABEL`/`I-LABEL`/`O` given a flag for whether the span starts an entity) and `"json"` (emit `json.dumps(self.as_dict())`). Make `f"{span:iob}"` and `f"{span:json}"` work, and raise `ValueError` on an unknown spec. Confirm an empty spec still falls back to `__str__`.

3. **Memory measurement.** Create 5,000,000 `Span` instances with and without `__slots__` (two class variants) and measure RSS with `tracemalloc` or by reading `/proc/self/status`. Report the savings ratio, then argue in two sentences whether the `__slots__` constraint (no dynamic attributes) is acceptable for your pipeline, which is the build-versus-buy call ch. 13 makes for you automatically.

---

Next: [13. Data Classes, Named Tuples and Pydantic](13-dataclasses-pydantic.md)
