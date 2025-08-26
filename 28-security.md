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
