# 25. Dependency Injection and App Structure

In Spring, a container finds your beans through a classpath scan, constructs them by reflection, and injects them with proxies. The process is invisible, global, and singleton by default. FastAPI's `Depends` performs the same job without any of that machinery. A dependency is a callable you name in a parameter, resolved once per request and wired by you. There is no container, no `@Component`, and no proxies. The testing story, built on `dependency_overrides`, is also unusually direct.

## The idea

Dependency injection answers one question: how does a route handler get the things it needs, such as a database session, an LLM client, the current user, or the settings, without constructing them itself? In FastAPI the answer is a parameter annotation. You write `db: Annotated[Session, Depends(get_session)]` and FastAPI calls `get_session()` for you on every request, then hands the result to your function.

That is the whole model. A dependency is any callable: a function, an `async` function, or a class. FastAPI inspects your handler's signature, sees the `Depends(...)` markers, and resolves them recursively, because dependencies can themselves declare dependencies. It caches each one for the duration of the request and injects the results. There is no global object graph wired at startup. The graph is your function signatures, resolved fresh on each request.

This is constructor injection done per request and made explicit. For a Java engineer the advantage is that the wiring is readable in the code that uses it, and that swapping a real dependency for a fake in a test is one dictionary assignment rather than a `@MockBean` profile.

---

## From Java

| Spring / Spring Boot | FastAPI | Note |
|---|---|---|
| `@Autowired` field / constructor param | `param: Annotated[T, Depends(provider)]` | injection point is the parameter |
| `@Component` / `@Service` / `@Repository` | a plain class or function | nothing marks it "injectable"; you just `Depends` it |
| `@Bean` in a `@Configuration` | a provider function (`get_session`, `get_settings`) | the function *is* the bean definition |
| `@Autowired` resolved by **type** | resolved by the **callable** you pass to `Depends` | by reference, not by type-scanning |
| Singleton scope (default) | per-request (default); cached within one request | `@lru_cache` or `lifespan` for singletons |
| `@MockBean` / test profile | `app.dependency_overrides[real] = fake` | a dict swap, no framework profile |
| `@PreDestroy` / `try/finally` in bean | `yield` dependency with `finally` teardown | ch.18, generator-based lifecycle |
| `ApplicationContext` (global container) | *no container* | the signature graph is the "context" |
| Classpath scanning at startup | nothing scanned | dependencies discovered per-signature, lazily |

**Where it breaks.** Three reflexes will trip you:

1. There is no singleton by default. A `Depends(LLMClient)` constructs a new `LLMClient` per
   request. In Spring you would never think about this, because beans are singletons. In FastAPI you
   must make something a singleton deliberately, either with `@lru_cache` on the provider or by
   building it once in `lifespan` and storing it on `app.state`. Treat every plain provider as
   request-scoped until you prove otherwise.
2. There is no type-based resolution. Spring sees `UserRepository` and finds the one bean implementing
   it. FastAPI resolves by the callable you write inside `Depends(...)`. Two providers returning the
   same type do not collide and are not interchangeable: the identity is the function, not the type.
3. You wire it, and nothing scans. There is no component scan and no auto-discovery. If a dependency
   is not named in a signature, directly or transitively, it never runs. This requires more typing. It
   is also why you can read a handler and know exactly what it touches.

Pure-Python DI containers exist (`dependency-injector`, `punq`, `wireup`). You rarely need one for a
FastAPI service, because `Depends` covers request-scoped wiring and `lifespan` covers app-scoped
singletons. Reach for a container only when DI must span non-FastAPI code such as CLI jobs or workers
sharing one graph.

---

## Core mechanics

A dependency is a callable, and `Depends` marks where its result is injected. The modern 3.12 style is
`Annotated[ReturnType, Depends(provider)]`. The type is real, so your IDE and mypy see it, while the
`Depends` rides in the metadata.

```python
from typing import Annotated
from fastapi import Depends, FastAPI, Query

app = FastAPI()

# 1) A function dependency: shared pagination params, reused across many routes.
def pagination(
    skip: int = Query(0, ge=0),
    limit: int = Query(20, ge=1, le=100),
) -> dict[str, int]:
    return {"skip": skip, "limit": limit}

# Name the dependency once, reuse the alias everywhere.
Pagination = Annotated[dict[str, int], Depends(pagination)]

@app.get("/items")
def list_items(page: Pagination):
    return {"page": page}  # ?skip=40&limit=10  ->  {"page": {"skip": 40, "limit": 10}}
```

Because a dependency's own parameters are parsed by FastAPI too, `pagination` pulls `skip` and `limit`
straight from the query string, and the validation, defaults, and OpenAPI documentation follow
automatically.

**Classes as dependencies.** A class is a callable, since calling it runs `__init__`, so `Depends(Repo)`
constructs one. This is the closest analogue to a Spring `@Repository`:

```python
class CommonQuery:
    def __init__(self, q: str | None = None, page: Pagination = ...):
        self.q = q
        self.page = page

# Annotated[CommonQuery, Depends(CommonQuery)] -> the class is both the type and the provider.
CommonDep = Annotated[CommonQuery, Depends(CommonQuery)]
```

**Sub-dependencies** are dependencies that depend on other dependencies. FastAPI resolves the whole
tree and caches each node per request, so calling the same dependency in three places runs it once:

```python
def get_settings() -> "Settings": ...            # leaf
def get_db(s: Annotated["Settings", Depends(get_settings)]): ...   # needs settings
def get_user(db: Annotated["Session", Depends(get_db)]): ...       # needs db
# get_settings runs ONCE for a request even though both get_db and a handler ask for it.
```

**`yield` dependencies** provide setup and teardown, the FastAPI idiom for a request-scoped resource
(ch.18). Code before `yield` is setup, and the `finally` block runs after the response is sent:

```python
from collections.abc import Iterator
from sqlalchemy.orm import Session, sessionmaker

SessionLocal = sessionmaker(...)  # configured at import / lifespan

def get_session() -> Iterator[Session]:
    db = SessionLocal()
    try:
        yield db                 # <- injected value
    finally:
        db.close()               # <- teardown, guaranteed, even on exception

SessionDep = Annotated[Session, Depends(get_session)]
```

**Dependencies that only run for side effects**, such as an auth gate or a rate limit, attach at the
decorator or router level and inject no value:

```python
def verify_api_key(x_key: Annotated[str, Header()]) -> None:
    if x_key != "expected":
        raise HTTPException(401, "bad key")

@app.get("/admin", dependencies=[Depends(verify_api_key)])   # runs; result discarded
def admin(): ...
```

---

## In practice

Consider an LLM inference microservice. A handler needs the current user for authentication, an LLM
client, a repository backed by a request-scoped database session, and the settings. All four are wired
through `Depends`, with `yield` for the session and a singleton LLM client built once.

```python
# settings.py
from functools import lru_cache
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env")
    llm_base_url: str = "http://vllm:8000/v1"
    llm_api_key: str = "dev"
    database_url: str = "postgresql+psycopg://app:app@db/app"

@lru_cache  # built once per process -> this is how you get a "singleton bean"
def get_settings() -> Settings:
    return Settings()

SettingsDep = Annotated[Settings, Depends(get_settings)]
```

```python
# deps.py
from typing import Annotated, Iterator
from fastapi import Depends, Header, HTTPException
from openai import OpenAI
from sqlalchemy.orm import Session, sessionmaker
from .settings import SettingsDep, get_settings

# --- LLM client: one per process, NOT per request (constructing it is expensive) ---
@lru_cache
def get_llm_client() -> OpenAI:
    s = get_settings()
    return OpenAI(base_url=s.llm_base_url, api_key=s.llm_api_key)

LLMDep = Annotated[OpenAI, Depends(get_llm_client)]

# --- DB session: per request, yield-based teardown ---
_SessionLocal = sessionmaker()  # bound to engine in lifespan

def get_session(s: SettingsDep) -> Iterator[Session]:
    db = _SessionLocal()
    try:
        yield db
        db.commit()              # commit on success
    except Exception:
        db.rollback()            # roll back on any handler error
        raise
    finally:
        db.close()

SessionDep = Annotated[Session, Depends(get_session)]

# --- Repository: depends on the session (sub-dependency) ---
class PromptRepository:
    def __init__(self, db: SessionDep):
        self.db = db
    def save(self, user_id: str, prompt: str, completion: str) -> None:
        self.db.add(LogRow(user_id=user_id, prompt=prompt, completion=completion))

RepoDep = Annotated[PromptRepository, Depends(PromptRepository)]

# --- Auth: reusable across every protected route ---
class User:
    def __init__(self, id: str): self.id = id

def current_user(authorization: Annotated[str, Header()]) -> User:
    if not authorization.startswith("Bearer "):
        raise HTTPException(401, "missing bearer token")
    return User(id=decode(authorization.removeprefix("Bearer ")))  # decode = your JWT logic

UserDep = Annotated[User, Depends(current_user)]
```

```python
# routers/chat.py — routers -> services -> repositories layering
from fastapi import APIRouter, BackgroundTasks
from .deps import LLMDep, RepoDep, UserDep, SettingsDep

router = APIRouter(prefix="/chat", tags=["chat"])

@router.post("/")
def complete(
    body: ChatRequest,
    user: UserDep,           # auth gate + identity
    llm: LLMDep,             # singleton client, injected
    repo: RepoDep,           # repo (which pulled in the session, which pulled in settings)
    settings: SettingsDep,
    tasks: BackgroundTasks,  # injected like any dependency; runs AFTER response
) -> ChatResponse:
    out = ChatService(llm, settings).complete(body.messages)   # thin handler -> service
    tasks.add_task(repo.save, user.id, body.text, out)         # persist off the hot path
    return ChatResponse(text=out)
```

The handler reads as a dependency manifest. The signature shows that it needs an authenticated user,
an LLM, a repository, settings, and a background-task queue. The session lifecycle is invisible at the
call site but guaranteed by the `yield` provider. `BackgroundTasks` is itself dependency-injected and
merges tasks declared anywhere in the tree.

**Architecture.** Keep handlers thin: parse, delegate, return. Put the LLM orchestration in a
`ChatService`, a plain class taking its dependencies as constructor arguments, and put persistence
behind the `Repository`. `Depends` wires the outermost layer, the handler, while the service and
repository below are ordinary Python objects you can construct and unit-test with no FastAPI involved.
The DI boundary is the HTTP edge, not your whole codebase.

---

## Tiered notes

**Senior developer.** Define each dependency once and export an `Annotated` alias such as `SessionDep`
or `UserDep`. Routes then read `db: SessionDep` instead of repeating `Annotated[Session, Depends(...)]`
everywhere, which avoids repetition and makes the alias the single place to change the provider. Prefer
`Annotated[...]` over the legacy `db: Session = Depends(...)` default-value form. The `Annotated` style
keeps the type honest, works as a reusable alias, and is the documented 3.10 and 3.12 idiom. Remember
per-request caching: ask for the same dependency in five places and it runs once. Disable it with
`Depends(provider, use_cache=False)` only when you genuinely need a fresh instance each time.

**Operations and platform.** Singletons are your responsibility. A bare `Depends(OpenAI)` opens a new
client, and a new connection pool, per request, which causes a latency and file-descriptor leak under
load. Build expensive, stateful things once: use `@lru_cache` on the provider, or construct in
`lifespan` and store on `app.state`, then have the provider read it back. Bind your SQLAlchemy engine
and `sessionmaker` in `lifespan` so the pool is created at startup and disposed at shutdown.
`yield` teardown runs after the response, so connection return to the pool is automatic, but only if
you actually `yield` the session rather than returning it.

**Architecture.** The dependency graph is your architecture diagram. Layer it so that handlers depend
on services, services on repositories, repositories on the session, and everything on settings. Because
resolution is by callable rather than by type, you can run two implementations side by side, such as a
real `PromptRepository` and an in-memory one, without interface ambiguity. Defining the seam as a
`Protocol` (ch.14) keeps the substitution honest and mypy-checked. There is no global container to
reason about: the cost of a request's object graph is visible in the signatures it touches.

**Applied to ML and LLM systems.** Inject the LLM client through `Depends` so every route shares one
configured client, then, in evaluation and CI, swap it for a deterministic fake with
`dependency_overrides`. That makes LLM-backed endpoints testable with no network, no token cost, and no
nondeterminism, because the seam is the provider function rather than the model.

```python
from typing import Annotated, Protocol
from fastapi import Depends, FastAPI
from fastapi.testclient import TestClient

class LLMClient(Protocol):                       # the seam: real client + fake both satisfy it
    def complete(self, prompt: str) -> str: ...

def get_llm() -> LLMClient: ...                  # prod: build/return the real configured client

app = FastAPI()

@app.post("/summarize")
def summarize(text: str, llm: Annotated[LLMClient, Depends(get_llm)]) -> dict[str, str]:
    return {"summary": llm.complete(f"Summarize: {text}")}

class FakeLLM:                                    # deterministic stub for eval/CI
    def complete(self, prompt: str) -> str:
        return "FIXED-SUMMARY"

def test_summarize_is_deterministic():
    app.dependency_overrides[get_llm] = lambda: FakeLLM()
    try:
        r = TestClient(app).post("/summarize", params={"text": "long article"})
        assert r.json()["summary"] == "FIXED-SUMMARY"   # no model call, no flakiness
    finally:
        app.dependency_overrides.clear()                # overrides leak across tests otherwise
```

---

## Senior reflexes

- When a handler needs something, do not construct it. Add a parameter
  `x: Annotated[T, Depends(...)]`. Constructing a client or session inside a handler indicates that you
  skipped DI.
- For an expensive or stateful dependency, make it a singleton with `@lru_cache` on the provider or by
  building it in `lifespan`. The default per-request behavior is fine for cheap, stateless dependencies
  only.
- For a resource that must be cleaned up, use a `yield` dependency with `finally` (ch.18). For
  sessions, file handles, spans, and locks, set up before `yield` and tear down after.
- For a cross-cutting gate such as authentication or a rate limit that injects no value, put it in
  `dependencies=[Depends(...)]` on the route, router, or app. It runs for effect and the result is
  discarded.
- When a test needs a fake, reach for `app.dependency_overrides` rather than monkeypatching.
- When the same value is needed in a handler and a sub-dependency, `Depends` it in both, because
  caching deduplicates the call.

---

## Anti-patterns and gotchas

- **Expecting a singleton by default.** `Depends(SomeClient)` builds a new instance per request. Coming
  from Spring you will assume one shared bean and instead leak connections. To fix it, apply
  `@lru_cache` to the provider or build it in `lifespan`.
- **Returning instead of yielding a resource.** `def get_session(): return SessionLocal()` has no
  teardown, so the session never closes and the pool drains. To fix it, `yield` it inside `try/finally`.
- **Constructing dependencies inside the handler.** `db = SessionLocal()` in the body bypasses DI: no
  caching, no teardown, and, worst of all, no way to override it in tests. To fix it, inject it.
- **Calling `Settings()` at import time everywhere.** This re-reads the environment and `.env` on each
  call and cannot be overridden per test. To fix it, use a `get_settings()` provider behind
  `@lru_cache`, injected as a dependency.
- **Reaching for a DI container reflexively.** You do not need `dependency-injector` for a FastAPI
  service, because `Depends` and `lifespan` cover request and app scope. Add a container only when
  non-FastAPI code must share the graph.
- **Fat handlers.** Putting LLM or database orchestration in the path function couples HTTP to logic
  and resists unit testing. To fix it, use a thin handler that delegates to a service and a repository.
- **Forgetting that `dependency_overrides` is a plain dict.** Overrides set in one test leak into the
  next. To fix it, call `app.dependency_overrides.clear()` in teardown, or use a fixture that restores
  it.

---

## Practice

1. **Wire the inference service.** Build the `/chat` route above end to end: `get_settings`
   (pydantic-settings with `@lru_cache`), a `yield`-based `get_session`, a `PromptRepository` depending
   on the session, a singleton `get_llm_client`, and a `current_user` auth dependency. Verify with a
   print in each `finally` that teardown runs after the response, and that `get_settings` runs once per
   request even though three dependencies ask for it.

2. **Swap real for fake in tests.** Write a `pytest` test for `/chat` that overrides `get_llm_client`
   with a stub returning a canned completion and `get_session` with an in-memory SQLite session, using
   `app.dependency_overrides`. Confirm the real vLLM client and real database are never touched, then
   call `app.dependency_overrides.clear()` in teardown. Contrast in a comment with what the Spring
   equivalent, `@MockBean` plus a test profile, would require (ch.30).

   ```python
   from fastapi.testclient import TestClient
   def fake_llm():  # matches get_llm_client's signature/return type
       class Stub:  # duck-typed; a Protocol (ch.14) would make this checked
           def complete(self, msgs): return "canned"
       return Stub()

   def test_chat_overrides():
       app.dependency_overrides[get_llm_client] = fake_llm
       app.dependency_overrides[get_session] = lambda: iter([FakeSession()])
       try:
           r = TestClient(app).post("/chat/", json={"text": "hi"},
                                    headers={"authorization": "Bearer t"})
           assert r.json()["text"] == "canned"
       finally:
           app.dependency_overrides.clear()
   ```

3. **Define the repository seam as a Protocol.** Refactor `PromptRepository` behind a `Protocol`
   (ch.14: `class Repo(Protocol): def save(...) -> None: ...`) and provide two implementations, one
   Postgres-backed and one in-memory. Inject the chosen one through a provider, and prove that mypy
   rejects an implementation that drops a method. This is type-checked DI without a container.

Next: [26. Data Access: SQL and NoSQL](26-data-access.md)
