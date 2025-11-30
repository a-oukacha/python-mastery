# 02. Pythonic Style and Idioms

Being "Pythonic" is a contract with every other Python engineer who will read your code. Python
optimizes for the reader, prefers exceptions over guard checks, and treats emptiness, iteration, and
unpacking as first-class operations. Writing Java with Python syntax compiles and runs, but it marks
you in review as someone who has not yet made the shift.

## The idea

Java rewards defensive, explicit, ceremony-heavy code: declare the type, check the null, guard the
bound, throw on the exceptional case. Python rewards terse, expressive, reader-first code that leans
on the language's strong conventions. The community ships its design philosophy as runnable code:
`import this` prints the Zen of Python, including "Readability counts", "Flat is better than nested",
"Special cases aren't special enough to break the rules", and "Errors should never pass silently."

These are not merely aphorisms; they are the rationale behind the idioms in this chapter. EAFP,
truthiness, comprehensions, unpacking, and direct iteration all follow from "readability counts" and
"there should be one obvious way to do it." Once you learn the idioms, you can predict the code you
have not yet read.

```python
>>> import this   # prints the 19 aphorisms; run it once, then re-read it after this chapter
The Zen of Python, by Tim Peters
Beautiful is better than ugly.
Explicit is better than implicit.
...
```

---

## From Java

| Java reflex | Pythonic idiom | Why it changes |
|---|---|---|
| `camelCase`, `PascalCase` types | `snake_case` funcs/vars, `PascalCase` classes, `UPPER_SNAKE` consts | PEP 8 is enforced socially; linters fail CI on violations |
| `private` keyword | `_name` (convention), `__name` (name-mangling) | no enforced privacy; a leading `_` signals "do not touch" |
| `if (x != null && !x.isEmpty())` | `if x:` | empty collections, `None`, `0`, and `""` are falsy, so one check covers them |
| `if (map.containsKey(k)) v = map.get(k);` (LBYL) | `try: v = d[k] except KeyError: ...` (EAFP) | exceptions are cheap and idiomatic, not reserved for the exceptional |
| `for (int i=0; i<xs.size(); i++)` | `for x in xs:` | you iterate the object, not an index |
| `for (int i...) { ...xs.get(i)... }` | `for i, x in enumerate(xs):` | index and value, no manual counter |
| `stream().map(f).filter(p).collect(toList())` | `[f(x) for x in xs if p(x)]` | comprehensions are the built-in stream |
| `String.format("%s=%d", k, v)` | `f"{k}={v}"` | f-strings interpolate inline, evaluated at runtime |
| `int tmp = a; a = b; b = tmp;` | `a, b = b, a` | tuple packing and unpacking swaps in one line |
| `==` vs `.equals()` | `==` (value) vs `is` (identity), the mirror image of Java | see [ch07](07-references-mutability-gc.md) |

**Where it breaks.** The most expensive Java reflex to unlearn is exception aversion. In Java,
throwing is a code smell on the hot path: you check first (`containsKey`, `!= null`, bounds), because
exceptions are expensive and reserved for the exceptional. In Python the culture is inverted. You
attempt the operation and catch the failure, an approach known as EAFP ("easier to ask forgiveness
than permission"). The Java way, LBYL ("look before you leap"), is not merely unidiomatic in Python;
it is often buggier, because the check and the use are two separate operations with a race window
between them. The second-most expensive reflex is `if x != null && x.size() > 0`. In Python that is
noise; `if x:` is the idiom, and writing the long form signals that you do not yet trust truthiness.

---

## Core mechanics

### EAFP versus LBYL: attempt, do not interrogate

```python
config = {"timeout": 30, "retries": 3}

# LBYL (Java instinct): look before you leap — two operations, a race window between them
if "timeout" in config:          # the "look"
    timeout = config["timeout"]  # the "leap" — config could change between them in threaded code
else:
    timeout = 10

# EAFP (Pythonic): attempt, catch the specific failure
try:
    timeout = config["timeout"]
except KeyError:
    timeout = 10

# Idiomatic shortcut for *this* exact case — dict.get with a default:
timeout = config.get("timeout", 10)
```

EAFP is most useful when looking first is awkward or impossible, as with duck typing, file I/O, and
parsing:

```python
def parse_port(raw: str | int) -> int:
    """Accept anything int-ish. Don't type-check up front — just try to coerce."""
    try:
        return int(raw)                       # works for "8080", 8080, "  80 "
    except (ValueError, TypeError):
        raise ValueError(f"not a port: {raw!r}") from None  # 'from None' hides the noisy chain

>>> parse_port("8080"), parse_port(80)
(8080, 80)
```

**Catch narrow, not `except Exception:`.** The Zen says "Errors should never pass silently." A bare
`except:` swallows `KeyboardInterrupt` and genuine bugs alike. Name the exception you expect.

### Truthiness: emptiness is falsy

```python
items: list[str] = []

if not items:           # ✅ Pythonic: empty list is falsy
    print("nothing to process")

if len(items) == 0:     # ❌ noise — works, but reviewers will flag it
    ...

# Falsy values: None, False, 0, 0.0, "", [], {}, set(), and any __len__()==0 / __bool__()==False
for sentinel in (None, 0, "", [], {}, set()):
    assert not sentinel

# ⚠️ The one trap: distinguishing "absent" from "empty/zero". Use 'is None' explicitly.
def page(limit: int | None):
    if limit is None:   # ✅ caller passed nothing
        limit = 100
    if not limit:       # ❌ BUG: limit=0 ("return none") would be silently overwritten to 100
        limit = 100
```

### Comprehensions: the built-in Stream API

```python
nums = [1, 2, 3, 4, 5, 6]

squares      = [n * n for n in nums]              # list  — .map
evens        = [n for n in nums if n % 2 == 0]    # list  — .filter
square_by_n  = {n: n * n for n in nums}           # dict comprehension
distinct_mod = {n % 3 for n in nums}              # set comprehension
lazy_squares = (n * n for n in nums)              # GENERATOR — lazy stream, ch17
```

Comprehensions read left-to-right as a sentence: "square n, for each n in nums, if n is even." The
generator form `(...)` is the lazy `Stream` equivalent; it never materializes the full list, so it is
what you reach for over large or infinite sources (ch17). As a rule of thumb, if a comprehension needs
a second `for`, an `if`, and a transform, it has exceeded the readability budget, so write a loop.

### Unpacking, swapping, and the star

```python
lat, lon = (40.7, -74.0)              # tuple unpacking
a, b = b, a                           # swap — no temp variable
first, *rest = [1, 2, 3, 4]           # → first=1, rest=[2, 3, 4]; star captures the remainder
head, *_, tail = [1, 2, 3, 4, 5]      # → head=1, tail=5; '_' = "don't care about the middle"

# Unpacking in a loop (e.g. dict.items()) — no .getKey()/.getValue() ceremony
for code, rate in {"eur": 1.0, "usd": 1.08}.items():
    print(f"{code.upper()}: {rate}")
```

### Direct iteration, enumerate, and zip

```python
names = ["alice", "bob", "carol"]

for name in names:                    # ✅ iterate the collection itself
    print(name)

for i, name in enumerate(names, start=1):   # index + value; start at 1 for human-facing output
    print(f"{i}. {name}")

scores = [90, 85, 88]
for name, score in zip(names, scores):      # parallel iteration — no shared index
    print(f"{name}: {score}")

# zip stops at the shortest; use strict=True (3.10+) to assert equal lengths
for n, s in zip(names, scores, strict=True):
    ...
```

### f-strings: interpolation, formatting, and debugging

```python
name, ratio = "gpt", 0.8473
f"{name} hit {ratio:.1%}"     # → 'gpt hit 84.7%'   (format spec after the colon)
f"{name!r}"                   # → "'gpt'"           (!r = repr, !s = str, !a = ascii)
f"{ratio=}"                   # → 'ratio=0.8473'    (self-documenting — great for logs/debug)
f"{1234567:_}"               # → '1_234_567'        (thousands separator)
```

### `is` versus `==` (teaser)

```python
[1, 2] == [1, 2]    # True  — same *value*   (Java's .equals)
[1, 2] is [1, 2]    # False — different *objects* (Java's ==)
x is None           # ✅ identity check for singletons None/True/False — never '== None'
```

`==` is value equality and `is` is identity. The full treatment, including the small-int and
interned-string surprises, is in [ch07](07-references-mutability-gc.md).

---

## In practice

Consider an NLP token-cleaning step: lowercase the text, strip punctuation, drop stopwords and empty
strings, and dedupe while preserving order. The Java-transliterated version comes first, then the
Pythonic one.

```python
# ❌ Java-in-Python: index loops, LBYL guards, manual accumulator, strict booleans
import re

STOPWORDS = {"the", "a", "an", "of", "to", "is"}

def clean_tokens_javaish(text):
    if text == None or len(text) == 0:          # LBYL + strict empty check
        return []
    raw = text.split(" ")
    result = []
    seen = {}                                    # dict-as-set, the Java HashMap reflex
    for i in range(len(raw)):                     # index loop over a list we never index by hand
        token = raw[i].lower()
        token = re.sub(r"[^a-z0-9]", "", token)
        if len(token) == 0:                       # empty after stripping
            continue
        if STOPWORDS.__contains__(token):         # method call instead of 'in'
            continue
        if seen.get(token) == None:               # '== None' + dict-as-set
            seen[token] = True
            result.append(token)
    return result
```

```python
# ✅ Pythonic: truthiness, 'in', direct iteration, dict.fromkeys for order-preserving dedupe
import re

STOPWORDS = frozenset({"the", "a", "an", "of", "to", "is"})
_NON_ALNUM = re.compile(r"[^a-z0-9]")

def clean_tokens(text: str | None) -> list[str]:
    if not text:                                  # None OR "" — one falsy check
        return []
    cleaned = (
        _NON_ALNUM.sub("", tok.lower())           # normalize each token
        for tok in text.split()                   # split() with no args splits on any whitespace
    )
    kept = (tok for tok in cleaned if tok and tok not in STOPWORDS)  # drop empties + stopwords, lazily
    return list(dict.fromkeys(kept))              # dedupe, insertion-order preserved (3.7+)

>>> clean_tokens("The the QUICK brown!! fox, the FOX of speed")
['quick', 'brown', 'fox', 'speed']
>>> clean_tokens(None), clean_tokens("")
([], [])
```

The Pythonic version is shorter, reads as a pipeline (normalize, filter, dedupe), and keeps the two
generator stages lazy until `list()` forces them, so on a streamed corpus you could yield straight to
the next stage (ch17) without ever building the intermediate lists. `dict.fromkeys` is the canonical
order-preserving dedupe idiom. A Java developer reaches for `LinkedHashSet`; in Python the dict is
itself an insertion-ordered set of keys.

**Senior developer.** Compile regexes once at module load (`re.compile`), not inside the function. The
`re` module caches internally, but an explicit module-level pattern documents intent and avoids the
cache lookup on every call, which matters on a per-token hot loop.

---

## Tiered notes

**Senior developer.** The comprehension is the highest-leverage idiom to internalize, but it has a
ceiling. A comprehension should fit on one or two lines and read as one thought. The moment you want a
nested `for` plus a condition plus a non-trivial transform, or you reach for a walrus `:=` to avoid
recomputation, write the explicit loop. Readability counts more than fitting the logic on one line.
See [ch04](04-sequences.md) for comprehensions over real sequences.

**Operations and platform.** Make style mechanical rather than a review argument. Ruff (Rust-based,
the 2026 standard) replaces flake8, isort, and most of pylint and runs in milliseconds: `ruff check`
and `ruff format` in pre-commit and in CI. It enforces PEP 8 and flags bare `except:`, `== None`,
`len(x) == 0`, and unused imports automatically. This is your `checkstyle` plus `spotless`, but fast
enough that nobody disables it. Pin the version so CI and laptops agree.

**Architecture.** Python's privacy is a convention, not a compiler guarantee; `_internal` and
`__mangled` signal intent but do not enforce it. This shifts API-boundary discipline from the language
to you: your module's public surface is the set of names without a leading underscore, documented and
honored by social contract (and `__all__`). For shared libraries, treat that boundary as seriously as
a Java `module-info.java`, because nothing else will. PEP 8's consistency mandate matters more in
Python than in Java precisely because less is enforced: convention is the load-bearing structure.

**Applied to ML and LLM systems.** Wiring an LLM call is where these idioms compound. A chat
`messages` list is a comprehension over your turn history; empty turns drop out by truthiness; and the
model's reply is the textbook EAFP case: attempt `json.loads`, catch the failure, and do not
pre-validate the string. The Java reflex of building the list with a loop, null-checking each turn,
and regex-sniffing the JSON before parsing reads as noise here.

```python
import json

history = [("user", "Refactor this"), ("assistant", ""), ("user", "  ")]  # blanks creep in from UIs

# messages list = comprehension over history; truthiness drops empty/whitespace turns
messages = [
    {"role": role, "content": text.strip()}
    for role, text in history
    if text.strip()                                   # falsy "" and "   " filtered out
]

reply = '```json\n{"action": "refactor", "files": 3}\n```'  # models love fencing their JSON
core = reply.strip().removeprefix("```json").removesuffix("```").strip()  # 3.9+ removeprefix/suffix

try:                                                  # EAFP: just parse it; don't LBYL-sniff the text
    parsed = json.loads(core)
except json.JSONDecodeError:
    parsed = {"action": "raw", "text": reply}         # graceful fallback, not a crash

>>> [m["role"] for m in messages], parsed["action"]
(['user', 'user'], 'refactor')
```

---

## Senior reflexes

- When reaching to check `if x != null && !x.isEmpty()`, write `if x:`. If you specifically need to
  separate absent from empty, that is when `is None` earns its place.
- When about to write a `for i in range(len(xs))` loop, stop. You want `for x in xs`, or
  `enumerate(xs)` if you genuinely need the index, or `zip(xs, ys)` for parallel iteration.
- For two collections walked by a shared index, use `zip` rather than parallel indexing.
- When building a list with `result = []; for ...: result.append(...)`, first ask whether it is a
  comprehension. If the body is one transform plus an optional filter, it is.
- When pre-checking before a dict or attribute access, try the access and catch the `KeyError` or
  `AttributeError`, or use `dict.get(k, default)` or `getattr(o, name, default)`.
- When about to concatenate in `String.format` style, use an f-string. Reach for `{x=}` in log and
  debug lines.
- When swapping or returning two values, use tuple unpacking (`a, b = b, a`; `return lat, lon`) with
  no temporary.

---

## Anti-patterns and gotchas

- **`== None` instead of `is None`.** `None` is a singleton, so identity is the correct and faster
  check, and `==` can be overridden to lie. Ruff flags this. Always use `is None` and `is not None`.
- **`len(seq) == 0` or `len(seq) > 0`.** Use truthiness: `if not seq:` or `if seq:`. The verbose form
  reads as a lack of trust in the language.
- **Truthiness on values where `0` or `""` is valid data.** `if not count:` treats a legitimate
  `count == 0` as missing. When zero or empty is a real value, check `is None` explicitly. This is the
  one place the truthiness reflex causes problems.
- **LBYL with a race window.** In `if os.path.exists(p): open(p)`, the file can vanish between the two
  calls (TOCTOU). The EAFP form, `try: open(p) except FileNotFoundError:`, is both Pythonic and
  correct.
- **Bare `except:` or `except Exception:` to be safe.** This swallows `KeyboardInterrupt`,
  `SystemExit`, and the bug you needed to see. Catch the specific exception; errors should never pass
  silently.
- **`for i in range(len(xs)):` then `xs[i]`.** This is the C/Java index loop. Iterate the object
  directly, and use `enumerate` only when you truly need `i`.
- **camelCase function names or one-class-per-file ceremony.** PEP 8 uses `snake_case` for functions
  and variables, and modules group related code; do not transliterate Java packaging conventions.
- **Over-stuffed comprehensions.** A triple-nested comprehension that needs a comment is worse than a
  plain loop. Flat is better than nested, and readability counts.

---

## Practice

1. **Refactor the Java transliteration.** Take `clean_tokens_javaish` above and, without looking at
   the Pythonic version, rewrite it using truthiness, `in`, direct iteration, a generator pipeline,
   and `dict.fromkeys` for dedupe. Diff against the provided solution and note every Java reflex you
   reproduced. (NLP pipeline)

2. **EAFP a config loader.** Write `get_setting(cfg: dict, *keys, default)` that walks a nested dict
   (`get_setting(cfg, "db", "pool", "size", default=10)`) using EAFP: attempt the chained lookups,
   catch `KeyError` and `TypeError`, and return `default`. Then write the LBYL version with `in`-checks
   at each level and argue which one you would ship. (Microservice)

3. **Comprehension versus Stream translation.** Given `tokens: list[str]` and
   `embeddings: list[list[float]]`, produce `{token: vector}` for every non-stopword token, using a
   dict comprehension with `zip(tokens, embeddings, strict=True)`. Then write the lazy generator
   variant that yields `(token, vector)` pairs without building the dict, and explain when you would
   prefer it on a large corpus. (NLP / ML pipeline, see ch17)

Next: [03. The Data Model and Dunder Methods](03-data-model.md)
