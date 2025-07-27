# 30. Testing, Packaging and Observability

In Java you reached for a framework: JUnit's `@Test`/`@BeforeEach`, Mockito's proxies, Spring's test context, Actuator's auto-wired endpoints. Python's production craft covers the same three jobs (prove it works, ship it, watch it run), but it is assembled from small, explicit pieces: `assert` plus fixtures, `monkeypatch` plus `dependency_overrides`, a hand-wired health route plus OpenTelemetry. There is less implicit machinery and more wiring you can read.

## The idea

Three disciplines turn a script into a service you can operate. Testing answers whether it does what you
claim and whether a refactor will tell you when it stops. Packaging produces a reproducible artifact someone
can deploy. Observability lets you see why it misbehaves at 3am. In Java these are
heavyweight, opinionated stacks. In Python they are libraries you compose, which means the defaults
are weaker but the control is complete. `pytest` is the near-universal choice; the rest (Docker, OpenTelemetry,
a `/health` route) you assemble yourself, and that assembly is the production skill.

---

## From Java

| Java / Spring | Python | Where it breaks |
|---|---|---|
| JUnit 5 `@Test` method in a class | plain `def test_*()` function, `assert x == y` | no class needed; pytest rewrites bare `assert` for rich failure output |
| AssertJ `assertThat(x).isEqualTo(y)` | `assert x == y` | one operator; pytest's introspection shows both sides on failure |
| `@BeforeEach` / `@AfterEach` | `@pytest.fixture` with `yield` (setup before, teardown after) | fixtures are requested by name as parameters, not lifecycle hooks |
| `@ParameterizedTest` + `@ValueSource` | `@pytest.mark.parametrize` | one decorator, inline cases, generates N distinct tests |
| Mockito `mock()` / `@MockBean` | `unittest.mock.MagicMock`, `monkeypatch` | no proxies; you patch the name where it is looked up |
| Spring `@MockBean` swaps a bean | FastAPI `app.dependency_overrides[dep] = fake` | overrides the DI callable, scoped to the test |
| Testcontainers (Java) | `testcontainers` (python pkg) | same Docker-backed real deps; identical mental model |
| Maven `package` + Jib image | `uv build` (wheel) + multi-stage Dockerfile | no Jib equivalent; you write the Dockerfile |
| Spring Boot Actuator `/actuator/health` | hand-written `@app.get("/health")` | nothing auto-wires it; roughly ten lines you own |
| Micrometer + auto-config | OpenTelemetry SDK, explicit `TracerProvider` | you initialize providers; no `@EnableXxx` |

The hardest break is the Mockito reflex. `@Mock private FooRepo repo` works because Spring
injects the mock into the bean graph. Python has no container doing that injection, so you mock by
replacing the attribute at the import site that actually uses it. Patch
`myservice.handlers.llm_client`, not `myservice.llm.llm_client`, if `handlers.py` did
`from .llm import llm_client`. Get the patch target wrong and your real code runs while the mock
sits unused. This is the single most common reason a mock does not take effect in Python.

---

## Core mechanics

### Tests are functions; `assert` is the API

```python
# test_pricing.py  — run with:  pytest
def tokens_to_cost(tokens: int, per_1k: float) -> float:
    return round(tokens / 1000 * per_1k, 4)

def test_cost_is_rounded():
    assert tokens_to_cost(1500, 0.03) == 0.045   # bare assert — no assertEquals

def test_zero_tokens_is_free():
    assert tokens_to_cost(0, 0.03) == 0.0
```

pytest rewrites `assert` so a failure shows both operands, giving AssertJ-grade diagnostics from one
keyword. For exceptions, use the context manager (the `assertThrows` analogue):

```python
import pytest

def test_rejects_negative():
    with pytest.raises(ValueError, match="must be non-negative"):
        tokens_to_cost(-1, 0.03)   # assuming the fn validated input
```

### Fixtures: `@BeforeEach`/`@AfterEach`, but composable

A fixture is a function that produces a value; tests request it by naming it as a parameter. Code
before `yield` is setup, and code after is teardown that runs even if the test fails. It is the
equivalent of a try/finally block, inverted.

```python
import pytest

@pytest.fixture
def settings():
    return {"model": "claude-haiku", "max_tokens": 256}

@pytest.fixture(scope="module")          # function | class | module | package | session
def db_pool():
    pool = open_pool()                    # SETUP — once per module
    yield pool                            # ← the value tests receive
    pool.close()                          # TEARDOWN — guaranteed

def test_uses_both(settings, db_pool):    # requested by name, like DI
    assert settings["max_tokens"] == 256
    assert db_pool.ping()
```

Scope is the lever JUnit lacks cleanly: `function` (the default, fresh per test) corresponds to `@BeforeEach`,
while `session` is one expensive setup for the whole run, such as a container or a model load. Teardown runs in
reverse request order.

### `conftest.py`: shared fixtures, zero imports

Fixtures in `conftest.py` are injected into every test in that directory tree, with no import and no base
class. It is the Spring test-context analogue: ambient and hierarchical, where a deeper file overrides a
shallower one.

```python
# tests/conftest.py
import pytest

@pytest.fixture
def anyio_backend():        # makes async tests run on asyncio (see below)
    return "asyncio"
```

### Parametrize: one test body, N cases

```python
import pytest

@pytest.mark.parametrize(
    "prompt, expected_label",
    [
        ("I love this!", "positive"),
        ("This is terrible", "negative"),
        pytest.param("meh", "neutral", id="ambiguous-meh"),     # custom test id
        pytest.param("", "neutral", marks=pytest.mark.xfail),   # known-failing case
    ],
)
def test_classify(prompt, expected_label):
    assert classify(prompt) == expected_label
```

Each row is a separate reported test (`test_classify[ambiguous-meh]`), giving the `@MethodSource`
experience without the ceremony. `pytest.param(..., marks=..., id=...)` attaches per-case marks and
names.

### Mocking: patch the name, override the dependency

`monkeypatch` (a built-in fixture) swaps attributes/env vars and auto-undoes them after the test:

```python
def test_reads_api_key(monkeypatch):
    monkeypatch.setenv("ANTHROPIC_API_KEY", "test-key")
    monkeypatch.setattr("myservice.llm.transport", FakeTransport())  # patch at use-site
    assert load_settings().api_key == "test-key"
```

`unittest.mock` gives you Mockito-style spies, with call assertions, return values, and side effects:

```python
from unittest.mock import MagicMock

def test_logs_each_call():
    sink = MagicMock()
    pipeline = Pipeline(metrics=sink)
    pipeline.run("hello")
    sink.increment.assert_called_once_with("requests")   # like Mockito verify()
```

### Async tests

Coroutines need an event loop. With pytest-asyncio in `asyncio_mode = "auto"`, any
`async def test_*` runs without a decorator. In strict mode (or FastAPI's anyio style), mark
each one:

```python
import pytest

@pytest.mark.asyncio          # auto mode: omit this; strict mode: required
async def test_streams_tokens():
    chunks = [c async for c in stream_completion("hi")]
    assert "".join(chunks).startswith("Hello")
```

### Coverage

`pytest-cov` wraps coverage.py. Fail the build under a threshold, the JaCoCo gate:

```bash
pytest --cov=myservice --cov-report=term-missing --cov-fail-under=85
```

---

## In practice

Consider a FastAPI microservice wrapping an LLM, with one endpoint that classifies text. We will test it
(mocking the model via `dependency_overrides`, with parametrized cases and an async integration test),
containerize it, and instrument it with OpenTelemetry and a health route.

### The service (recap of ch. 24 / ch. 25)

```python
# myservice/app.py
from fastapi import Depends, FastAPI, Response
from pydantic import BaseModel

class LLMClient:                              # the real dependency (calls Anthropic)
    async def classify(self, text: str) -> str: ...

def get_llm() -> LLMClient:                   # the DI seam — this is what tests override
    return LLMClient()

class Req(BaseModel): text: str
class Res(BaseModel): label: str

app = FastAPI()

@app.post("/classify", response_model=Res)
async def classify(req: Req, llm: LLMClient = Depends(get_llm)) -> Res:
    return Res(label=await llm.classify(req.text))
```

### Test it: mock the model, parametrize, go async

```python
# tests/test_classify.py
import pytest
from httpx import AsyncClient, ASGITransport
from myservice.app import app, get_llm

class FakeLLM:                                # deterministic stand-in — no network, no cost
    async def classify(self, text: str) -> str:
        return "positive" if "love" in text else "negative"

@pytest.fixture
def client():
    app.dependency_overrides[get_llm] = lambda: FakeLLM()   # ← swap the model (vs @MockBean)
    transport = ASGITransport(app=app)
    yield AsyncClient(transport=transport, base_url="http://test")
    app.dependency_overrides.clear()          # critical: leaks across tests otherwise

@pytest.mark.asyncio
@pytest.mark.parametrize(
    "text, expected",
    [("I love this", "positive"), ("awful", "negative")],
)
async def test_classify_endpoint(client, text, expected):
    async with client as c:
        resp = await c.post("/classify", json={"text": text})
    assert resp.status_code == 200
    assert resp.json() == {"label": expected}
```

`dependency_overrides[get_llm]` is the central technique: FastAPI resolves the override instead of the
real `get_llm`, so there is no API key, no latency, and no flakiness, and you assert against a deterministic
fake. Sync endpoints use `TestClient(app)`; async tests use httpx's `AsyncClient` over `ASGITransport`, which
speaks to the app in-process without a socket.

### Containerize: slim multi-stage image

`uv build` produces a wheel, and a two-stage Dockerfile keeps the runtime layer small: the builder holds the
toolchain, and the final image holds only the venv and the app.

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS builder
RUN pip install uv
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev          # reproducible deps from the lockfile

FROM python:3.12-slim AS runtime
WORKDIR /app
