# 11. Patterns with First-Class Functions

Much of the Gang-of-Four catalog is scaffolding around a language that could not pass behavior as a value. Python can. Strategy collapses to a function, Command to a callable, Template Method to a passed-in hook, and Visitor to `singledispatch`. The pattern does not disappear; the design intent survives. What disappears is the boilerplate. The skill is knowing when the function wins and when a class still earns its keep.

## The idea

The 1994 book *Design Patterns* is a catalog of recipes for arranging classes, written for Smalltalk and C++. Its own authors warned that "the choice of programming language … determines what can and cannot be implemented easily." Peter Norvig later showed that 16 of the 23 patterns become invisible or simpler in a language with first-class functions and first-class types.

Python has both. A whole family of patterns that exist in Java to work around the absence of "behavior as a value," including Strategy, Command, Template Method, and Visitor, simply dissolve. A Strategy is a function. A Command is a callable. The registry or plugin pattern is a dict of functions filled by a decorator. `functools.singledispatch` provides open, type-driven polymorphism without a Visitor double-dispatch dance.

This is not a claim that Python does not do object-oriented programming. The point is that the unit of reuse drops from the class to the function when the abstraction is a single behavior with no state. When there is state, configuration, or a lifecycle, the class returns, and this chapter is precise about where that line sits.

## From Java

| Java (classic GoF) | Python (first-class functions) |
|---|---|
| `interface Strategy { R apply(C c); }` + N implementing classes | a function `def strategy(c) -> R`, or several |
| inject the strategy via constructor / Spring `@Autowired` | pass the function as an argument, or look it up in a dict |
| `interface Command { void execute(); }` + concrete commands | any callable: a function, a lambda, or `__call__` instance |
| Template Method: abstract base + `protected abstract` hooks | a function that takes the variable steps as parameters |
| Visitor: `accept(v)` + `visit(T)` overloads (double dispatch) | `@singledispatch` dispatches on the argument's runtime type |
| registry = `Map<String, Supplier<T>>` wired in `@Configuration` | `dict[str, Callable]` filled by a `@register` decorator |
| strategy instances are stateless singletons (Flyweight to share) | a function is a shared, reusable object, so no Flyweight is needed |

**Where it breaks.** Java 8 lambdas already collapsed some of this: `Comparator`, `Runnable`, and `Function<T,R>` are functional interfaces you satisfy with a lambda or method reference. So the reflex "make an interface, then a lambda" is halfway to the Python answer. The difference is that Java's lambda still needs a named target type (`@FunctionalInterface`), still lives inside a class, and Spring still wants to wire it as a bean. In Python the function is a top-level object, with no surrounding type, no container, and no `@Bean`. You do not register a `Supplier<DiscountStrategy>` with the context; you put the function in a dict. The instinct to reach for DI/IoC for every pluggable behavior is the thing to unlearn, because sometimes the pluggability is just a module-level dict. Sometimes it is not; see the tiered notes.

## Core mechanics

### Strategy: from N classes to N functions

The classic Java-shaped version uses an abstract base and N concrete single-method subclasses:

```python
from abc import ABC, abstractmethod
from decimal import Decimal

class Promotion(ABC):                       # the Strategy interface
    @abstractmethod
    def discount(self, order: "Order") -> Decimal: ...

class FidelityPromo(Promotion):             # concrete strategy #1
    def discount(self, order: "Order") -> Decimal:
        if order.customer.fidelity >= 1000:
            return order.total() * Decimal("0.05")
        return Decimal(0)
# ... two more single-method classes, plus boilerplate to instantiate them
```

The strategies have no state and only read the context, so they are just functions. The type `Callable[[Order], Decimal]` is the contract:

```python
from dataclasses import dataclass
from typing import Callable, Optional, NamedTuple, Sequence

class Customer(NamedTuple):
    name: str
    fidelity: int

class LineItem(NamedTuple):
    product: str; quantity: int; price: Decimal
    def total(self) -> Decimal:
        return self.price * self.quantity

@dataclass(frozen=True)
class Order:                                # the Context
    customer: Customer
    cart: Sequence[LineItem]
    promotion: Optional[Callable[["Order"], Decimal]] = None   # a function, not an interface

    def total(self) -> Decimal:
        return sum((item.total() for item in self.cart), start=Decimal(0))

    def due(self) -> Decimal:
        discount = Decimal(0) if self.promotion is None else self.promotion(self)
        return self.total() - discount

def fidelity_promo(order: Order) -> Decimal:
    """5% for customers with 1000+ fidelity points."""
    return order.total() * Decimal("0.05") if order.customer.fidelity >= 1000 else Decimal(0)

def bulk_item_promo(order: Order) -> Decimal:
    """10% off line items with 20+ units."""
    return sum((it.total() * Decimal("0.1") for it in order.cart if it.quantity >= 20),
               start=Decimal(0))
```

There is no abstract class, no subclasses, and no instantiation; you pass the function as in `Order(ann, cart, fidelity_promo)`. The functions are created once per process at import and shared across every `Order`. This is the Flyweight optimization GoF recommends on top of Strategy, obtained here at no cost.

### The "meta-strategy" and why a registry beats a hand-kept list

To apply every promotion and pick the best, note that once functions are values, a list of them follows naturally:

```python
promos = [fidelity_promo, bulk_item_promo]          # a list of functions

def best_promo(order: Order) -> Decimal:
    return max(promo(order) for promo in promos)
```

This works but has a bug that GoF cannot see: add a new strategy, forget to append it to `promos`, and `best_promo` silently ignores it. The fix is a registration decorator, where the function registers itself at definition time (ch09):

```python
Promotion = Callable[[Order], Decimal]
promos: list[Promotion] = []

def promotion(func: Promotion) -> Promotion:    # registration decorator
    promos.append(func)
    return func                                 # returns the function UNCHANGED

@promotion
def large_order_promo(order: Order) -> Decimal:
    """7% off orders with 10+ distinct items."""
    distinct = {it.product for it in order.cart}
    return order.total() * Decimal("0.07") if len(distinct) >= 10 else Decimal(0)
```

The decorator returns the function unwrapped; its only side effect is enrolling it. Decorate a strategy anywhere in the codebase and `best_promo` sees it, with no central list and no `@Configuration` to edit. This is the plugin pattern in three lines.

### Command: a callable, and `__call__` for stateful ones

GoF's Command wraps an action in an object with one `execute()` to decouple invoker from receiver. In Python the function is the command: `invoker()` rather than `invoker.execute()`. For a macro that must hold a list of commands, give a class a `__call__` method:

```python
class MacroCommand:
    """A callable that runs a sequence of commands."""
    def __init__(self, commands):
        self.commands = list(commands)      # local copy, ensures iterable
    def __call__(self):
        for command in self.commands:
            command()

undo_stack: list[Callable[[], None]] = []
flush = MacroCommand([lambda: print("save"), lambda: print("invalidate cache")])
flush()                                     # invoke like any function
```

The lesson generalizes. Any API that asks you to implement a one-method interface with a generic name (`execute`, `run`, `handle`, `do_it`) is a function in disguise. Every Python callable already implements exactly one method, `__call__`.

### Template Method: pass the variable steps in
