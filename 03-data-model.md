# 03. The Python Data Model and Dunder Methods

In Java you implement interfaces to plug into the language, such as `Iterable`, `Comparable`, and
`Collection`. In Python there is no interface to declare. The language is a framework, and you
implement against it by writing special methods (the "dunder" methods) with reserved names. Define
`__len__` and `len(x)` works. Define `__getitem__` and `for`, `in`, slicing, and `random.choice` all
start working without further code. You do not call these methods; the interpreter does.

## The idea

The Python data model is the specification of how your objects hook into the language's syntax and
built-ins. Every piece of special syntax, including `len(x)`, `x[i]`, `for y in x`, `a == b`, `if x:`,
`repr(x)`, and `x in coll`, is sugar that dispatches to a method with a reserved double-underscore
name (`__len__`, `__getitem__`, `__iter__`, `__eq__`, `__bool__`, `__repr__`, `__contains__`). These
are the dunder (double-underscore) methods, also called special methods.

The contract runs in the opposite direction from a normal API. You do not invoke `obj.__len__()`; you
write `len(obj)` and the interpreter invokes the dunder for you. Implementing the right dunders makes
your object behave like a built-in, indistinguishable from a native list or dict to the rest of the
language and the entire standard library. This is Python's approach to polymorphism, and it is
structural rather than nominal: behavior comes from the methods you define, not from a type you
declare.

---

## From Java

| Java | Python | Note |
|---|---|---|
| `obj.size()` / `arr.length` | `len(obj)` via `__len__` | one universal spelling, not per-class names |
| `list.get(i)` | `obj[i]` via `__getitem__` | indexing is operator sugar |
| `implements Iterable` + `iterator()` | `__iter__` (or just `__getitem__`) | no `implements`; define the method |
| `implements Comparable` / `equals()` | `__eq__`, `__lt__`, and so on | operators map to dunders |
| `toString()` | `__str__` and `__repr__` | two distinct jobs (see below) |
| `obj != null && !obj.isEmpty()` | `if obj:` via `__bool__`/`__len__` | truthiness is a protocol |
| `collection.contains(x)` | `x in obj` via `__contains__` | falls back to iteration if absent |
| interface = compile-time contract | protocol = runtime behavior | duck typing, ch. 14 |

**Where it breaks.** In Java the compiler enforces the contract: forget to implement `Iterable` and
`for (x : obj)` will not compile. In Python there is no declaration to forget and no compiler to catch
it. You wire your class into `for` by defining `__iter__`, and if you misspell it `__itter__`, nothing
complains at definition time; iteration simply fails at runtime with `TypeError: not iterable`. The
other side of this is the benefit: there is nothing to `implements`. Any class that happens to have
`__len__` is sized; any class with `__getitem__` is indexable. You opt into language features one
method at a time, and you can do it to classes you did not design (ch. 12, 14).

---

## Core mechanics

Start with the canonical Fluent Python example, adapted here so that a deck of cards becomes a message
log. With two methods, the object behaves like a sequence.

```python
import collections

Message = collections.namedtuple("Message", ["role", "content"])

class MessageLog:
    """A conversation as a sequence of chat messages."""

    def __init__(self, messages=None):
        self._messages = list(messages or [])

    def __len__(self):                      # powers len(log)
        return len(self._messages)

    def __getitem__(self, position):        # powers log[i], slicing, iteration, `in`, reversed...
        return self._messages[position]
```

That is the entire class, and look what the data model gives you back:

```python
log = MessageLog([
    Message("system", "You are a helpful assistant."),
    Message("user", "What is the capital of France?"),
    Message("assistant", "Paris."),
    Message("user", "And of Japan?"),
])

len(log)            # 4              -> __len__
log[0]              # Message(role='system', content='You are a helpful assistant.')
log[-1]             # Message(role='user', content='And of Japan?')   -> negative indexing, free
log[1:3]            # [Message(role='user', ...), Message(role='assistant', ...)]  -> slicing, free

for msg in log:                     # iteration works via __getitem__ (interpreter calls it 0,1,2…)
    print(msg.role)

from random import choice
choice(log)         # a random Message -> stdlib works on YOUR type, zero extra code
```

`for` works even though we never wrote `__iter__`: when an object has no `__iter__`, the interpreter
falls back to calling `__getitem__` with `0, 1, 2, ...` until `IndexError`. Slicing works because
`self._messages[position]` receives a `slice` object and the underlying list handles it. This is
composition combined with the data model: delegate to a `list` and inherit a sequence's entire
behavior.

### `__repr__` versus `__str__` (the two faces of `toString`)

Java has one `toString`. Python splits the job in two, and getting this right distinguishes
experienced developers.

```python
class MessageLog:
    def __init__(self, messages=None, model="claude-opus-4"):
        self._messages = list(messages or [])
        self.model = model

    def __len__(self):
        return len(self._messages)

    def __getitem__(self, position):
        return self._messages[position]

    def __repr__(self):
        # For developers/debuggers/logs. Unambiguous; ideally looks like source code.
        return f"MessageLog({self._messages!r}, model={self.model!r})"

    def __str__(self):
        # For end users / display. Readable, lossy is fine.
        return f"<{len(self)} messages on {self.model}>"
```

```python
log = MessageLog([Message("user", "hi")])
repr(log)           # "MessageLog([Message(role='user', content='hi')], model='claude-opus-4')"
str(log)            # '<1 messages on claude-opus-4>'
log                 # in the REPL/debugger -> __repr__ is shown
print(log)          # -> __str__ is used (falls back to __repr__ if __str__ absent)
```

As a rule of thumb, `__repr__` is for the developer and `__str__` is for the end user. The `!r`
conversion inside the f-string calls `repr()` on each field, so `'hi'` shows with quotes, preserving
the distinction between a string and a number. If you implement only one, implement `__repr__`, since
`__str__` falls back to it, and an object with no `__repr__` prints the unhelpful `<MessageLog object
at 0x10e1f0>`.

### `__eq__`, `__bool__`, and `__contains__`

```python
class MessageLog:
    def __init__(self, messages=None):
        self._messages = list(messages or [])

    def __len__(self):
        return len(self._messages)

    def __getitem__(self, position):
        return self._messages[position]

    def __eq__(self, other):                # powers ==
        if not isinstance(other, MessageLog):
            return NotImplemented           # let the OTHER operand try; don't return False
        return self._messages == other._messages

    def __bool__(self):                     # powers `if log:` ; default would be "always True"
        return len(self._messages) > 0      # could just rely on __len__ — see below

    def __contains__(self, role):           # powers `role in log` ; optional optimization
        return any(m.role == role for m in self._messages)
```

```python
a = MessageLog([Message("user", "hi")])
b = MessageLog([Message("user", "hi")])
a == b              # True  -> __eq__ (default identity-based == would be False)

if a:               # True  -> __bool__ (or __len__ != 0 if __bool__ absent)
    ...
bool(MessageLog())  # False -> empty

"user" in a         # True  -> __contains__ (without it, `in` scans via __iter__/__getitem__)
```

Truthiness is a protocol with a fallback chain: `bool(x)` tries `__bool__`; if that is absent it tries
`__len__` (where zero becomes `False`); if both are absent, every instance is truthy. So for a
collection you often do not write `__bool__` at all, because `__len__` already makes empty logs falsy,
which is the Pythonic default. Return `NotImplemented` (not `False`, and not raising) from `__eq__`
for unknown types so Python can try the reflected operation. This is a common Java-developer trap,
covered fully in ch. 12.

---

## In practice

Consider a `Conversation` type for an LLM gateway. It is the object you pass around the service, and
because it speaks the data model, every Python developer and the standard library already know how to
use it.

```python
from __future__ import annotations
import collections, json

Message = collections.namedtuple("Message", ["role", "content"])

class Conversation:
    """A growing chat transcript that behaves like a native sequence of Messages."""

    def __init__(self, system: str | None = None, *, model: str = "claude-opus-4"):
        self.model = model
        self._messages: list[Message] = []
        if system:
            self._messages.append(Message("system", system))

    # --- mutation (domain API, not part of the data model) ---
    def add(self, role: str, content: str) -> None:
        self._messages.append(Message(role, content))

    # --- the data model: this is what makes it "just work" ---
    def __len__(self) -> int:
        return len(self._messages)

    def __getitem__(self, i):                      # indexing + slicing + iteration + reversed
        return self._messages[i]

    def __contains__(self, role: str) -> bool:     # `"system" in convo`
        return any(m.role == role for m in self._messages)

    def __repr__(self) -> str:
        return f"Conversation(model={self.model!r}, turns={len(self)})"

    def __str__(self) -> str:
        return "\n".join(f"{m.role:>9}: {m.content}" for m in self._messages)

    # --- integration helpers built ON TOP of the protocol ---
