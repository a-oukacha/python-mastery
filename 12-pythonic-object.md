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

