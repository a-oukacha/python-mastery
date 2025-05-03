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
