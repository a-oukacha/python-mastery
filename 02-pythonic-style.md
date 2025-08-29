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

