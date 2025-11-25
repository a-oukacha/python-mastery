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

### Scaffold a project

```bash
uv init payments-svc            # creates pyproject.toml, .python-version, README, src/, .gitignore
cd payments-svc
uv add httpx                    # add a runtime dep → updates pyproject.toml + uv.lock + .venv
uv add --dev pytest mypy ruff   # add to the default "dev" dependency group
uv run python -c "import httpx; print(httpx.__version__)"
```

That sequence created and populated a `.venv/` you never had to activate. `uv add` resolved the
graph, wrote exact pins to `uv.lock`, and installed into the project env. This is the equivalent of
editing `pom.xml` and running `mvn install`, in one command, in milliseconds.

### `pyproject.toml`: the whole manifest in one file

```toml
[project]
name = "payments-svc"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115",
    "uvicorn[standard]>=0.34",
    "pydantic>=2.9",
    "httpx>=0.27",
]

# Dependency GROUPS (PEP 735) — Java's test/provided scopes. Not shipped to prod.
[dependency-groups]
dev = ["pytest>=8.3", "mypy>=1.13", "ruff>=0.8"]

# The BUILD BACKEND — analogous to declaring the maven-compiler / shade plugin.
# uv's own backend is fast; hatchling and setuptools are also common.
[build-system]
requires = ["uv_build>=0.8"]
build-backend = "uv_build"

# --- Tool config lives here too: one file, like a pom with plugin <configuration> ---

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
# Enable rule families: E/F=pyflakes+pycodestyle, I=import-sort (isort),
# UP=pyupgrade, B=bugbear, SIM=simplify. Replaces Checkstyle+SpotBugs+isort.
select = ["E", "F", "I", "UP", "B", "SIM"]

[tool.mypy]
python_version = "3.12"
strict = true            # the whole strict bundle: no untyped defs, no implicit Any, etc.
warn_unused_configs = true

[tool.pytest.ini_options]
testpaths = ["tests"]
```

One file holds metadata, runtime deps, dev deps, the build backend, and the config for three separate
tools. In Maven that means `<dependencies>`, `<build><plugins>`, plus `checkstyle.xml`,
`spotbugs-exclude.xml`, and `.editorconfig` scattered across the repo. Here it is `pyproject.toml`.

### Lockfiles and reproducibility

```bash
uv lock        # resolve the full transitive graph → uv.lock (exact, cross-platform, hashed)
uv sync        # make .venv EXACTLY match uv.lock (installs/removes as needed)
uv sync --frozen   # CI: fail if lockfile is stale instead of re-resolving — reproducible builds
uv tree            # mvn dependency:tree
```

`uv.lock` is your committed source of truth. It behaves like a fully-pinned BOM that also records
hashes and resolves for every platform, so a Linux CI runner and a macOS laptop install byte-identical
trees. `pyproject.toml` states intent ("fastapi>=0.115"); `uv.lock` states the fact ("fastapi==0.115.6
plus these 41 transitive packages, with sha256 hashes"). Commit both. Never hand-edit `uv.lock`; it is
generated, just as you would never hand-edit a resolved Gradle lockfile.

### Lint, format, type-check, and test via `uv run`

```bash
uv run ruff check            # lint (like Checkstyle + SpotBugs)
uv run ruff check --fix      # auto-fix the safe ones
uv run ruff format           # format (like google-java-format; replaces Black)
uv run mypy src              # static type gate (your "javac", but opt-in)
uv run pytest                # tests (ch. 30)
```

`uv run` executes the command inside the project env without an explicit `source
.venv/bin/activate`; it is `mvn exec` for arbitrary tools. The same four lines are your CI pipeline.

### The pip, poetry, and uv landscape (so you can read older repos)

| Tool | What it is | When you'll meet it |
|---|---|---|
| `pip` + `venv` | stdlib baseline: install plus isolate, manually | the lowest-level option; every tutorial; no lockfile |
| `pip-tools` | adds `requirements.txt` locking on top of pip | older repos that wanted reproducibility |
| `poetry` | first all-in-one (manifest, lock, venv), pre-2024 standard | many existing projects; slower; its own lock format |
| `uv` | Rust, all-in-one, 10–100× faster, standards-first | the 2026 default; start here |

You will still recognize `requirements.txt` and `poetry.lock` in existing code. Read them, but for new
work use `uv`; it does the jobs of pip, pip-tools, pyenv, and poetry in one binary and uses the
standardized `pyproject.toml` rather than a bespoke format.

## In practice

Consider scaffolding a FastAPI microservice from scratch using the src-layout. This is the skeleton
every new service in the book starts from.

```bash
uv init --package payments-svc      # --package gives you a src/ importable package, not a flat script
cd payments-svc
uv add "fastapi>=0.115" "uvicorn[standard]>=0.34" "pydantic>=2.9" "httpx>=0.27"
uv add --dev pytest pytest-asyncio mypy ruff
```

The resulting src-layout is the direct analogue of `src/main/java` plus `src/test/java`:

```
payments-svc/
├── pyproject.toml          # pom.xml + checkstyle.xml + .editorconfig, combined
├── uv.lock                 # the fully-pinned BOM (commit it)
├── .python-version         # pins interpreter for this dir (3.12) — like jenv
├── .venv/                  # the per-project "classpath" (gitignored, re-derivable)
├── src/
│   └── payments_svc/       # the SHIPPED package (importable name, underscores)
│       ├── __init__.py
│       ├── main.py         # FastAPI app entrypoint
│       ├── api/routes.py
│       └── domain/models.py
└── tests/
    └── test_health.py
```

```python
# src/payments_svc/main.py
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="payments-svc")


class Health(BaseModel):
    status: str
    version: str


@app.get("/health")
def health() -> Health:
    return Health(status="ok", version="0.1.0")
```

```bash
uv run uvicorn payments_svc.main:app --reload   # imports the INSTALLED package, not ./src
uv run ruff check && uv run mypy src && uv run pytest   # the full local gate
```

The src-layout matters for the same reason it does in Java. With a flat layout, `import payments_svc`
can accidentally resolve to your working directory instead of the installed package, so your tests
pass against code that was never actually packaged and break in production. The `src/` layout makes
that impossible: the only way to import `payments_svc` is via the editable install that `uv sync`
performed, so you test exactly what you ship. This is the same reason Java separates `src/main/java`
from the built artifact on the classpath, so that you never run against loose source files.

## Tiered notes

**Senior developer.** The package name (`payments_svc`, with underscores, a valid Python identifier)
and the project or distribution name (`payments-svc`, with hyphens, the PyPI name) differ on purpose,
like Maven `artifactId` versus the top-level Java package. `uv init --package` wires them correctly;
do not fight it.

**Operations and platform.** In Docker, copy `pyproject.toml` and `uv.lock` first and run `uv sync
--frozen --no-dev` as a separate layer before copying source. This is the same layer-caching technique
as copying `pom.xml` and running `mvn dependency:go-offline` before the code. `--frozen` makes the
build fail on a stale lock, which preserves reproducibility, and `--no-dev` excludes the dev group
from the runtime image, which yields a smaller image with fewer CVEs. Pin the interpreter via
`.python-version`; uv will fetch it.

**Architecture.** Standardize the four gates (`ruff check`, `ruff format --check`, `mypy`, `pytest`)
across every service and run the identical commands locally and in CI, one `uv run` invocation each,
with no per-project drift. This is your organization's equivalent of a Spring Boot parent POM: the
tooling contract that makes 40 microservices feel like one codebase. Mandate `uv.lock` in review and
`uv sync --frozen` in CI so that "works on my machine" is no longer a defensible statement.

**Applied to ML and LLM systems.** ML dependencies are heavy and platform-specific. A CUDA-built
`torch` wheel is multiple GB and version-locked against `transformers`, while your inference API needs
none of it. Do not put them in `dependencies`; split them into optional extras (PEP 621) so one repo
yields a slim serving env and a fat GPU or training env from the same locked manifest. Point uv at
NVIDIA's PyPI index for CUDA wheels, then materialize whichever env you need: `uv sync` (slim, for the
API pod) versus `uv sync --extra gpu` (fat, for the training or GPU box). The same lockfile produces
byte-identical, reproducible builds in both, which is the reproducibility you should require before
shipping a model.

```toml
[project]
name = "rerank-svc"
requires-python = ">=3.12"
dependencies = ["fastapi>=0.115", "httpx>=0.27"]   # slim serving env — no torch

[project.optional-dependencies]
gpu = [
    "torch>=2.5",                 # CUDA wheel, pulled from the index below
    "transformers>=4.46",         # version-locked against torch
    "accelerate>=1.1",
]

# Pin CUDA wheels to NVIDIA's index so they're never resolved from plain PyPI.
[[tool.uv.index]]
name = "pytorch-cu124"
url = "https://download.pytorch.org/whl/cu124"
explicit = true

[tool.uv.sources]
torch = { index = "pytorch-cu124" }
```

```bash
uv sync                 # slim: fastapi + httpx only → the lightweight inference pod
uv sync --extra gpu     # fat: + CUDA torch/transformers → the training / GPU box
```

## Senior reflexes

- For a new project, run `uv init --package`, then `uv add`. Never `pip install` into a global Python;
  this single habit prevents most dependency-hell problems.
- Run anything via `uv run` instead of activating the venv. The venv still exists; you simply stop
  managing it manually. Activation is for interactive shells, not scripts or CI.
- Adding a dependency means `uv add X`, not editing `pyproject.toml` by hand. `uv add` re-resolves and
  re-locks atomically, whereas hand-editing leaves the lock stale.
- CI uses `--frozen` everywhere (`uv sync --frozen`). If it errors, the lock is out of date, which is
  a signal rather than an inconvenience.
- One quick test for any repo: is there a committed `uv.lock` (or `poetry.lock`)? No lockfile means no
  reproducible build, so every deploy becomes unpredictable.

## Anti-patterns and gotchas

- **`pip install` with no venv active.** You have just mutated the global or system Python. The next
  project's incompatible dependency then clobbers this one, which is the exact cross-project breakage
  the JVM classpath made impossible. Fix: always `uv add`, which creates and uses `.venv` for you.
- **Treating `.venv/` like `target/`, as something to commit or carry.** It is machine-specific and
  re-derivable from the lock, so gitignore it. Committing it is like committing your local `~/.m2`.
- **Hand-editing `uv.lock`** or fixing a conflict in it. It is generated; edit `pyproject.toml` and
  re-run `uv lock`. Manual edits silently desync intent from fact.
- **Pinning every dependency to `==` in `pyproject.toml`.** That is the lockfile's job. Use ranges
  (`>=`) for intent in `pyproject.toml` and let `uv.lock` hold the exact pins. Over-pinning intent
  causes unsolvable resolutions later, much like `==`-pinning every line in a Maven BOM.
- **Flat layout combined with running from the repo root.** `import myproj` resolves to `./myproj`
  instead of the installed package, so tests pass against unpackaged code that breaks in production.
  Fix: use the src-layout.
- **Assuming `mypy` ran because the code ran.** Python executes untyped, so mypy is a separate gate,
  unlike `javac`. If CI does not run `mypy`, your type hints are decoration (ch. 10).
- **Mixing `pip install` into a `uv`-managed env.** `pip` does not update `uv.lock`, so your env
  drifts from the lockfile invisibly. Stay within `uv add` and `uv sync`.

## Practice

1. **(Microservice)** Scaffold the FastAPI `payments-svc` above with `uv init --package`. Add
   `fastapi`, `uvicorn[standard]`, `pydantic` as runtime deps and `pytest`, `mypy`, `ruff` as dev
   deps. Configure `ruff` (`select = ["E","F","I","UP","B"]`) and `mypy` (`strict = true`) in
   `pyproject.toml`. Make all four gates pass: `uv run ruff check && uv run ruff format --check &&
   uv run mypy src && uv run pytest`. Confirm `uv.lock` exists and `.venv/` is gitignored.

2. **(LLM-backed service)** Add `httpx` and write a typed client wrapping a model endpoint. Run
   `uv tree` and find every transitive dependency `httpx` pulled in. Then run `uv lock --upgrade`
   and `git diff uv.lock`, reading the diff as you would a dependency-bump PR. Which transitives moved,
   and would your `>=` ranges have allowed a major bump to slip through?

3. **(Platform)** Write a multi-stage `Dockerfile` that copies `pyproject.toml` and `uv.lock` first,
   runs `uv sync --frozen --no-dev` as a cached layer, then copies `src/`. Verify the image excludes
   `pytest`, `mypy`, and `ruff`. Compare its build time on a code-only change versus a dependency
   change, and explain why in terms of the Maven `dependency:go-offline` layer-caching pattern.

Next: [02. Pythonic Style and Idioms](02-pythonic-style.md)
