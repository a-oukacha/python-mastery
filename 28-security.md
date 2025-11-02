# 28. Security: OAuth2, JWT, OIDC

In Spring, security is a filter chain you configure once and a `SecurityContext` the framework threads through every request invisibly. In FastAPI there is no such chain. Security consists of dependencies you compose per route. The token validator is a `Depends(...)`, the scope check is a `Security(...)`, and the current user is a function return value. There is less framework and more of your own code. The benefit is that each route's security is readable in the route itself.

## The idea

Keep two questions separate:

- **Authentication (authN):** who are you? This is a verified identity, such as a validated token or a session.
- **Authorization (authZ):** what may you do? These are the permissions, scopes, and roles attached to that identity.

The modern shape for a microservice is as follows. A client gets a bearer token, a signed JWT, from an
Identity Provider (IdP) via an OAuth2 flow. Your service validates the signature and claims on every
request and checks scopes before acting. You almost never mint tokens yourself; instead you delegate to
Keycloak, Auth0, or Entra and validate their JWTs via JWKS. Your job is the resource server, not the
authorization server.

---

## From Java

| Spring Security | FastAPI | Where it breaks |
|---|---|---|
| `SecurityFilterChain` bean, global config | Per-route `Depends`/`Security` | No global chain; an unprotected route is one you forgot to add the dependency to |
| `@PreAuthorize("hasAuthority('SCOPE_x')")` | `Security(get_current_user, scopes=["x"])` | Scope check is explicit code in a dependency, not an AOP annotation |
| `SecurityContextHolder.getContext()` | the dependency's return value (the user) | No thread-local context; you receive the user as a function arg |
| `JwtDecoder` + `issuer-uri` autoconfig | `PyJWKClient` + `jwt.decode(...)` you wire | No autoconfig; you fetch JWKS and call decode yourself |
| `BCryptPasswordEncoder` | `bcrypt` / `argon2-cffi` | Same algorithms, but **you** pick and configure the library |
| `WebSecurityConfigurer` ordering bugs | linear, explicit dependency list | The whole class of "filter order" bugs disappears |

**Where it breaks the hardest.** Spring's filter chain is deny-by-default once configured, so a
misconfigured matcher is the bug. FastAPI is allow-by-default: a route with no security dependency is
wide open and nothing warns you. There is no global "require auth everywhere" switch unless you build
one, which is a router-level dependency described below. Treat every new route as unprotected until you
have attached the dependency.

---

## Core mechanics

### Password hashing: never store plaintext, never use SHA or MD5

Passwords are hashed with a slow, salted, memory-hard function: either `bcrypt`, which is well
established, or `argon2`, the winner of the Password Hashing Competition and preferred for new systems.
The salt is generated and stored inside the hash string, so you do not manage it.

```python
import bcrypt

def hash_password(plain: str) -> str:
    # bcrypt has a 72-byte input limit; encode + salt are handled for you
    return bcrypt.hashpw(plain.encode(), bcrypt.gensalt(rounds=12)).decode()

def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode(), hashed.encode())

h = hash_password("hunter2")
print(h[:7])                       # $2b$12$  ← algo + cost + salt embedded
print(verify_password("hunter2", h))   # True
print(verify_password("wrong", h))     # False
```

For argon2 (`pip install argon2-cffi`):

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher()                       # sane modern defaults
hashed = ph.hash("hunter2")                 # $argon2id$v=19$m=65536,t=3,p=4$...
try:
    ph.verify(hashed, "hunter2")            # raises on mismatch, returns True on match
    if ph.check_needs_rehash(hashed):       # cost params bumped? re-hash on next login
        hashed = ph.hash("hunter2")
except VerifyMismatchError:
    print("bad password")
```

### JWT: structure, signing, validation

A JWT is three base64url segments: `header.payload.signature`. The header names the algorithm (`RS256`,
`HS256`, and so on) and a key id (`kid`). The payload holds claims: `sub`, `iss`, `aud`, `exp`, `iat`,
plus your custom ones. The signature is over `header.payload`.

```python
import jwt                       # PyJWT
import datetime as dt

SECRET = "dev-only-symmetric-secret"   # HS256: same key signs and verifies

def make_token(sub: str, scopes: list[str]) -> str:
    now = dt.datetime.now(tz=dt.timezone.utc)
    payload = {
        "sub": sub,
        "scope": " ".join(scopes),          # OAuth2 convention: space-delimited string
        "iss": "auth.internal",
        "aud": "llm-gateway",
        "iat": now,
        "exp": now + dt.timedelta(minutes=15),   # short-lived access tokens
    }
    return jwt.encode(payload, SECRET, algorithm="HS256")

token = make_token("user-42", ["chat:invoke", "models:read"])

# Validation pins algorithm + audience + issuer. NEVER pass algorithms=None or trust the header.
claims = jwt.decode(
    token, SECRET,
    algorithms=["HS256"],          # explicit allow-list — the alg-confusion defense
    audience="llm-gateway",
    issuer="auth.internal",
    options={"require": ["exp", "iat", "sub"]},
)
print(claims["sub"], claims["scope"])     # user-42 chat:invoke models:read
```

PyJWT raises typed exceptions you handle explicitly:

```python
from jwt import ExpiredSignatureError, InvalidAudienceError, InvalidTokenError

try:
    jwt.decode(token, SECRET, algorithms=["HS256"], audience="wrong-svc")
except ExpiredSignatureError:
    ...   # 401, token expired
except InvalidAudienceError:
    ...   # 401, token not meant for this service
except InvalidTokenError:
    ...   # 401, base class — signature, malformed, etc.
```

### FastAPI security utilities: the dependency, auto-documented

`OAuth2PasswordBearer` is a dependency that pulls the `Authorization: Bearer <token>` header and
registers the scheme in OpenAPI so that `/docs` shows an Authorize button (ch.24). It does not validate
the token; that is the job of your `get_current_user`.

```python
from typing import Annotated
from fastapi import FastAPI, Depends, HTTPException, status, Security
from fastapi.security import OAuth2PasswordBearer, SecurityScopes
from pydantic import BaseModel, ValidationError

app = FastAPI()

oauth2_scheme = OAuth2PasswordBearer(
    tokenUrl="token",                          # the login route, for the docs flow
    scopes={                                   # documented in OpenAPI / shown in /docs
        "chat:invoke": "Call the LLM",
        "models:read": "List available models",
        "admin": "Tenant administration",
    },
)

class CurrentUser(BaseModel):
    username: str
    scopes: list[str] = []

async def get_current_user(
    security_scopes: SecurityScopes,
    token: Annotated[str, Depends(oauth2_scheme)],
) -> CurrentUser:
    # WWW-Authenticate echoes the required scopes (RFC 6750)
    authn = f'Bearer scope="{security_scopes.scope_str}"' if security_scopes.scopes else "Bearer"
    unauthorized = HTTPException(
        status.HTTP_401_UNAUTHORIZED, "Could not validate credentials",
        headers={"WWW-Authenticate": authn},
    )
    try:
        claims = jwt.decode(token, SECRET, algorithms=["HS256"],
                            audience="llm-gateway", issuer="auth.internal")
        user = CurrentUser(username=claims["sub"], scopes=claims.get("scope", "").split())
    except (InvalidTokenError, ValidationError, KeyError):
        raise unauthorized
    # AUTHORIZATION: every required scope must be present (403, not 401 — you ARE known)
    for scope in security_scopes.scopes:
        if scope not in user.scopes:
            raise HTTPException(
                status.HTTP_403_FORBIDDEN, f"Missing scope: {scope}",
                headers={"WWW-Authenticate": authn},
            )
    return user

@app.get("/models")
async def list_models(user: Annotated[CurrentUser, Security(get_current_user, scopes=["models:read"])]):
    return {"models": ["gpt-x", "claude-y"], "for": user.username}

@app.post("/chat")
async def chat(user: Annotated[CurrentUser, Security(get_current_user, scopes=["chat:invoke"])]):
    return {"reply": "...", "user": user.username}
```

`Security(dep, scopes=[...])` is `Depends` together with a scope declaration. FastAPI aggregates the
scopes across all `Security` uses in the dependency tree and hands them to `get_current_user` via
`SecurityScopes`. This is your `@PreAuthorize`, written in plain code.

### Lock down a whole router (the closest thing to a filter chain)

```python
from fastapi import APIRouter

# every route here requires a valid user; deny-by-default for this subtree
secure = APIRouter(dependencies=[Depends(get_current_user)])
```

---

## In practice: securing an LLM gateway with an external IdP via JWKS

In production you do not sign tokens. Keycloak, Auth0, or Entra signs with RS256, which is asymmetric:
they hold the private key and you only ever see the public key. You fetch their JWKS
(`.well-known/jwks.json`), pick the key matching the token's `kid`, and verify. Never download a static
public key, because keys rotate, and JWKS lets you follow rotation automatically (PyJWT caches them).

```python
import jwt
from jwt import PyJWKClient, InvalidTokenError

ISSUER = "https://keycloak.corp/realms/prod"
AUDIENCE = "llm-gateway"
# OIDC discovery exposes jwks_uri at <issuer>/.well-known/openid-configuration
jwks = PyJWKClient(f"{ISSUER}/protocol/openid-connect/certs", cache_keys=True)

def verify_external(token: str) -> dict:
    signing_key = jwks.get_signing_key_from_jwt(token)   # matches kid, fetches/caches JWK
    return jwt.decode(
        token, signing_key.key,
        algorithms=["RS256"],            # PIN to asymmetric — never accept HS256 from an IdP
        audience=AUDIENCE,
        issuer=ISSUER,
        leeway=30,                       # small clock-skew tolerance
    )
```

**OAuth2 flows you will meet** (OIDC is OAuth2 plus an identity layer, the `id_token`):

| Flow | Who | Use it for |
|---|---|---|
| Authorization Code (with PKCE) | human in a browser, SPA, or mobile | end-user login; PKCE replaces the deprecated implicit flow |
| Client Credentials | service to service, no user | your gateway calling another internal service; `sub` is the client |
| Password (ROPC) | trusted first-party only | legacy and CLI; discouraged, and to be avoided for third parties |

```
client ──login──▶ [Keycloak/Auth0]  (Authorization Code + PKCE)
                       │ issues RS256 access_token (+ id_token for OIDC)
   Authorization: Bearer <jwt>
        │
        ▼
   [LLM gateway]  get_current_user → verify_external() via JWKS
        │            ├─ valid + scope "chat:invoke" ─▶ check per-tenant quota ─▶ call model
        │            └─ bad sig / exp / aud / scope ─▶ 401 / 403
```

**Per-tenant quotas and keys** are the gateway pattern. The `tenant`, drawn from the Keycloak `azp` or
a custom claim, identifies the organization. You enforce per-tenant rate limits and budgets off that
claim, and you route to the tenant's own upstream model key. This makes the auth boundary serve double
duty as the multi-tenancy and guardrail boundary (see `../llm-architecture-patterns-home/`).

```python
async def tenant_guard(user: Annotated[dict, Depends(lambda t=Depends(oauth2_scheme): verify_external(t))]):
    tenant = user.get("tenant") or user["azp"]
    if await quota_exceeded(tenant):      # Redis token-bucket, etc.
        raise HTTPException(429, "Tenant quota exceeded", headers={"Retry-After": "60"})
    return tenant
```

---

## Tiered notes

**Senior developer.** The scope string is space-delimited by OAuth2 convention
(`"chat:invoke models:read"`) rather than a JSON array, so use `claims["scope"].split()`. Keycloak puts
realm roles under `realm_access.roles` and client roles under `resource_access.<client>.roles`, while
Auth0 uses a `permissions` array or custom-namespaced claims. Inspect a real token from your IdP, by
decoding it at jwt.io only for non-secret development tokens, before writing the claim-extraction code,
because the shape differs per IdP.

**Operations and platform.** Secrets never live in code or images. Use a secrets manager (Vault, AWS or
GCP Secrets Manager, or Kubernetes Secrets with sealed-secrets) and inject at runtime via environment
variables or mounted files, loaded with `pydantic-settings` (ch.13). Rotate the HMAC `SECRET` and any
IdP client secret on a schedule. CORS is set with `CORSMiddleware`: pin `allow_origins` to explicit
domains, and never combine `["*"]` with `allow_credentials=True`, which the browser rejects and which
is a known trap. Rate limiting belongs at the edge (API gateway, Envoy, or nginx) for blunt protection,
plus app-level per-tenant limits for fairness; `slowapi` covers the in-process case.

**Architecture.** Be a resource server, not an authorization server. Rolling your own token issuance,
refresh-token rotation, MFA, and account recovery is a multi-year liability, so buy it, with self-hosted
Keycloak or managed Auth0 or Entra. Your services validate JWTs via JWKS and enforce scopes, and the
identity lifecycle is the IdP's problem. Keep access tokens short-lived (5 to 15 minutes) and stateless,
requiring no database lookup to validate, so that any service can verify independently. That
statelessness is what lets JWT-bearer scale across a fleet of microservices.

**Applied to ML and LLM systems.** An LLM endpoint has two security properties the classic resource
server does not. First, an unmetered LLM route is a budget incident waiting to happen: authentication
gets you the tenant, but you must also cap token spend per tenant rather than request count, because one
prompt can cost a thousand times more than another. Make the quota check a dependency, the same as the
scope check. Second, the model is an untrusted boundary, so never execute tool calls it emits blindly.
Prompt injection means model output is data, not commands, so validate every requested tool against a
server-side allowlist before you run it.

```python
from typing import Annotated
from fastapi import Depends, HTTPException, status

# illustrative per-tenant token ledger (use Redis/Postgres in prod, not a dict)
_TOKENS_USED: dict[str, int] = {}
_TOKEN_CAP = 1_000_000  # tokens/day per tenant

async def token_quota_guard(tenant: Annotated[str, Depends(tenant_guard)]) -> str:
    used = _TOKENS_USED.get(tenant, 0)
    if used >= _TOKEN_CAP:                          # cap SPEND, not just request count
        raise HTTPException(status.HTTP_429_TOO_MANY_REQUESTS,
                            f"Token quota exhausted ({used}/{_TOKEN_CAP})",
                            headers={"Retry-After": "3600"})
    return tenant

def authorize_tool_call(name: str, allowed: set[str]) -> str:
    # the model REQUESTS a tool; the server AUTHORIZES it — model output is never trusted to act
    if name not in allowed:
        raise HTTPException(status.HTTP_403_FORBIDDEN, f"Tool not permitted: {name}")
    return name

print(authorize_tool_call("search_docs", {"search_docs", "list_models"}))  # search_docs
```

---

## Senior reflexes

- `algorithms=[...]` is always an explicit allow-list. Pass it on every `jwt.decode`. Omitting it or
  trusting the token's header `alg` is the central JWT vulnerability.
- For an external IdP, use RS256 and JWKS. The moment a token comes from Keycloak or Auth0, reach for
  `PyJWKClient`, pin `RS256`, and verify `aud` and `iss`. Never use a shared secret with a third party.
- For 401 versus 403: a missing or invalid token is a 401 (who are you?), while a valid token with a
  missing scope is a 403 (you may not). Getting this wrong confuses clients and breaks retry logic.
- When you see a route with no `Security` or `Depends(get_current_user)`, assume it is a bug until
  proven intentionally public. There is no filter chain to catch you.
- Reach for `Security(dep, scopes=[...])` rather than a bare `Depends` the moment authorization matters,
  because it documents the requirement in OpenAPI and drives `SecurityScopes`.

---

## Anti-patterns and gotchas

- **Algorithm confusion.** Accepting `alg` from the token header, or passing
  `algorithms=["RS256","HS256"]`. An attacker re-signs an `HS256` token using your public RS256 key as
  the HMAC secret and you validate it. Pin one asymmetric algorithm.
- **Secrets in the JWT payload.** The payload is base64-encoded, not encrypted, so anyone can read it.
  Include no passwords, no PII beyond an opaque id, and no API keys. Claims are signed, not hidden.
- **No expiry or long-lived access tokens.** A token without `exp`, or a 30-day access token, is a
  bearer credential you cannot revoke. The model is a short `exp` plus refresh tokens held by the IdP.
- **Not verifying `aud` or `iss`.** A valid token for another service sails through if you only check
  the signature. Always pin both, which is how you stop token reuse across services.
- **Plaintext or fast-hash passwords.** Storing plaintext, or hashing with MD5 or SHA-256. Use `bcrypt`
  or `argon2`, because a fast hash is brute-forced offline in hours.
- **`allow_origins=["*"]` with credentials, or assuming CORS is a security boundary.** CORS is a browser
  policy; it does not protect your API from non-browser clients. Authorization does.
- **Forgetting deny-by-default.** Assuming the gateway protects everything. Each FastAPI route is public
  unless it declares the dependency. Use a router-level `dependencies=[...]` for subtrees.

---

## Practice

1. **JWKS resource server.** Stand up Keycloak locally with Docker, create a realm, client, and user,
   and write a FastAPI dependency that validates the realm's RS256 tokens via `PyJWKClient`. Map
   Keycloak `realm_access.roles` to FastAPI scopes and protect a `/admin` route requiring the `admin`
   role. Verify with a `curl` carrying a real bearer token.

2. **Algorithm-confusion exploit, defensively.** Mint an `HS256` token signed with the server's RS256
   public key. Show that it is accepted by a deliberately broken decoder using
   `algorithms=["RS256","HS256"]`, then show that it is rejected once you pin `algorithms=["RS256"]`.
   Write the test that proves the fix.

3. **LLM gateway with per-tenant quotas.** Extend the `/chat` route: extract `tenant` from the token,
   enforce a Redis token-bucket quota per tenant, return `429` with `Retry-After` when exceeded, and
   require the `chat:invoke` scope. Cross-link the multi-tenancy guardrail pattern in
   `../llm-architecture-patterns-home/`.

Next: [29. Async Workloads and Messaging](29-async-workloads.md)
