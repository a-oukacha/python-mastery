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
    def __init__(self, mapping: dict):
        self.__data = dict(mapping)

    def __getattr__(self, name: str):          # only fires on a MISS
        try:
            return getattr(self.__data, name)  # delegate dict methods (keys, items...)
        except AttributeError:
            value = self.__data[name]
            return FrozenJSON.build(value)     # wrap nested structures on the fly

    @classmethod
    def build(cls, obj):
        if isinstance(obj, dict):
            return cls(obj)
        if isinstance(obj, list):
            return [cls.build(item) for item in obj]
        return obj

cfg = FrozenJSON({"db": {"host": "pg", "port": 5432}, "tags": ["a", "b"]})
print(cfg.db.host)        # 'pg' — db is wrapped lazily on access
print(cfg.tags[1])        # 'b'
```

Note the difference between `__getattr__` and `__getattribute__`. `__getattribute__` runs on every access, which makes infinite recursion easy, so it is rarely overridden. `__getattr__` runs only after a miss. Prefer `__getattr__`.

When you implement `__getattr__`, you usually need `__setattr__` as well, or you get inconsistent objects where reads are dynamic and writes leak through:

```python
class Config:
    def __init__(self, data):
        self.__dict__["_data"] = data           # bypass our own __setattr__ in __init__

    def __getattr__(self, name):                # read miss → look in _data
        try:
            return self._data[name]
        except KeyError:
            raise AttributeError(name)

    def __setattr__(self, name, value):         # intercept ALL writes
        raise AttributeError("Config is read-only")
```

### 4. The descriptor protocol: the engine under `@property`

A descriptor is a class implementing any of `__get__`, `__set__`, or `__delete__`. Instances of it live as class attributes of the managed class and intercept access to a namesake instance attribute. `__set_name__` (Python 3.6+) captures the attribute name automatically, with no factory and no explicit string.

```python
class Quantity:
    """A reusable, validating descriptor: a number greater than zero."""

    def __set_name__(self, owner, name):        # called once, at class-creation time
        self.storage_name = name                # e.g. 'weight' or 'price'

    def __set__(self, instance, value):         # obj.weight = v  →  here
        if value <= 0:
            raise ValueError(f"{self.storage_name} must be > 0")
        instance.__dict__[self.storage_name] = value   # store on the INSTANCE

    def __get__(self, instance, owner):         # obj.weight  →  here
        if instance is None:
            return self                         # access via class → return descriptor
        return instance.__dict__[self.storage_name]


class LineItem:
    weight = Quantity()       # descriptor instances are CLASS attributes
    price = Quantity()        # __set_name__ gives each its own storage_name

    def __init__(self, description, weight, price):
        self.description = description
        self.weight = weight  # → Quantity.__set__
        self.price = price

item = LineItem("walnuts", 10, 5.0)
print(item.weight)            # 10 → Quantity.__get__
# LineItem("bad", -1, 5.0)    # ValueError: weight must be > 0
```

An important detail: state lives in `instance.__dict__`, not on the descriptor. There are only two `Quantity` instances (`LineItem.weight` and `LineItem.price`), shared by all `LineItem` objects, so storing per-instance state on the descriptor would make every object overwrite every other.

### 5. Reusable validators via a `Validated` base (the ORM and Pydantic pattern)

This is how Django, SQLAlchemy, and Pydantic fields work: a base descriptor handles storage, and subclasses supply only the validation rule (the Template Method pattern):

```python
import abc

class Validated(abc.ABC):
    def __set_name__(self, owner, name):
        self.storage_name = name

    def __set__(self, instance, value):
        value = self.validate(self.storage_name, value)   # self-delegate
        instance.__dict__[self.storage_name] = value

    def __get__(self, instance, owner):
        if instance is None:
            return self
        return instance.__dict__[self.storage_name]

    @abc.abstractmethod
    def validate(self, name, value):
        """Return a validated/normalized value, or raise ValueError."""


class Quantity(Validated):
    def validate(self, name, value):
        if value <= 0:
            raise ValueError(f"{name} must be > 0")
        return value


class NonBlank(Validated):
    def validate(self, name, value):
        value = value.strip()              # normalize while we're here
        if not value:
            raise ValueError(f"{name} cannot be blank")
        return value


class LineItem:
    description = NonBlank()
    weight = Quantity()
    price = Quantity()

    def __init__(self, description, weight, price):
        self.description = description
        self.weight = weight
        self.price = price
```

Three declarative field types, with validation centralized and no boilerplate per field. That is the appeal, and the reason Pydantic and ORM models read like data classes (ch. 13).

### 6. Data versus non-data descriptors: lookup precedence

A single rule explains attribute lookup:

| Kind | Defines | Precedence vs instance `__dict__` | Examples |
|---|---|---|---|
| Data (overriding) | `__set__` (and/or `__delete__`) | Wins; shadows instance dict | `property`, `Quantity`, ORM/Django fields |
| Non-data (non-overriding) | only `__get__` | Loses; instance dict shadows it | methods, `classmethod`, `functools.cached_property` |

```python
class Over:
    def __get__(self, i, o): return "descriptor"
    def __set__(self, i, v): pass            # has __set__ → DATA descriptor

class NonOver:
    def __get__(self, i, o): return "descriptor"   # only __get__ → NON-DATA

class M:
    over = Over()
    non_over = NonOver()

m = M()
m.__dict__["over"] = "instance"      # try to shadow
m.__dict__["non_over"] = "instance"
print(m.over)        # 'descriptor' — data descriptor wins over instance dict
print(m.non_over)    # 'instance'   — non-data loses to instance dict
```

This is why methods can be overridden by an instance attribute but a `@property` cannot, and why `cached_property` works: it is a non-data descriptor that computes once, after which the result lands in `__dict__` and shadows it on every subsequent access.

---

## In practice

A microservice domain model for an order-management service uses reusable validators as descriptors alongside a computed `@property`, mirroring how the persistence layer (the ORM) would intercept the same fields.

```python
import abc

class Validated(abc.ABC):
    def __set_name__(self, owner, name): self.storage_name = name
    def __set__(self, instance, value):
        instance.__dict__[self.storage_name] = self.validate(self.storage_name, value)
    def __get__(self, instance, owner):
        return self if instance is None else instance.__dict__[self.storage_name]
    @abc.abstractmethod
    def validate(self, name, value): ...

class NonBlank(Validated):
    def validate(self, name, value):
        v = value.strip()
        if not v:
            raise ValueError(f"{name} cannot be blank")
        return v

class Quantity(Validated):
    def validate(self, name, value):
        if value <= 0:
            raise ValueError(f"{name} must be > 0")
        return value

class Currency(Validated):
    ALLOWED = {"EUR", "USD", "GBP"}
    def validate(self, name, value):
        v = value.upper()
        if v not in self.ALLOWED:
            raise ValueError(f"{name} must be one of {sorted(self.ALLOWED)}")
        return v


class OrderLine:
    sku = NonBlank()
    quantity = Quantity()
    unit_price = Quantity()
    currency = Currency()

    def __init__(self, sku, quantity, unit_price, currency):
        self.sku = sku
        self.quantity = quantity
        self.unit_price = unit_price
        self.currency = currency

    @property                       # computed field — uniform access; not stored
    def line_total(self) -> float:
        return round(self.quantity * self.unit_price, 2)


line = OrderLine(sku="BOOK-42", quantity=3, unit_price=12.5, currency="eur")
print(line.line_total, line.currency)   # 37.5 EUR  (currency normalized on set)
# OrderLine("X", 0, 5, "EUR")           # ValueError: quantity must be > 0
```

The validators form an anti-corruption layer at the field level, the same DDD boundary you would enforce in a Java domain model, but declarative and reusable. When this model later becomes a SQLAlchemy or Pydantic model (ch. 13), those frameworks install their own descriptors on the same attribute names; you have been writing the framework's mechanism by hand.

**Senior developer.** Descriptors only work as class attributes. Assign `Quantity()` in a class body, never in `__init__`. Put `__set__`-based validation in a descriptor when the rule repeats across fields or classes; reach for a one-off `@property` when it applies to a single field.

---
