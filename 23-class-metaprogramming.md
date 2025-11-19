# 23. Class Metaprogramming

In Python, classes are objects: runtime values created by calling `type(...)`, mutable after creation, and passable as arguments. Everything Java does with reflection, annotation processing, and bytecode generation (CGLIB, ByteBuddy, APT), Python does in plain Python, at runtime, with no build step. The discipline is an escalation ladder: reach for the least powerful tool that solves the problem, starting with `__init_subclass__`, then a class decorator, then, rarely, a metaclass.

## The idea

A `class` statement is not a declaration the compiler bakes into a `.class` file. It is executable code that, when it runs, calls a factory, `type`, to build a class object and bind it to a name. That single fact is the root of all class metaprogramming: because a class is an object produced by a call, you can inspect it, mutate it, or hook the call to customize what gets built.

Python provides three escalating levers to customize class creation. The guideline, from Tim Peters, is that "if you wonder whether you need a metaclass, you don't." Climb the ladder only when the rung below cannot do the job:

```
   POWER ↑                                                          REACH-FOR-IT FREQUENCY
   ─────────────────────────────────────────────────────────────────────────────────────
   3. metaclass            heavy machinery; controls class CREATION   ▏ almost never (libs only)
      (subclass of type)   itself — __new__/__prepare__/__slots__     ▏
   ─────────────────────────────────────────────────────────────────────────────────────
   2. class decorator      transforms a class AFTER it's built;       ▏▏▏ sometimes
      @deco                injects/replaces methods, registers it     ▏▏▏
   ─────────────────────────────────────────────────────────────────────────────────────
   1. __init_subclass__    a hook the base class runs every time      ▏▏▏▏▏▏▏ usually enough
      (3.6+)               it is subclassed — register/validate/wire  ▏▏▏▏▏▏▏
   ─────────────────────────────────────────────────────────────────────────────────────
   0. just a base class /  plain inheritance + plain functions        ▏▏▏▏▏▏▏▏▏▏ first choice
      a plain function     no metaprogramming at all
```

## From Java

| Java mechanism | Python equivalent | Notes |
|---|---|---|
| `Class<?>` object, `obj.getClass()` | `type(obj)` / `obj.__class__` | a class is a first-class runtime object |
| Reflection (`Class.getMethods()`, `Field.set`) | `vars(cls)`, `getattr`/`setattr`, `dir` | always available, no `setAccessible` dance |
| Annotation processing (APT, compile-time) | `__init_subclass__` / class decorator | runs **at class-definition time**, no build step |
| CGLIB / ByteBuddy proxy generation | `type(name, bases, ns)` builds a class at runtime | the class factory IS the standard library |
| `@Component` scan into a Spring registry | `__init_subclass__` auto-registers subclasses | registration happens as modules import |
| Hibernate entity enhancement / proxies | metaclass / class decorator rewrites the class | done in Python, visible, debuggable |
| `ServiceLoader` / `META-INF/services` | a registry dict populated on subclass creation | no descriptor file, no SPI ceremony |

Where the analogy breaks: in Java, all of this is either compile-time (APT) or bytecode-time (CGLIB), hidden behind a build phase and a generated artifact you rarely read. In Python it is runtime Python that you can step through in a debugger, which is both convenient and risky. There is no separate enhancement stage: the moment the module imports, your `__init_subclass__` fires, your decorator runs, and your registry fills. Import order becomes load-bearing. The Java reflex to reach for a heavyweight framework (write an annotation processor, generate a proxy) maps to the bottom rung in Python, not the top; most annotation processing in Java is simply `__init_subclass__` here.

## Core mechanics

Classes are objects, and `type` is the factory. `type` with one argument tells you an object's class; `type` with three arguments builds a new class:

```python
# These two are functionally identical.
class Dog:
    species = "Canis familiaris"
    def speak(self):
        return "woof"

Dog2 = type(
    "Dog2",                                   # name (the __name__)
    (object,),                                # bases (tuple of superclasses)
    {"species": "Canis familiaris",           # namespace: attrs + methods
     "speak": lambda self: "woof"},
)

print(type(Dog))          # <class 'type'>   -- Dog is an INSTANCE of type
print(Dog.__class__)      # <class 'type'>
print(Dog2().speak())     # woof
print(Dog2.__mro__)       # (<class '__main__.Dog2'>, <class 'object'>)
```

Every class is an instance of `type` (its metaclass), and `type` is an instance of itself. `str.__class__ is type` and `type.__class__ is type`.

Rung 1: `__init_subclass__` (Python 3.6+, PEP 487). This is a hook on the base class that Python calls automatically each time someone subclasses it. The first argument is the new subclass, not the class defining the hook, so do not decorate it with `@classmethod`, since it already behaves like one:

```python
class Plugin:
    # Called when a SUBCLASS is created. `cls` here is the new subclass.
    def __init_subclass__(cls, /, *, version="0", **kwargs):
        super().__init_subclass__(**kwargs)        # play nice with the chain
        cls.version = version                       # inject/validate per subclass
        print(f"defined {cls.__name__} v{version}")

class Auth(Plugin, version="2"):                    # kwargs flow into the hook
    pass
# → defined Auth v2
print(Auth.version)   # 2
```

The keyword arguments after the base in `class Auth(Plugin, version="2")` are passed straight to `__init_subclass__`. This is Python's answer to a Java class-level annotation with attributes.

Rung 2: class decorator. This is a callable that receives the already-built class and returns a class, usually the same one, mutated. It runs after `__init_subclass__`. Choose it over the hook when you want to enhance classes that do not share a base, or to avoid touching the inheritance graph at all (`@dataclass` works this way):

```python
def timed(cls):
    """Wrap every public method to log its runtime — like a Spring @Around aspect."""
    import time, functools
    for name, attr in list(vars(cls).items()):
        if callable(attr) and not name.startswith("_"):
            @functools.wraps(attr)
            def wrapper(self, *a, _m=attr, **k):
                t0 = time.perf_counter()
                try:
                    return _m(self, *a, **k)
                finally:
                    print(f"{cls.__name__}.{_m.__name__} took {time.perf_counter()-t0:.4f}s")
            setattr(cls, name, wrapper)
    return cls

@timed
class Report:
    def build(self): return sum(range(1_000_00))

Report().build()   # → Report.build took 0.00…s
```

Rung 3: metaclass, a last resort. This is a subclass of `type`. You control class creation itself by overriding `__new__`, the only place to do things that must happen before the class exists, above all configuring `__slots__`, which is too late to set in `__init_subclass__` or a decorator:

```python
class SlottedMeta(type):
    def __new__(mcls, name, bases, ns):
        # Inject __slots__ from declared class attrs BEFORE the class is built.
        ns.setdefault("__slots__", tuple(k for k in ns if not k.startswith("__")))
        return super().__new__(mcls, name, bases, ns)

class Point(metaclass=SlottedMeta):
    pass   # (real use would declare fields; shown minimal)
```

The order of operations when Python executes a `class` statement is: metaclass `__prepare__`, run the class body, metaclass `__new__` and `__init__`, base `__init_subclass__`, descriptor `__set_name__`, class decorators, then bind the name. The lower the rung, the later and safer it fires.

## In practice

Consider a self-populating handler registry in a message-driven microservice. The service consumes a command bus or Kafka topic, each message has a `type`, and you want handlers to register themselves simply by being defined. This is the Python equivalent of Spring's `@Component` scan, with no wiring file and no central `switch`.

```python
from __future__ import annotations
from abc import abstractmethod

class HandlerRegistry:
    """Base class: every concrete subclass auto-registers by its declared message type."""
    registry: dict[str, type["HandlerRegistry"]] = {}

    # Rung 1 does the whole job: register on subclass creation, validate at definition time.
    def __init_subclass__(cls, /, *, message_type: str, **kwargs):
        super().__init_subclass__(**kwargs)
        if message_type in cls.registry:
            raise TypeError(                                   # fail at IMPORT, not at runtime
                f"duplicate handler for {message_type!r}: "
                f"{cls.__name__} vs {cls.registry[message_type].__name__}"
            )
        cls.message_type = message_type
        cls.registry[message_type] = cls

    @abstractmethod
    def handle(self, payload: dict) -> dict: ...

    @classmethod
    def dispatch(cls, message: dict) -> dict:
        mtype = message["type"]
        try:
            handler_cls = cls.registry[mtype]
        except KeyError:
            raise LookupError(f"no handler registered for {mtype!r}") from None
        return handler_cls().handle(message["payload"])


# --- handlers/, imported anywhere; defining them is registering them -------------------
class CreateOrder(HandlerRegistry, message_type="order.create"):
    def handle(self, payload):
        return {"status": "created", "id": payload["id"]}

class CancelOrder(HandlerRegistry, message_type="order.cancel"):
    def handle(self, payload):
        return {"status": "cancelled", "id": payload["id"]}


# --- the bus loop knows nothing about concrete handlers --------------------------------
print(HandlerRegistry.dispatch({"type": "order.create", "payload": {"id": 42}}))
# → {'status': 'created', 'id': 42}
print(sorted(HandlerRegistry.registry))   # ['order.cancel', 'order.create']
```

Why `__init_subclass__` is the better choice than a metaclass here: both could populate the registry, but the hook wins on the axes that matter. It is a plain method on a plain base class that the team already understands; it stays out of the inheritance graph, so it composes with `abc.ABC`, `Generic`, Pydantic models, and anything else without the `metaclass conflict: the metaclass of a derived class must be a (non-strict) subclass of the metaclasses of all its bases` error; and the registration intent (`message_type="order.create"`) reads clearly in the `class` line, like an annotation. A metaclass would add nothing here except a harder onboarding document and a future conflict the day someone makes a handler also extend `ABC`. The hook is the least powerful tool that works, so it is the right one. (See ch13 for how Pydantic and ABC layer their own machinery.)

One caveat is pure Python, with no Java analog: registration is import-driven. A handler in a module nobody imports never registers. Frameworks solve this with explicit package auto-discovery (`pkgutil.iter_modules` with `importlib.import_module`) at startup, the equivalent of telling Spring component-scan which base packages to walk.

## Tiered notes

**Senior developer.** Name the `__init_subclass__` first parameter `cls` and expect it to be the subclass, not the defining class; this surprises everyone once. Always call `super().__init_subclass__(**kwargs)` so you do not break cooperative hooks up the chain (ch15, MRO). Reach for descriptors (ch22) with `__set_name__` instead of a metaclass whenever you only need attributes to know their own names; that single feature retired the most common historical reason to write one. Class decorators stack and read top-down like function decorators (ch09).

**Operations and platform.** Metaprogramming runs at import time, so it directly shapes cold start. A registry that imports a hundred handler modules eagerly adds that to every container's startup latency; measure it, and prefer lazy or explicit discovery for large plugin trees. Because the wiring is implicit, make it observable: log registrations, or expose `GET /handlers` listing `registry.keys()` so operators can confirm a deploy actually loaded the handler it shipped. A missing handler is a silent `import` that did not happen, not a crash.

