# 22. Dynamic Attributes, Properties and Descriptors

In Java, an attribute is a contract you commit to up front: a `private` field with a getter and setter, permanently. In Python you start with a public attribute and the option to intercept it later, invisibly, when the need arises. `@property` lets `obj.weight` run code without changing the call site; descriptors are the reusable, declarative machinery behind `@property`, and behind methods, `classmethod`, and every ORM or Pydantic field. This is the Uniform Access Principle: callers cannot tell a stored value from a computed one, so you do not pay the cost of a getter until the day you need behavior.

## The idea

Three mechanisms share one principle. `@property` provides computed or validated attributes behind plain attribute syntax; dynamic `__getattr__` and `__setattr__` provide whole-object interception for proxies and lazy loading; and the descriptor protocol is the reusable engine beneath both, the same machinery that powers methods, `classmethod`, and every ORM or Pydantic field. Reach for the simplest one that solves the problem, and do not write a Java-style getter/setter pair out of habit.

## From Java

| Java / Spring | Python | Where it breaks |
|---|---|---|
| `private double weight; getWeight()/setWeight()` for every field | `self.weight = weight`, a plain public attribute | In Python the public attribute is the default; getters and setters are a code smell, not a convention |
| Add validation, then change callers from `o.weight` to `o.getWeight()` | Add `@property`; the call site `o.weight` is unchanged | Java's encapsulation is preemptive (you pay always); Python's is retrofittable (you pay never, then once) |
| Lombok `@Getter/@Setter` to remove boilerplate | `@property` and descriptors generate the behavior | Lombok is compile-time codegen; descriptors are runtime objects you can subclass and reuse |
| JPA proxies, field interception via bytecode weaving | `__getattr__` and descriptor `__get__` intercept in pure Python | No agent, no weaving; interception is a first-class language feature |
| Bean field is data; behavior lives in services | A `@property` is behavior presented as data | Logic hides behind attribute syntax, convenient ergonomically, surprising in a debugger |
| Reflection (`Field.get`, `BeanInfo`) for frameworks | Descriptors with `__set_name__` are the framework hook | Frameworks declare fields as class attributes that self-install; no reflection scan needed |

Where the Java analogy misleads: a Java engineer's reflex is to wrap every field in a getter and setter for future-proofing. In Python that is not idiomatic. It adds noise, breaks the ergonomics of `obj.x = 1`, and signals distrust of the language. The correct approach is to expose the attribute and reach for `@property` only when you need validation, computation, or laziness. The public API does not change when you do.

---

## Core mechanics

### 1. `@property`: behavior behind attribute syntax

```python
class LineItem:
    def __init__(self, description: str, weight: float, price: float):
        self.description = description
        self.weight = weight      # already goes through the setter below
        self.price = price

    @property                     # marks the getter
    def weight(self) -> float:
        return self.__weight      # stored in a "private" name-mangled slot

    @weight.setter                # the matching setter
    def weight(self, value: float) -> None:
        if value <= 0:
            raise ValueError("weight must be > 0")
        self.__weight = value

raisins = LineItem("Golden raisins", 10, 6.95)
print(raisins.weight)             # 10  — reads like a field, runs the getter
# LineItem("walnuts", 0, 10.0)    # ValueError: weight must be > 0
```

The call site never changed: `obj.weight` and `obj.weight = v` look exactly as they did when `weight` was a plain attribute. A property is a class attribute whose instances delegate access to your methods.

### 2. Computed (read-only) property: the uniform access benefit

```python
class LineItem:
    def __init__(self, description, weight, price):
        self.description = description
        self.weight = weight
        self.price = price

    @property
    def subtotal(self) -> float:        # looks like a stored field; it's computed
        return self.weight * self.price

raisins = LineItem("Golden raisins", 10, 6.95)
print(raisins.subtotal)                  # 69.5 — no parens, no getSubtotal()
```

Callers cannot tell that `subtotal` is computed. If you later cache or store it, they still do not have to change. That is the principle Java cannot provide without committing to a method up front.

### 3. Dynamic attribute access: `__getattr__` and `__setattr__`

`__getattr__` is the fallback: Python calls it only when normal lookup fails. It suits proxies and lazy loading:

```python
class FrozenJSON:
    """Read-only façade that turns nested dict/list JSON into attribute access."""
