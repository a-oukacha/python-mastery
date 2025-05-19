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
