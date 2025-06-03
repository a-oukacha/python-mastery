# 01. Professional Tooling and Environments

Java hands you one standard toolchain (the JDK, Maven or Gradle, a global `~/.m2`) and hides the rest.
Python hands you a runtime (ch. 00) and a set of parts, and the difference between a productive Python
engineer and a frustrated one is largely which parts they pick and how they wire them. In 2026 the
answer has converged on `uv`, `pyproject.toml`, `ruff`, `mypy`, and `pytest`. Getting this layer right
keeps everything downstream straightforward.

## The idea

There is no single, standard Python build tool the way `mvn` or `gradle` is for Java. There is a
standard project manifest (`pyproject.toml`, defined by PEPs rather than by a vendor) and a
fast-moving ecosystem of tools that read it. The discipline you bring from Java, including
reproducible builds, locked dependencies, isolated classpaths, and CI that fails on lint, all
transfers. What changes is that isolation is opt-in rather than automatic: install a package the
default way and it lands in a global, shared, mutable Python that you also use for other projects. The
entire tooling layer exists to restore the per-project isolation and reproducibility that the JVM
classpath and `pom.xml` provided by default.

A Python project is not code that runs against the Python on your PATH. It is code plus a pinned
interpreter, a locked dependency set, and tool config, all declared in one file and materialized into
a disposable `.venv/`. Treat the global Python as read-only infrastructure you never install into, in
the same way you would never `mvn install` a JAR into a shared, machine-wide repo and ship from it.

## From Java

| Java / JVM world | Python (2026) | Notes |
|---|---|---|
| `pom.xml` / `build.gradle` | `pyproject.toml` | one standardized manifest: metadata, deps, build backend, and tool config |
| Maven / Gradle (the tool) | `uv` | resolve, lock, install, run, build, publish, manage interpreters |
| `~/.m2/repository` (global cache) | `~/.cache/uv` (global cache) plus per-project `.venv/` | cache is shared; the environment is per-project |
| `mvn dependency:tree` / `gradle dependencies` | `uv tree` | resolved dependency graph |
| `dependencyManagement` / version BOM | `uv.lock` | exact transitive pins, committed, cross-platform |
| `provided` / `test` scopes | dependency groups (`--dev`, named groups) | scope ≈ group |
| `mvn clean install` | `uv sync` | materialize the env to match the lockfile |
| `mvn exec:java` / `gradle run` | `uv run <cmd>` | run inside the project env, no manual activation |
| Checkstyle + SpotBugs + google-java-format + import-order | `ruff` (lint and format) | one Rust binary replaces all four |
| `javac` type errors | `mypy` (static, opt-in) | Python runs untyped; mypy is a separate gate (ch. 10) |
| JUnit + surefire | `pytest` | test runner plus discovery (full treatment in ch. 30) |
| `src/main/java`, `src/test/java` | `src/<pkg>/`, `tests/` | the src-layout: import what you ship, not your cwd |
| SDKMAN! / multiple JDKs | `uv python install 3.12` | uv downloads and pins interpreters too |
| sdkman/jenv per-shell JDK | `.python-version` file | pins the interpreter for the directory |

**Where the analogy breaks.** In Java, isolation is the default and invisible: every project has its
own classpath, the JVM never lets project A's `guava` leak into project B, and `~/.m2` is a pure
cache, re-derivable and never the source of truth you ship from. In Python, the default is the
opposite. `pip install requests` mutates a single shared interpreter, and the next project's
incompatible `requests` either clobbers it or fails to install; "dependency hell" is the result of
running out of one global namespace. There is no classpath isolating two libraries that both want
different `urllib3`. The venv is therefore not a convenience like a Maven profile. It is the
load-bearing structure that recreates the JVM's per-project isolation. Skip it and you get the one
failure mode the JVM made impossible: project A silently breaking when you install project B. `uv`
makes the venv automatic again, which is why the standard advice is to use `uv`.

## Core mechanics

### Install `uv` (it manages everything else, including Python itself)

```bash
# Standalone installer — does NOT need a pre-existing Python (it's a Rust binary)
curl -LsSf https://astral.sh/uv/install.sh | sh
uv --version          # uv 0.x.y

# uv can install and pin interpreters — your SDKMAN! equivalent
uv python install 3.12 3.13
uv python list
```

