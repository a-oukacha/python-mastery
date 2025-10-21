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

Java's Template Method fixes the skeleton in a base class and leaves `abstract` holes for subclasses. In Python, pass the holes as functions:

```python
def run_pipeline(text: str, *, normalize, tokenize, embed):
    cleaned = normalize(text)               # the "abstract steps" are just parameters
    tokens = tokenize(cleaned)
    return embed(tokens)

# swap any step without subclassing:
vec = run_pipeline("Héllo  WORLD",
                   normalize=str.lower,
                   tokenize=str.split,
                   embed=lambda toks: [len(t) for t in toks])
```

### Visitor to `singledispatch`: open, type-driven polymorphism

`functools.singledispatch` turns a plain function into a generic function that dispatches on its first argument's runtime type. New types can be registered from other modules, so it is open for extension without touching the original:

```python
from functools import singledispatch
from numbers import Integral

@singledispatch
def render(obj: object) -> str:             # the fallback / base case
    return f"<span>{obj!r}</span>"

@render.register
def _(text: str) -> str:                    # name is irrelevant; dispatch is by type hint
    return f"<p>{text}</p>"

@render.register
def _(items: list) -> str:
    return "<ul>" + "".join(f"<li>{render(i)}</li>" for i in items) + "</ul>"

@render.register
def _(n: Integral) -> str:
    return f"<b>{n}</b>"

print(render(["a", 7, ["nested"]]))         # dispatches per element
```

This achieves the Visitor pattern's intent, type-driven behavior, without `accept`/`visit` double dispatch and without modifying the visited classes.

## In practice: a model router as Strategy plus a pipeline-step registry

Consider an LLM inference gateway. Requests route to one of several backend models by a policy, such as cheapest, lowest-latency, or highest-quality (LLM Architecture Patterns [ch12. Routing, Caching and Gateways](../../llm-architecture-patterns-home/patterns/12-routing-caching-gateways.md)). In Java this is a `RoutingStrategy` interface, three `@Component` beans, and a `Map<String, RoutingStrategy>` autowired by qualifier. In Python it is a function per policy and a dict.

```python
from dataclasses import dataclass
from typing import Callable

@dataclass(frozen=True)
class Model:
    name: str
    cost_per_1k: float      # USD per 1k output tokens
    p50_latency_ms: int
    quality: float          # 0–1, e.g. an eval score

@dataclass(frozen=True)
class Request:
    prompt: str
    max_tokens: int
    candidates: tuple[Model, ...]

# --- routing policies are functions: Callable[[Request], Model] ---
RoutingPolicy = Callable[[Request], Model]
ROUTES: dict[str, RoutingPolicy] = {}

def policy(name: str) -> Callable[[RoutingPolicy], RoutingPolicy]:
    """Parameterized registration decorator -> fills ROUTES."""
    def deco(func: RoutingPolicy) -> RoutingPolicy:
        ROUTES[name] = func
        return func
    return deco

@policy("cost")
def cheapest(req: Request) -> Model:
    return min(req.candidates, key=lambda m: m.cost_per_1k)

@policy("latency")
def fastest(req: Request) -> Model:
    return min(req.candidates, key=lambda m: m.p50_latency_ms)

@policy("quality")
def best(req: Request) -> Model:
    return max(req.candidates, key=lambda m: m.quality)

def route(req: Request, policy_name: str = "cost") -> Model:
    try:
        return ROUTES[policy_name](req)         # look up the strategy, call it
    except KeyError:
        raise ValueError(f"unknown policy {policy_name!r}; have {sorted(ROUTES)}")

models = (
    Model("haiku", cost_per_1k=0.25, p50_latency_ms=180, quality=0.78),
    Model("sonnet", cost_per_1k=3.0, p50_latency_ms=420, quality=0.91),
    Model("opus", cost_per_1k=15.0, p50_latency_ms=900, quality=0.96),
)
req = Request("Summarize this filing.", max_tokens=512, candidates=models)
print(route(req, "cost").name)        # haiku
print(route(req, "quality").name)     # opus
```

Adding a new policy, such as a budget-aware one that needs configuration, is where state reappears, and the closure suits the task: a function that returns a configured policy:

```python
def under_budget(max_cost: float) -> RoutingPolicy:
    """Factory: returns a policy closing over a budget ceiling."""
    def chosen(req: Request) -> Model:
        affordable = [m for m in req.candidates if m.cost_per_1k <= max_cost]
        pool = affordable or list(req.candidates)
        return max(pool, key=lambda m: m.quality)   # best within budget
    return chosen

ROUTES["budget"] = under_budget(max_cost=5.0)        # configured at wiring time
print(route(req, "budget").name)                     # sonnet
```

The same registry drives a pipeline-step registry for the request lifecycle, covering the guardrail, PII redaction, and prompt compression. Each step is a callable enrolled by name and composed in order:

```python
STEPS: dict[str, Callable[[str], str]] = {}

def step(name: str):
    def deco(f): STEPS[name] = f; return f
    return deco

@step("strip")
def _(s: str) -> str: return s.strip()

@step("redact")
def _(s: str) -> str: return s.replace("@", "[at]")        # toy PII redaction

def preprocess(prompt: str, pipeline: list[str]) -> str:
    for name in pipeline:                                  # Chain-of-Responsibility, as a list
        prompt = STEPS[name](prompt)
    return prompt

print(preprocess("  user@host  ", ["strip", "redact"]))   # 'user[at]host'
```

Three GoF patterns, Strategy, Command, and Chain-of-Responsibility, are all served by functions in a dict. The design intent is intact and the class hierarchy is gone.

## Tiered notes

**Senior developer.** A useful test: a class with one method and no meaningful state is a function wearing a costume. Collapse it. Conversely, `Callable[[Order], Decimal]` is a perfectly good interface. Type hints are your contract here, and `typing.Protocol` lets you name a richer callable signature when you need to. Do not reintroduce an ABC just to feel type-safe; the function signature already is.

**Operations and platform.** Registries fill at import time, so the module defining the strategies must actually be imported for them to enroll. A common "my plugin is not showing up" bug is an unimported module. For plugin discovery across packages, prefer `importlib.metadata.entry_points()` over scanning `globals()`: entry points are declared in `pyproject.toml`, discovered without importing every candidate, and survive packaging. Make the registry's contents observable by logging `sorted(ROUTES)` at startup, so a missing policy is visible in the boot log rather than at the first 500.

**Architecture.** Collapsing Strategy to a function does not remove dependency injection; it changes its grain. A module-level dict is fine when wiring is static and dependencies are pure. The moment a policy needs an injected client (a metrics sink, a feature-flag service, a per-request DB session), you are back to passing dependencies in, by way of closures, `functools.partial`, or a class with a constructor. Do not let "functions collapse patterns" become "a global mutable dict is my architecture." The registry is a seam; treat it as one. The Java contrast cuts both ways: Spring's IoC container gives you scopes, lifecycle callbacks, and proxying that a bare dict does not, and when you need those, the class-plus-container model still wins (ch15).

**Applied to ML and LLM systems.** A model router is Strategy in an LLM setting: a dict of policy functions, each mapping a request to a model id, with the policy chosen at runtime from configuration. There is no `RoutingStrategy` interface and no DI container. Cost-, latency-, and quality-optimized routing are three plain functions in `ROUTING: dict[str, Callable[[Request], str]]`. Swap the active policy by changing a config string rather than by rewiring the graph.

```python
from dataclasses import dataclass
from typing import Callable

@dataclass(frozen=True)
class Request:
    prompt: str
    hard: bool          # caller's difficulty hint

# each policy maps a request -> a model id (Strategy as a function)
ROUTING: dict[str, Callable[[Request], str]] = {
    "cost":    lambda r: "claude-haiku-4-5",                                  # always cheapest
    "quality": lambda r: "claude-opus-4-8",                                   # always strongest
    "balanced": lambda r: "claude-opus-4-8" if r.hard else "claude-haiku-4-5",  # mix by difficulty
}

def route(req: Request, policy: str = "balanced") -> str:
    return ROUTING[policy](req)                  # look up the strategy, call it

req = Request("Summarize this 200-page filing.", hard=True)
print(route(req, "cost"))       # claude-haiku-4-5
print(route(req, "balanced"))   # claude-opus-4-8  (hard=True)
print(route(req, "quality"))    # claude-opus-4-8
```

Adding a budget-aware policy uses the closure technique from the *In practice* section: a factory returning a configured `Callable[[Request], str]` that you drop into `ROUTING` at wiring time. The registry is the seam. Keep it append-only at import, log `sorted(ROUTING)` at startup, and a missing policy shows up in the boot log rather than the first 500.

## Senior reflexes

- When you see `interface X { R doIt(C); }`, reach for a function. A single-method interface is a `Callable`. Do not port the interface; port the signature.
- When you need N interchangeable behaviors selectable by name, use a registry dict plus a `@register` decorator, not an enum-to-class switch or a factory hierarchy.
- When behavior needs configuration, use a closure or `functools.partial`, not a builder class. `under_budget(5.0)` returns a ready-to-use, pre-configured strategy.
- When type-driven branching grows into an `if isinstance(...)` ladder, use `@singledispatch`. It is open for extension, the dispatch is declarative, and new types register from anywhere.
- When a command genuinely needs to hold state (undo history, accumulated configuration), make a class callable rather than threading state through closures by hand.

## Anti-patterns and gotchas

- **Porting the Java class hierarchy verbatim.** Translating `Promotion` (abstract) plus three subclasses into a Python ABC plus three subclasses compiles and is idiomatic Java, but it is three times the code with no benefit when the strategies are stateless. Collapse to functions first; reach for the class only when state appears.
- **The forgotten registration import.** Your `@policy("cost")` decorator only runs when its module is imported. If nothing imports `routing.policies`, `ROUTES` is empty and `route()` raises `unknown policy`. The fix is explicit imports in your package `__init__`, or entry-point discovery. Never assume a file gets loaded.
- **A global mutable registry as a god object.** A module-level dict mutated from everywhere is convenient until two test cases pollute each other's state, or import order changes which policy wins. Keep registries append-only at import time; never mutate them at request time.
- **`self.promotion(self)` confusion.** When a strategy is an attribute that holds a function rather than a method, you call it as `self.promotion(self)`. Python does not auto-bind `self` to a plain function stored on an instance, because there is no descriptor involved. Forgetting the explicit argument is a common `TypeError`.
- **Closures sharing a loop variable.** Building policies in a loop, each closing over the loop variable, gives every closure the last value. Bind it with a default argument (`lambda m=m: ...`) or `functools.partial`. This is covered in ch08 on first-class functions.
- **Reaching for a class because it feels more structured.** State, configuration, or lifecycle justify a class. An impression of being more enterprise does not. If you cannot name the instance state, you wanted a function.

## Practice

1. **Refactor a Java-shaped router.** Start from a `RoutingStrategy` ABC with three concrete subclasses (cost, latency, quality). Collapse it to functions plus a `@policy` registry as in the *In practice* section. Then add a `composite` policy that chains two policies (filter by latency, then pick cheapest), implemented as a higher-order function that takes two policies and returns a new one. Cross-check against LLM ch12 routing.

2. **Open the pipeline with `singledispatch`.** Build a `normalize` generic function for an NLP pipeline that dispatches on input type: `str` (lowercase and strip), `list[str]` (normalize each), and `bytes` (decode UTF-8 then normalize). Register a handler for a `dict` payload from a separate module to prove the pattern is open for extension without editing the original.

3. **Command with undo.** Implement a `MacroCommand`-style callable for a document-editing service where each command is a `(do, undo)` pair of functions. The macro's `__call__` runs all the `do` functions and pushes the `undo` functions onto a stack; add an `.undo()` method that pops and runs them in reverse. Decide deliberately which parts are functions and which earn the class (ch15).

Next: [12. Building a Pythonic Object](12-pythonic-object.md)
