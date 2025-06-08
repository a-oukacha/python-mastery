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
