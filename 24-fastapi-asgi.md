# 24. FastAPI and ASGI Fundamentals

FastAPI is comparable to Spring Boot with much of the ceremony removed. A path operation is a `@RestController` method; a Pydantic model is the `@RequestBody` DTO, its `@Valid` constraints, and its Swagger schema, all collapsed into one type hint that carries runtime meaning. The framework reads your function's annotations and from them derives parsing, validation, serialization, and OpenAPI documentation. You write the contract once, as types, and everything else is generated.

## The idea

The point to internalize coming from Java: in ch10 type hints were advisory, stripped at runtime and useful only to mypy. Here they are load-bearing. `item: Item` does more than inform the IDE; it tells FastAPI to read the request body, validate it against the Pydantic schema, reject malformed input with a 422, and document the shape in `/docs`. The annotation is the behavior.

---

## From Java

| Spring Boot | FastAPI | Note |
|---|---|---|
| `@RestController` + `@RequestMapping("/x")` | `router = APIRouter(prefix="/x")` | a module of routes |
| `@GetMapping`, `@PostMapping` | `@app.get(...)`, `@app.post(...)` | decorator on the handler |
| `@PathVariable Long id` | `id: int` (name matches `{id}`) | parsed + coerced from the path |
| `@RequestParam String q` | `q: str` (non-path scalar) | query param, typed |
| `@RequestBody @Valid Dto dto` | `dto: Dto` (Pydantic model) | parse **and** validate in one hint |
| `ResponseEntity<Out>` | `response_model=Out` | output schema + filtering |
| `ResponseEntity.status(201)` | `status_code=201` on the decorator | declared, not constructed |
| `throw new ResponseStatusException(404)` | `raise HTTPException(404, ...)` | |
| `@Valid` + Bean Validation (JSR-380) | Pydantic field constraints | validation lives in the model |
| springdoc / `springfox` (Swagger) | built-in `/docs` + `/openapi.json` | zero config, always on |
| Tomcat / Servlet container (WSGI-like) | Uvicorn (ASGI server) | async-native, not thread-per-request |
| `DispatcherServlet` | the ASGI app callable | one async entrypoint |

Where the analogy breaks: three Java reflexes mislead you.

1. Type hints are cosmetic (ch10). Not here. A wrong annotation does not fail a linter; it changes what the endpoint does at runtime. `price: float` coerces `"19.99"` to a float and rejects `"abc"` with a 422, all because of one word.
2. Thread-per-request, where blocking is fine. Spring MVC gives every request its own thread, so a blocking JDBC call only stalls that thread. ASGI runs one event loop; a blocking call in an `async def` route stalls every concurrent request (ch21). The async model is a different contract, not a faster Tomcat.
3. Validation is a separate layer. In Spring you wire `@Valid`, a `Validator`, and a DTO separately. In FastAPI the DTO is the validator, so there is no separate annotation to forget.

---

## Core mechanics

### Path operations: the decorator carries the contract

```python
from fastapi import FastAPI

app = FastAPI(title="Inference Gateway", version="1.0.0")


@app.get("/health")
async def health() -> dict[str, str]:
    return {"status": "ok"}
```

`@app.get("/health")` registers `health` as the handler for `GET /health`. The return value is JSON-serialized automatically, with no `ResponseEntity` and no `ObjectMapper`. Run it:

```bash
uvicorn main:app --reload     # main.py, the `app` object; --reload for dev
# INFO: Uvicorn running on http://127.0.0.1:8000
```

### Path, query, and body params, distinguished by where the name appears

```python
from typing import Annotated
from fastapi import FastAPI, Path, Query
from pydantic import BaseModel

app = FastAPI()


class Item(BaseModel):
    name: str
