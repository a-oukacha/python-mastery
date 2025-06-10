# 00. The Python Runtime and Mental Model for Java Engineers

In Java you compile to bytecode, ship a JAR, and a JIT optimizes a world of static types and explicit
boxes at runtime. In Python the source is the artifact, the interpreter executes the module
top-to-bottom like a script, and every value, including ints, classes, and functions, is a heap
object you hold by reference. Establishing this mental model early removes most of the confusion that
newcomers report about Python.

## The idea

You are not learning a new syntax. You are learning a different runtime contract. The JVM is a
statically-typed, JIT-compiled, generational-GC virtual machine that runs ahead-of-time-compiled
bytecode. CPython is a dynamically-typed, reference-counted interpreter that compiles your source to
bytecode on the fly and walks it in a software loop. The JVM is built to make long-running servers
fast through optimization. CPython is built to make a programmer fast through directness: the source
is the program, names are references, and a module is a script that runs the moment it is imported.

Java optimizes for the machine at runtime, since HotSpot watches your code and rewrites it. Python
optimizes for the human at write-time, with no boxes, no main, and no ceremony, and accepts a simpler,
slower runtime in exchange. Most Java reflexes about what happens when code runs will be wrong in
Python, often in instructive ways.

## From Java

| Java / JVM concept | Python / CPython equivalent | Reality check |
|---|---|---|
| `.java`, `javac`, `.class` bytecode, JAR | `.py` compiled to `.pyc` bytecode lazily, cached in `__pycache__/` | The `.py` is the shippable artifact; `.pyc` is a transparent cache, not a deliverable |
| HotSpot JIT (C1/C2), tiered compilation | A C `for(;;)` bytecode-eval loop; no JIT in stock CPython ≤3.12 (experimental JIT lands 3.13+) | CPython runs the same bytecode every time, with no warmup and no profile-guided rewrite |
| Static types, checked by `javac` | Dynamic types, checked at runtime on each operation | `x + y` dispatches on the objects' types every execution; type hints are not enforced by the runtime |
| `int` primitive on the stack; `Integer` boxed on heap | Every value is a heap object: `int`, `bool`, `None`, functions, classes, modules | There are no primitives; `1` is a full `int` object with methods (`(1).bit_length()`) |
| Variable = typed box holding a value (or a reference) | Name = an untyped label stuck on an object | `a = b` does not copy; it sticks a second label on the same object |
| Generational GC (young/old, stop-the-world) | Reference counting plus a cyclic-cycle collector backstop | Objects die immediately at refcount 0, which is deterministic, unlike the JVM |
| Classpath, JARs, `module-info.java`, fat JARs | `sys.path`, packages = directories, `import`, virtualenvs | Import resolves filesystem paths at runtime, not a sealed classpath at launch |
| `public static void main(String[])` entry point | Module executes top-to-bottom; `if __name__ == "__main__":` guard | There is no designated entry method; the file is the body of `main` |
| Threads run truly parallel on N cores | The GIL serializes bytecode execution; one thread runs Python at a time | CPU-bound threading does not scale on cores (see ch. 19) |

The most dangerous transfer is the box model of variables. In Java, `Point a = new Point(1,2); Point
b = a;` gives you two references to one object, and you know it because the reference type is explicit.
Java also trains you that `int a = 1; int b = a;` copies, because primitives are values in boxes.
Python has no primitives and no boxes. Every name is a reference, always. `a = [1]; b = a;
b.append(2)` mutates the list `a` sees, because there was never a copy and never a value-typed `int`
to reassure you. The JVM's two mental models, value semantics for primitives and reference semantics
for objects, collapse into one in Python: names point at objects, assignment rebinds the name, and
mutation changes the object. Carrying the primitive-copy intuition across leads to aliasing bugs on
the first day.

## Core mechanics

**1. Everything is an object.**

```python
import sys

x = 42
print(type(x))            # <class 'int'>  — 42 is a full object
print(x.bit_length())     # 6              — primitives have no methods; Python ints do
print(type(int))          # <class 'type'> — even classes are objects (of type `type`)
print(type(print))        # <class 'builtin_function_or_function...'> — functions are objects too

# Functions are first-class values you can bind, pass, and store:
greet = print
greet("functions are objects")
```

**2. Names are labels, not boxes.** Identity (`is`, `id()`) is the address; equality (`==`) is the value.

```python
a = [1, 2, 3]
b = a                     # NOT a copy — a second label on the same list object
b.append(4)
print(a)                  # [1, 2, 3, 4]   — there was only ever one list
print(a is b)             # True           — same object identity (same id())
