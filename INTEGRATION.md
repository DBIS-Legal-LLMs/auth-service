# Integrating a new project with auth-service

A checklist for adding a project (a backend, a frontend, or both) that lets people log in with their DBIS account.
auth-service owns the accounts, passwords, roles and sessions; your project only verifies tokens and reads its own role
from them. The [README](README.md) and [docs/](docs/) describe the service itself and are not repeated here; this page is the order of
work and the places to copy from.

Statements here were checked against auth-service v0.2.0 (see docs/releases.md for the history) and the `dev` branches of GRIPL-v2 and RAGulate_v2 (paths
below are in those repositories). If you change behaviour in auth-service, change this page in the same pull request.

## What you get, in one picture

```text
browser ──(your frontend's own server: /api/session/*)──► auth-service  /auth/login  /auth/refresh  /auth/logout
browser ──(Authorization: Bearer <access token>)───────► your backend ──(verifies the JWT locally)──► auth-service  /.well-known/jwks.json
```

- One account and one signed token for all DBIS projects. The token is **not** scoped to a project: it carries the role
  for every registered project, and each project reads its own key.
- Your backend never calls auth-service per request. It fetches the public key once, caches it, and verifies the
  signature and expiry itself.
- Login and sessions go through your frontend's server, not straight from the browser (see step 2).

## 1. Register your application

Do this once per environment (dev and prod each have their own auth-service and database). The registry document:

| Field | Rule |
|---|---|
| id (`_id`) | your app key, 2 to 40 characters, lowercase letters, digits and hyphens, no hyphen at either end. It becomes the key in the token's `app_roles` claim, so it cannot change later. |
| `display_name` | shown in lists, 1 to 120 characters |
| `roles` | the role vocabulary: a list of `key` + `label`. **Must contain `admin` and `user`**, keys unique. Add whatever else you need (`researcher`, `dpo`, ...). |
| `default_role` | always `user`: what anybody gets who has no explicit assignment |

Registration is not an HTTP endpoint on purpose. Run the script inside the container of the stack
(`/srv/gripl/<env>/auth`):

```bash
docker compose exec auth-service python scripts/register_application.py myapp \
    --name "My App" --role admin=Admin --role user="End User"
docker compose exec auth-service python scripts/register_application.py --list
```

- `--overwrite` replaces an existing registration. Do not remove or rename a role key that people already hold: their
  stored assignment keeps the old key and nothing reassigns it.
- A user who logs in or refreshes after the registration gets your key in `app_roles` (`user` unless set otherwise);
  tokens issued before it do not have the key yet. Treat a missing key as "no role" in your backend.

## 2. Wire it into the Docker network

- In a stack, auth-service is reachable inside the environment network `dbis-<env>` as `http://auth-service:8000`
  (that service name must not change). Put your containers on that network, as GRIPL and RAGulate do in their
  compose files (`deploy/<app>/docker-compose.yml`).
- Pass the address in as configuration: GRIPL uses `AUTH_SERVICE_JWKS_URI=http://auth-service:8000/.well-known/jwks.json`
  for its backend and `AUTH_SERVICE_INTERNAL_URL` for its frontend server; RAGulate uses `AUTH_SERVICE_URL`. Every
  environment must use its own auth-service: a token from dev is not accepted by prod (different signing keys).
- Not published to the internet by default (`AUTH_EXPOSE=false` in the stack's `.env`). Keep it that way and let your
  frontend **server** call it (a Next.js route handler or a proxy rewrite such as GRIPL's `/auth/*`). Only if a browser
  must call it directly set `AUTH_EXPOSE=true`, `AUTH_HOST` and `CORS_ALLOWED_ORIGINS`; login and register are then
  rate limited by Traefik per client IP, and `/docs`, `/redoc` and `/openapi.json` stay blocked.

## 3. Verify tokens in your backend

The checklist (any language; the two worked examples below are Python and Kotlin):

1. Read the `Authorization: Bearer <token>` header; no header or no `Bearer ` prefix: answer 401.
2. Read the `kid` from the unverified token header. No `kid`: 401.
3. Get the key with that `kid` from `GET /.well-known/jwks.json` (RSA, `alg` RS256). Cache the key set (minutes, not
   per request). If the `kid` is unknown, re-fetch once and then fail. The `kid` is stable until the signing key
   changes; rotation is not implemented, but losing the keys volume changes it and logs everybody out.
4. Verify the signature with **RS256 only** and the expiry (allow about 30 seconds of clock skew). Expired or invalid:
   401. There is no `iss` or `aud` claim to check.
5. Take the user from the claims (below). No database lookup is needed; a deleted user's token stays valid until it
   expires (at most 15 minutes).

Claims of an access token:

| Claim | Meaning |
|---|---|
| `sub` | the user's id (a Mongo id string). Own your data by this id; it is stable and the same in every project. |
| `iat`, `exp` | issue time and expiry (15 minutes after issue) |
| `app_roles` | `{"gripl": "researcher", "myapp": "user", ...}`: the **fully resolved** role of the user for every registered app |
| `is_superuser` | `true` for the global superuser tier |

Roles: read `app_roles["<your app key>"]` and ignore the rest. The superuser override is already applied: a superuser
is `admin` in every app, now and for apps registered later, so there is nothing else to check. What a role may do in
your project is decided by your project; auth-service only says which role the user has. A role change reaches the
token at the next refresh (within 15 minutes), not instantly.

Other calls with the same bearer token: `GET /users/me` (profile, including the user's own OpenRouter key if you need to
bill their LLM calls to it), `GET /applications` (the role vocabularies, for an admin screen).

Worked examples (read these before writing your own):

| Stack | Where | What to look at |
|---|---|---|
| Python / FastAPI | RAGulate_v2 `Backend/api_v2/app/core/jwt_verification.py` | JWKS cache with a 300 s TTL, `kid` lookup, one forced refresh on an unknown `kid`, `jose` with `algorithms=["RS256"]` |
| Kotlin / Spring WebFlux | GRIPL-v2 `gripl/gripl-backend/.../security/JwtAuthenticationWebFilter.kt` and `JwksProvider.kt` | public paths list, `keyLocator` by `kid`, 30 s clock skew, no database lookup, `app_roles.gripl` into a request attribute |

## 4. Implement the session in your frontend

A frontend that must survive longer than 15 minutes needs the refresh flow. Your frontend's **server side** talks to
auth-service; browser code never sees the refresh token.

| Call (server to auth-service) | Request | Answer |
|---|---|---|
| `POST /auth/login` | form `grant_type=password&username=...&password=...` (`username` accepts the e-mail too) | `200` `{access_token, token_type, expires_in, refresh_token, user}`; `400` wrong credentials |
| `POST /auth/refresh` | JSON `{"refresh_token": "..."}` | `200` same shape with a **new** `refresh_token`; `401` the session is over |
| `POST /auth/logout` | JSON `{"refresh_token": "..."}` | `204`, also for an unknown token |

Checklist:

1. **Login route handler** (`/api/session/login`): call `/auth/login`, return the access token and `user` in the body,
   put the refresh token in a cookie that is `HttpOnly`, `SameSite=Lax`, `Path=/`, `Max-Age` 30 days and `Secure` when
   the request came in over https (behind a proxy, check `x-forwarded-proto`). The refresh token must never appear in
   a response body or in JavaScript.
2. **Keep the access token in memory or a readable cookie** so the browser can send it as `Authorization: Bearer` to
   your backend.
3. **Refresh route handler** (`/api/session/refresh`): read the cookie, call `/auth/refresh`, **store the new refresh
   token** (the old one is spent), return the new access token. On `401` clear the cookie and send the user to the
   login page. On a network error or a `5xx` from auth-service do **not** log the user out; try again later.
4. **When to refresh:** shortly before the access token expires (both examples use about 30 seconds ahead, read from the
   token's `exp`), on page load when there is no valid access token, and once after a `401` from your backend (repeat
   the request once with the new token). After a `403` about a missing role, refresh once as well: the role may have
   changed. Share one refresh at a time per page.
5. **Logout route handler** (`/api/session/logout`): call `/auth/logout` with the cookie value, clear the cookie
   whatever the answer was.
6. **Server-side rendering and server actions** need the same treatment: only route handlers, server actions and
   middleware may set cookies, so a Server Component that renders must not refresh (it would spend the token without
   being able to store the new one). GRIPL solves this in `middleware.ts`.

What auth-service does with it (so you know what to expect, details in [docs/sessions-and-refresh-tokens.md](docs/sessions-and-refresh-tokens.md)): every login is a family of refresh
tokens, each use spends one and issues the next, and the family ends 30 days after the login. If a spent token is
presented again after 10 seconds the whole family is revoked (the user logs in again); within 10 seconds it is answered
normally, which covers two parallel requests of one browser.

Worked examples:

| Stack | Where |
|---|---|
| RAGulate (Next.js) | `Frontend/app/api/session/{login,refresh,logout}/route.ts`, `Frontend/lib/session.ts` (auth-service calls, cookie `ragulate_refresh`), `Frontend/lib/client-session.ts` (one refresh in flight, events when the token changed or the session ended) |
| GRIPL (Next.js) | `gripl/gripl-frontend/src/app/api/session/*`, `src/lib/session.ts`, `src/middleware.ts` (refresh before rendering a page), `src/lib/authenticated-server-fetch.ts` (server actions: refresh and repeat once), cookies `gripl_token` and `gripl_refresh` |

## 5. Make your first admin

1. The person registers an account through your frontend (`POST /auth/register`; the e-mail address is checked for a
   real domain) or through the API.
2. If there is no superuser yet at all, promote the first one, once: `docker compose exec auth-service python
   scripts/promote_superuser.py <email-or-username>`. The script refuses to run when a superuser exists.
3. Everybody else is promoted through the audited API with `scripts/admin_user.py`, which asks for the password of the
   person running it:

   ```bash
   docker compose exec auth-service python scripts/admin_user.py role <user> myapp admin    # admin of your app only
   docker compose exec auth-service python scripts/admin_user.py superuser <user>           # admin of every app
   docker compose exec auth-service python scripts/admin_user.py show <user>
   ```

   The caller must be a superuser or an admin of that app. A superuser's role cannot be set per app, and the last
   superuser cannot be demoted. The user sees the new role at the next refresh.

## 6. Check that it works

- `GET http://auth-service:8000/health` (inside the network; the Python image has no `curl`, use your own HTTP client, or on the server
  `docker compose exec auth-service python -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:8000/health').read())"`)
  answers `{"status":"ok","version":"v0.2.0"}`. The version is the one of the running image; use it to see what runs on dev and prod.
- `GET /.well-known/jwks.json` returns the key your backend should have cached.
- Log in through your frontend, decode the access token (for example on jwt.io) and look for `app_roles.<your key>`.
- Reject a token with a wrong signature, a wrong `kid` and an expired one in a test of your own backend.
- Warnings and errors of auth-service (failed logins, rejected or reused refresh tokens, rejected access tokens) are in
  `/srv/gripl/<env>/auth/logs/auth-service-errors-YYYY-MM-DD.log`, 30 days; see [docs/error-log.md](docs/error-log.md).

## 7. Before you release

auth-service, GRIPL and RAGulate are versioned and promoted separately. If your project needs a feature that only exists
from a certain auth-service version (a claim, an endpoint), promote auth-service to prod first and write the minimum
version down where the others can find it (the planned compatibility map, auth-service#32).
