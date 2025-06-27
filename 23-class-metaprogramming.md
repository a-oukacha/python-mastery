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
