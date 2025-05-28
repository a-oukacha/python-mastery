# 13. Data Classes, Named Tuples and Pydantic

## The idea

Python gives you a spectrum of data class builders, not one `record`. At one end are `namedtuple` and `@dataclass`, which are low-cost, validation-free containers for trusted internal data. At the other end is Pydantic v2, a runtime parse-and-validate engine for the boundary, where untrusted data (API bodies, LLM JSON, config files) crosses into your domain. The senior skill is not deciding which one is best; it is knowing where the boundary is and reaching for the right tool on each side of it.

A Java engineer's instinct is to pick one modeling primitive and use it everywhere. In Python that misfires twice: you reach for the heavy validating type where a plain dataclass would do, paying a runtime tax on data you control, or, worse, you trust a bare dataclass with data from outside your process and skip validation. One rule organizes this whole chapter: use `@dataclass` for structure you own, and Pydantic for data you do not.

This is the implementation companion to [LLM patterns ch.03, Structured Generation](../../llm-architecture-patterns-home/patterns/03-structured-generation.md). That chapter argues why the model's output must be validated at the boundary; this is the Pydantic model that is that boundary.

---

## From Java

| Java / Spring | Python | Notes |
|---|---|---|
| `record Point(int x, int y)` | `class Point(NamedTuple)` or `@dataclass(frozen=True)` | immutable value object; both auto-generate `__init__`/`__eq__`/`__repr__` |
| Lombok `@Data` / `@Value` | `@dataclass` | boilerplate killer; `@Value` ≈ `frozen=True` |
| `record` with compact constructor | `@dataclass` + `__post_init__` | derived fields & cheap invariants after init |
| Bean Validation `@NotNull @Min(0) @Email` | Pydantic `Field(...)` constraints + validators | declarative constraints, but **enforced at runtime on every parse** |
| Jackson `objectMapper.readValue(json, T.class)` | `Model.model_validate_json(json)` | deserialize **and** validate in one step |
| `@Valid @RequestBody Dto dto` (Spring MVC) | FastAPI param typed as a Pydantic model (ch.24) | validation wired into the request lifecycle |
| `@ConfigurationProperties` | `pydantic_settings.BaseSettings` | typed config from env/`.env`/secrets |
| `objectMapper.writeValueAsString(obj)` | `model.model_dump_json()` | serialize back out |

The way to summarize it: Pydantic is Jackson, Bean Validation, and Java records fused into one class. In Spring those are three separate layers (a record, `@Valid` annotations, and a Jackson `ObjectMapper`); a Pydantic model is all three at once. It declares the shape, owns the constraints, and handles (de)serialization.

### Where it breaks

- **Type hints on a `@dataclass` are not enforced.** `@dataclass class P: x: int` accepts `P("nope")` silently. Annotations are read to discover field names, but they are never checked. A Java developer reads `x: int` as `final int x` with a guarantee; there is none. Pydantic is what turns the hint into a runtime check.
- **No `final` or `record` immutability by default.** `@dataclass` is mutable unless you pass `frozen=True`. The closest thing to a Java `record` is `@dataclass(frozen=True, slots=True)` or a `NamedTuple`.
- **The mutable-default trap has no Java equivalent.** `def f(items=[])` and a field `tags: list = []` share one list across all instances. Java's `new ArrayList<>()` runs per construction; Python's default expression runs once, at class-definition time. Every Java developer hits this once.

---

## Core mechanics

### 1. Named tuples: immutable records, tuple under the hood

`typing.NamedTuple` is the modern, annotated form. Instances are tuples: immutable, hashable, unpackable, comparable, and cheap.

```python
from typing import NamedTuple

class Coordinate(NamedTuple):
    lat: float
    lon: float
    label: str = ""          # defaults allowed (trailing only, like Java varargs ordering)

    def __str__(self) -> str:
        return f"{self.lat:.4f}, {self.lon:.4f}"

paris = Coordinate(48.8566, 2.3522, "Paris")
print(paris)                 # 48.8566, 2.3522
print(paris.lat)             # 48.8566   — by name
print(paris[0])              # 48.8566   — by position (it's a tuple)
lat, lon, _ = paris          # unpacks like a tuple
print(paris._asdict())       # {'lat': 48.8566, 'lon': 2.3522, 'label': 'Paris'}
print(paris._replace(label="Paris, FR"))   # new instance; original untouched
print(Coordinate._fields)    # ('lat', 'lon', 'label')

# Immutable: this raises AttributeError
# paris.lat = 0.0
```

The classic `collections.namedtuple('Coordinate', 'lat lon')` factory still exists for quick throwaways, but the `typing.NamedTuple` class body gives you annotations, methods, and docstrings. Use it for a frozen value object with tuple semantics (dict keys, set members, sortable rows).

### 2. `@dataclass`: the workhorse for internal structure

```python
from dataclasses import dataclass, field

@dataclass(slots=True, order=True)
class Document:
    doc_id: str
    text: str
    score: float = 0.0
    tags: list[str] = field(default_factory=list)   # ← the fix for the mutable-default trap

d1 = Document("d-1", "hello world", score=0.9)
d2 = Document("d-2", "goodbye", score=0.4)
print(d1)                       # Document(doc_id='d-1', text='hello world', score=0.9, tags=[])
print(d1 == Document("d-1", "hello world", score=0.9))   # True — value equality, free
print(sorted([d1, d2]))         # order=True generates __lt__ etc. (compares field-by-field)
d1.tags.append("kb")            # mutable by default — no error
```

**The mutable-default trap, made concrete.** This is the most common dataclass bug:

```python
@dataclass
class Bad:
    tags: list[str] = []                          # 🚩 raises ValueError at definition (dataclass guards this)

# but the trap survives silently in plain functions:
def add(item, bucket=[]):                          # default list created ONCE
    bucket.append(item); return bucket
print(add("a"), add("b"))                          # ['a'] ['a', 'b']  ← shared state!

@dataclass
class Good:
    tags: list[str] = field(default_factory=list)  # ✅ runs once PER instance (see ch.07)
```

`field()` is your per-field control surface. It resembles Bean Validation or Jackson annotations, but it governs behavior rather than validation:

| `field(...)` option | Meaning | Java analog |
|---|---|---|
| `default=` / `default_factory=` | scalar default / fresh-per-instance default | `= 0` / `new ArrayList<>()` |
| `init=False` | not a constructor arg (set in `__post_init__`) | derived field |
| `repr=False` | hide from `__repr__` (secrets) | `@ToString.Exclude` |
| `compare=False` | exclude from `__eq__`/ordering | none |
| `kw_only=True` | force keyword-only in `__init__` | builder-style |

`__post_init__` runs after the generated `__init__`, for derived fields and cheap invariants, not heavy validation, which is Pydantic's job:

```python
@dataclass
class TokenBudget:
    prompt_tokens: int
    completion_tokens: int
    total: int = field(init=False)          # computed, not passed in

    def __post_init__(self) -> None:
        if self.prompt_tokens < 0:
            raise ValueError("prompt_tokens must be ≥ 0")
        self.total = self.prompt_tokens + self.completion_tokens

print(TokenBudget(100, 40))     # TokenBudget(prompt_tokens=100, completion_tokens=40, total=140)
```

Decorator flags worth memorizing:

- `frozen=True` makes the instance immutable; assigning a field raises `FrozenInstanceError`. It also makes the instance hashable.
- `slots=True` stores fields in `__slots__` with no per-instance `__dict__`, which means less memory, faster attribute access, and no accidental stray attributes (closer to a Java field set). Available in Python 3.10+ via the flag.
- `order=True` generates `__lt__`/`__le__`/`__gt__`/`__ge__`, field-by-field, like a Java `Comparable`.
- `kw_only=True` makes all fields keyword-only.

```python
@dataclass(frozen=True, slots=True)
class ModelId:
    provider: str
    name: str

mid = ModelId("anthropic", "claude-opus-4-8")
# mid.name = "x"                # FrozenInstanceError
config = {mid: 1.0}             # hashable because frozen — usable as a dict key
```

### 3. Pydantic v2: validation at the boundary

`@dataclass` describes; Pydantic enforces. Subclass `BaseModel` and the type hints become runtime constraints. This is verified against Pydantic v2, whose API differs heavily from v1: `model_validate`, `field_validator`, and `ConfigDict` are all v2 spellings.

```python
from datetime import datetime
from typing import Self
from pydantic import (
    BaseModel, Field, ConfigDict, ValidationError,
    field_validator, model_validator, computed_field,
)

class ExtractedInvoice(BaseModel):
    model_config = ConfigDict(extra="forbid", frozen=True)   # reject unknown keys; immutable result

    invoice_number: str = Field(min_length=1)
    total: float = Field(gt=0)                                 # > 0
    currency: str = Field(pattern=r"^[A-Z]{3}$")              # constrained string
    line_item_total: float = Field(gt=0)
    issued_at: datetime                                        # parses ISO-8601 strings → datetime

    @field_validator("currency")
    @classmethod
    def known_currency(cls, v: str) -> str:                    # per-field semantic check
        if v not in {"EUR", "USD", "GBP"}:
            raise ValueError(f"unsupported currency {v!r}")
        return v

    @model_validator(mode="after")                            # cross-field invariant
    def totals_match(self) -> Self:
        if abs(self.total - self.line_item_total) > 0.01:
            raise ValueError("total must equal sum of line items")
        return self

    @computed_field                                           # serialized but not an input
    @property
    def is_large(self) -> bool:
        return self.total >= 10_000
```

The three operations you actually call:

```python
raw = '{"invoice_number":"INV-7","total":120.5,"currency":"EUR",' \
      '"line_item_total":120.5,"issued_at":"2026-06-14T10:00:00Z"}'

inv = ExtractedInvoice.model_validate_json(raw)   # parse JSON str → validated object (Jackson + @Valid)
print(inv.issued_at.year)                         # 2026  — string was coerced to datetime
print(inv.is_large)                               # False
print(inv.model_dump())                           # → dict (incl. computed_field)
print(inv.model_dump_json())                      # → JSON str

# From an already-parsed dict (e.g. a tool_use payload):
inv2 = ExtractedInvoice.model_validate({"invoice_number": "INV-8", "total": 9, "currency": "EUR",
                                        "line_item_total": 9, "issued_at": "2026-01-01T00:00:00Z"})
```

When validation fails, you get a structured, multi-error report rather than a stack trace:

```python
try:
    ExtractedInvoice.model_validate(
        {"invoice_number": "", "total": -5, "currency": "xx",
         "line_item_total": 5, "issued_at": "nope"})
except ValidationError as e:
    print(e.errors())            # list of dicts: loc, msg, type, input — ideal for a 422 response body
```

The `field_validator` modes are as follows: `mode="before"` runs on raw input (to coerce or clean an unusual LLM date format), and `mode="after"` (the default) runs on the typed value. `model_validator(mode="after")` is where cross-field invariants live, the part [LLM ch.03](../../llm-architecture-patterns-home/patterns/03-structured-generation.md) calls the anti-corruption layer: JSON Schema guarantees shape, but only this enforces that `total` equals the sum of line items.

### 4. Generate a JSON Schema from the model

Pydantic emits the JSON Schema that drives strict structured output. It is one source of truth for both the prompt's schema and the validator (see ch.03's anti-pattern of "schema and prompt drifting apart"):

```python
schema = ExtractedInvoice.model_json_schema()   # → dict, feed to the LLM API's response_format / tool input_schema
```

---

## In practice: an LLM extraction endpoint

The domain is an extraction service that turns a free-text invoice into a validated record. Pydantic is the structured-output schema at the model boundary, and a `@dataclass` carries internal pipeline state that never leaves the process. This is the division of labor the whole chapter is about.

```python
from dataclasses import dataclass, field
from pydantic import BaseModel, Field, ValidationError

# ── BOUNDARY: untrusted LLM JSON → validated domain object ──────────────────
class InvoiceExtraction(BaseModel):
    """The structured-output schema. Its JSON Schema is sent to the model;
    its validators are the anti-corruption layer (LLM patterns ch.03)."""
    invoice_number: str = Field(min_length=1)
    total: float = Field(gt=0)
    currency: str = Field(pattern=r"^[A-Z]{3}$")
    confidence: float = Field(ge=0, le=1)

# ── INTERNAL: trusted, mutable pipeline state — a plain dataclass ───────────
@dataclass(slots=True)
class ExtractionRun:
    request_id: str
    raw_input: str
    attempts: int = 0
    errors: list[str] = field(default_factory=list)      # default_factory — never []
    result: InvoiceExtraction | None = None

def run_extraction(run: ExtractionRun, model_json: str, *, max_attempts: int = 3) -> ExtractionRun:
    """Bounded repair loop — exactly LLM ch.03's pattern."""
    run.attempts += 1
    try:
        run.result = InvoiceExtraction.model_validate_json(model_json)   # shape + semantics in one call
    except ValidationError as e:
        run.errors.append(str(e))
        if run.attempts >= max_attempts:
            raise RuntimeError(f"extraction failed after {run.attempts} attempts") from e
        # ...re-prompt the model with e.errors() appended, then recurse
    return run

run = ExtractionRun(request_id="req-42", raw_input="Invoice INV-7, total €120.50 ...")
run = run_extraction(run, '{"invoice_number":"INV-7","total":120.5,"currency":"EUR","confidence":0.97}')
print(run.result.total, run.attempts)        # 120.5 1
```

The reason to split them is that `InvoiceExtraction` pays for validation because the data is untrusted; it parses the model's JSON. `ExtractionRun` is your own bookkeeping: mutable, never serialized, and never validated. Wrapping it in `BaseModel` would tax every field assignment in the hot loop for no safety, while leaving `InvoiceExtraction` a `@dataclass` would silently accept a `total` of `-5` from a hallucinating model. In FastAPI (ch.24), `InvoiceExtraction` doubles as the response model; the framework calls `model_validate`/`model_dump` and turns `ValidationError` into a `422` for you.

---

## Tiered notes

**Senior developer.** Use `typing.NamedTuple` for small immutable value objects (dict keys, set members, sortable rows), `@dataclass` for internal structure with behavior, and Pydantic only at the boundary. Do not subclass `BaseModel` for objects that never cross a trust boundary, because you pay Rust-core validation per construction for data you control. Use `dataclasses.replace(obj, field=new)` to "modify" a frozen dataclass, which returns a copy, much like mutating a Java record. Apply `field(repr=False)` to secrets so they do not leak into logs.
