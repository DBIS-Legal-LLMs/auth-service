# auth-service

Standalone identity service for DBIS tools (GRIPL, RAGulate, and future
projects). Issues RS256-signed JWTs and exposes a JWKS endpoint so any
consuming app can verify tokens locally — no shared secret between repos, no
per-app copy of user/password logic.

Each consuming app defines its own role vocabulary (e.g. GRIPL's
`admin`/`dpo`/`researcher`/`user`) in a small registry here, and every
token this service issues carries each user's resolved role for *every*
registered app. `auth-service` owns identity and role bookkeeping; what a
role is actually allowed to *do* stays each consuming app's own concern.

Design background: see the discussion referenced from
[GRIPL-v2#32](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/issues/32) and
[RAGulate_v2#121](https://github.com/DBIS-Legal-LLMs/RAGulate_v2/issues/121)/[#122](https://github.com/DBIS-Legal-LLMs/RAGulate_v2/issues/122)/[#123](https://github.com/DBIS-Legal-LLMs/RAGulate_v2/issues/123)
— both of those repos are real consumers today.

## Installation Guide (Docker)

### Prerequisites
- [Docker](https://docs.docker.com/engine/install/) & [Docker Compose](https://docs.docker.com/compose/install/)

### 1. Clone and configure

```bash
git clone <repo-url>
cd auth-service
cp .env.example .env
```

`.env.example` variables:

| Variable | Description |
|---|---|
| `MONGO_URL` / `MONGO_DB_NAME` | Mongo connection — pre-filled correctly for the Docker Compose setup below |
| `KEYS_DIR` | Where the RSA signing keypair is generated/persisted. In Docker this is a named volume (`auth-service-keys`) — don't remove that volume unless you're OK invalidating every token issued so far |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Access token lifetime (default 15) |
| `REFRESH_TOKEN_EXPIRE_DAYS` | Lifetime of a login session, i.e. of its refresh tokens (default 30), counted from the login |
| `LOG_DIR` / `LOG_RETENTION_DAYS` / `LOG_MAX_FILE_MB` | Where the daily error log goes (default `./logs`), how many days of it are kept (30) and the size limit of one day's file (20 MB), see [Error log](#error-log) |
| `CORS_ALLOWED_ORIGINS` | Comma-separated allowed browser origins. Only matters for apps that call this service directly from the browser rather than proxying through their own backend |

### 2. Start it

```bash
docker compose up --build
```

Starts:
- **`auth-mongo`** — MongoDB (internal only, not exposed to the host)
- **`auth-service`** — FastAPI on `http://localhost:8100`

### 3. Verify it's up

```bash
curl http://localhost:8100/health                        # {"status":"ok","version":"dev"}
curl http://localhost:8100/.well-known/jwks.json          # the RSA signing key, in JWK format
```

Interactive API docs (Swagger UI): **http://localhost:8100/docs**.

## Running the Tests

```bash
pip install -r requirements-dev.txt
pytest
```

Pure unit/model/endpoint tests (services and repositories are mocked or
faked) — no Docker, no real Mongo needed. Covers app-registry validation,
role resolution, and every guard on the `/users/*` endpoints (reauth,
last-superuser protection, authorization).

### Checking it actually works (smoke test)

With the stack running (above), a minimal register → login → inspect-the-token
loop:

```bash
curl -s -X POST http://localhost:8100/auth/register -H 'Content-Type: application/json' \
  -d '{"email":"you@gmail.com","username":"tester","password":"Sup3rSecret!pw"}'

curl -s -X POST http://localhost:8100/auth/login -d 'username=tester&password=Sup3rSecret!pw'
```

The `access_token` in the login response is a standard RS256 JWT — paste it
into [jwt.io](https://jwt.io) to inspect its claims (`sub`, `app_roles`,
`is_superuser`) without needing to verify the signature yourself.
Registration runs a real email-deliverability (DNS/MX) check, so use a real
domain (`@gmail.com` etc.), not `@example.com`.

## Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/health` | — | Liveness check; also returns the build label (`version`, e.g. `v1.2.3`; `dev` for a local build) |
| `POST` | `/auth/register` | — | Create an account (email, username, password) |
| `GET` | `/auth/register/genuser` | — | Suggest a random unique username |
| `POST` | `/auth/login` | — | OAuth2 password form (`username` accepts email *or* username) → signed access token (carrying `app_roles` + `is_superuser`), refresh token, public profile |
| `POST` | `/auth/refresh` | refresh token | Exchange a refresh token for a new access token and a new refresh token (see [Sessions and refresh tokens](#sessions-and-refresh-tokens)) |
| `POST` | `/auth/logout` | refresh token | End the session: revokes its refresh tokens |
| `GET` | `/.well-known/jwks.json` | — | RSA public signing key(s), standard JWK format — how every consuming app verifies tokens |
| `GET` | `/applications` | any user | The per-application role registry (see below) |
| `PUT` | `/users/{id}/roles/{app_id}` | superuser or admin of that app | Assign a user's role for one app |
| `PUT` | `/users/{id}/superuser` | superuser + own password | Grant/revoke the global superuser tier |
| `GET` | `/users/me` | self | Your own profile, including your OpenRouter API key if set |
| `PUT` | `/users/me` | self | Set/clear your own OpenRouter API key |
| `DELETE` | `/users/me` | self + own password | Delete your own account |

## Sessions and refresh tokens

An access token lives `ACCESS_TOKEN_EXPIRE_MINUTES` (15). A client that does not want to ask for the password every
15 minutes keeps the **refresh token** that `POST /auth/login` returns next to it. Both new calls take and return JSON.

```text
POST /auth/login    (form, as before)                 -> 200 {"access_token", "token_type": "bearer", "expires_in": 900, "refresh_token", "user"}
POST /auth/refresh  {"refresh_token": "<token>"}      -> 200 same body as login, with a NEW refresh_token (the old one is spent)
                                                         401 {"detail": "Invalid refresh token"}   unknown, expired, revoked, reused, or the user is gone
                                                         422 token missing or empty
POST /auth/logout   {"refresh_token": "<token>"}      -> 204, also for an unknown token
```

How it behaves (`app/services/refresh_token_service.py`):

- The token is a random string; only its SHA-256 hash is stored, in the collection `refresh_tokens`. Treat it like a
  password: browser JavaScript should never see it (GRIPL keeps it in an httpOnly cookie).
- Every login is a *family* of tokens. Each refresh spends the used token and issues the next one of the same family.
  All of them expire together `REFRESH_TOKEN_EXPIRE_DAYS` after the login, so after 30 days the user logs in again, however active they were.
- A token that is presented again after it was spent means a copy exists somewhere: the whole family is revoked and the
  user logs in again. For 10 seconds after the first use a second request is answered normally with another new token
  (parallel requests of one client).
- `POST /auth/refresh` computes the claims like the login does, from the database as it is now. A role change or a new
  superuser flag therefore reaches the user at the next refresh (within 15 minutes) without logging in again.
  The access token that is already out stays valid until it expires.
- Refresh tokens of a user are deleted when the account is deleted or its superuser flag is revoked.
- MongoDB removes expired rows itself (TTL index). The indexes are created when the service starts.
- To log everybody out (for example after restoring a backup, which also restores sessions that were revoked since):
  `docker compose exec auth-mongo mongosh -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin auth_db --eval 'db.refresh_tokens.drop()'`.

## Error log

Besides the console, the service writes every **WARNING and ERROR** line (and the traceback of every unhandled
exception) to one file per day, `auth-service-errors-YYYY-MM-DD.log` (UTC days). INFO lines and uvicorn's access log
are not written to it. On the server the files are in `/srv/gripl/<env>/auth/logs` (the compose file mounts `./logs` of the
stack directory into the container; the folder is created by Docker on the first start and is not in git).

```bash
less /srv/gripl/prod/auth/logs/auth-service-errors-2026-11-23.log      # one day
grep -h "event=refresh_token_reuse" /srv/gripl/prod/auth/logs/*.log    # one kind of event over all days
```

A line is `time LEVEL logger event=<what> key=value ...`; the events carry the user id or the typed login, the
refresh-token family id and a `reason`, never a password, token, token hash, API key or request body
(`login_failed`, `refresh_rejected`, `refresh_token_reuse`, `access_token_rejected`, `reauth_failed`, `role_change_forbidden`).

- **Retention:** the last `LOG_RETENTION_DAYS` days (30); older files are deleted when a new day starts. A day's file stops
  growing at `LOG_MAX_FILE_MB` (20), so the folder cannot exceed about 600 MB.
- **Directory:** `LOG_DIR` (container: `/app/logs`; a local run without the variable writes `./logs`). If it cannot be created or
  written the service starts anyway and prints one warning to the console.
- The files are not part of the update backup (`update-stack.sh` dumps only MongoDB) and are not touched by the clone scripts.

## Registering a New App, and How Roles Work

### Promoting users and assigning roles

`scripts/promote_superuser.py` only bootstraps the *first* superuser. Everybody else is promoted through the
service's own API, which needs a superuser and their password again. `scripts/admin_user.py` does that from inside
the container (nothing has to be exposed); it asks for your username and password:

```bash
docker compose exec auth-service python scripts/admin_user.py superuser <user>            # grant the global superuser tier
docker compose exec auth-service python scripts/admin_user.py superuser <user> --revoke   # take it away again
docker compose exec auth-service python scripts/admin_user.py role <user> gripl researcher   # a role for one app
docker compose exec auth-service python scripts/admin_user.py show <user>                 # id, superuser flag and roles
```

`<user>` is a username or an e-mail address. The affected user has to log in again to get a token with the new
role. A superuser's role cannot be edited per app (`409`), and the last superuser cannot be demoted.

### Registering an app

Each consuming app (GRIPL, RAGulate, future DBIS tools) defines its own role
vocabulary in an `applications` collection — one document per app — without
any `auth-service` code change:

```json
{ "_id": "gripl", "display_name": "GRIPL",
  "roles": [ {"key": "admin", "label": "Admin"}, {"key": "dpo", "label": "Data Protection Officer"},
             {"key": "researcher", "label": "Researcher"}, {"key": "user", "label": "End User"} ],
  "default_role": "user" }
```

Every app's `roles` list **must** include a role keyed `admin` (the global
superuser tier resolves to it for every app) and a role keyed `user` — `user`
is always the default for anyone with no explicit assignment, so the "no role
yet" case is named the same way across every consuming app (an app can still
define additional roles beyond those two, e.g. GRIPL's `dpo`/`researcher`).
Registering an app is a rare, deployment-time action, so it's **not** exposed
over HTTP — use the script, inside the running container:

```bash
docker compose exec auth-service python scripts/register_application.py gripl \
    --name "GRIPL" \
    --role admin=Admin --role dpo="Data Protection Officer" \
    --role researcher=Researcher --role user="End User"

docker compose exec auth-service python scripts/register_application.py --list
```

`--overwrite` replaces an existing registration. Once registered, the app
shows up in `GET /applications`, which is what the (future) admin panel and
new consumers read their role options from.

### How role resolution works

Every token issued by `POST /auth/login` carries the user's **fully
resolved** role for **every** registered app:

```json
"app_roles": { "gripl": "researcher", "ragulate": "user" }
```

Resolution (`services/role_resolution.py`) is computed fresh at mint time:

1. a **global superuser** is `"admin"` for every app (see below);
2. otherwise the user's explicitly-assigned role for the app;
3. otherwise the app's `default_role`.

This resolution never depends on what's actually stored — it's recomputed
from `is_superuser` and the registry every time — but the outcome is also
persisted back to the user document, so `app_roles` in Mongo stays a
readable record of what a user actually has rather than something purely
implicit:

- **registration** snapshots every currently-registered app's `default_role`
  onto the new user;
- **every login** backfills `app_roles.<app_id>` for any app the user still
  has no explicit entry for (e.g. it was registered after the user last
  logged in) — regular users get the app's `default_role`, superusers get
  `"admin"`.

Only missing keys are ever filled in this way — an existing explicit
assignment (yours or one set via the endpoint below) is never overwritten.
One consequence: once a user's `app_roles.<app_id>` has been backfilled,
resolution can no longer tell that value apart from a real explicit
assignment, so that user stops tracking the app's `default_role` if it
changes later — they keep whatever was backfilled until someone explicitly
reassigns them. Only users who have never registered/logged in since an app
existed (still `{}` for it) pick up a `default_role` change automatically.
The token itself is always correct regardless of persistence — it's
recomputed from `is_superuser` and the registry on every login, never read
back from what was last written. The token is not audience-scoped — each
consuming app reads its own key from the map and ignores the rest.

Assigning a user's role for one app: `PUT /users/{id}/roles/{app_id}` (body
`{"role": "<role key>"}`) — caller must be a global superuser or an admin of
that specific app. Refuses with `409` if the *target* is a superuser, since a
superuser's effective role isn't individually editable.

### Global superuser tier

A user document may carry `is_superuser: true` — a tier entirely separate
from `app_roles`. A superuser resolves to `"admin"` for **every** registered
app, now and in the future, computed at mint time by iterating the registry,
so the *token* is always correct regardless of what `app_roles` holds. The
DB document itself only gets an explicit `"admin"` written into
`app_roles.<app_id>` via the login backfill described above, and only for
apps the superuser doesn't already have an entry for — there's nothing that
must be kept in sync by hand when a new app registers. Issued tokens carry a
top-level `is_superuser` claim too.

**Bootstrapping the first superuser** — there's no API path for it (every
superuser-granting endpoint requires an existing superuser caller). Run,
once:

```bash
docker compose exec auth-service python scripts/promote_superuser.py <email-or-username>
```

It **refuses to run once any superuser exists** — after bootstrap, every
further promotion goes through `PUT /users/{id}/superuser`, which:

- requires the caller to already be a superuser (an app-admin can never reach it);
- requires the caller to re-supply their **own current password** — a valid access token alone isn't enough for this specific action;
- refuses (`409`) to revoke the flag from the **last** remaining superuser, and refuses the same superuser deleting their own account (`DELETE /users/me`) while they're the last one — demote/replace first.

### OpenRouter API key

Every consuming app's LLM calls are billed to the *calling user's own*
OpenRouter key — auth-service never holds a shared key of its own, and
consuming apps aren't meant to either. A user sets/changes their key via
`PUT /users/me` (body `{"openrouter_api_key": "<key>"}`, or `null`/blank to
clear it) and reads it back — the only endpoint that ever does — via
`GET /users/me`. No password reauthentication on the `PUT`, unlike the
superuser/delete-account endpoints: a stolen token setting a different key
isn't the catastrophic case those guard against, and this is expected to be
rotated routinely.

Stored encrypted at rest (`app/core/secrets.py`, Fernet symmetric encryption)
under its own field, kept out of `UserInDB`/`UserPublic` entirely so it can
never leak through a general user-serialization path — `UserService`'s
`get_openrouter_api_key`/`set_openrouter_api_key` are the only way to touch
it. Requires `SECRETS_ENCRYPTION_KEY` (see `.env.example`); losing or
rotating that key makes every already-stored key undecryptable.

A consuming app (GRIPL, RAGulate) fetches the calling user's key by calling
`GET /users/me` itself, forwarding the *same* bearer token it already
verified locally — no service-to-service secret needed, since auth-service
independently re-verifies that token before returning anything.

## Releases and promotion

Versions are computed, never typed. The branch rules, the commit prefixes and the promotion steps are the same as in
GRIPL and are explained once, in GRIPL-v2: [develop-and-release.md](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/blob/dev/docs/develop-and-release.md)
(branches, squash merge, prefix to version table) and [deploy-to-prod.md](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/blob/dev/docs/deploy-to-prod.md)
(promote, verify, roll back). What differs here:

- There is **one image**, `ghcr.io/dbis-legal-llms/auth-service`, with the tags `:dev`, `:sha-<commit>`, `:X.Y.Z` and `:prod`.
- The version is built into the image (build argument `APP_VERSION`, see `Dockerfile`) and returned by `GET /health` as
  `version` (`v1.2.3`; a pull request build is prefixed with its branch). A local build reports `dev`.
- Tags and GitHub Releases (`vX.Y.Z`) of this repository are independent of GRIPL's.
- Only pushes to `dev` publish an image. `main` builds nothing: merging `dev` into `main` runs `.github/workflows/promote.yml`,
  which points `:prod` at the newest `:X.Y.Z` image (no rebuild) and clears the pre-release flag of the releases up to it.
- To roll prod back, run the **Promote** workflow by hand on `main` with an older version (Actions, *Run workflow*).
  On the server, `IMAGE_TAG` in `/srv/gripl/prod/auth/.env` can be pinned to a version instead (it ships as `prod`).

| What | Where |
|---|---|
| Version rules (`fix:`/`perf:` patch, `feat:` minor, `!` or `BREAKING CHANGE:` major, others none) | `.github/scripts/next-version.sh`; run it in a checkout to see the next version |
| Test, version, image, release jobs | `.github/workflows/ci.yml` |
| Pull request title must be a conventional commit | `.github/workflows/pr-title.yml` |
| Move `:prod` to a version | `.github/workflows/promote.yml` |

## Deployment and server operations

On the shared server, auth-service runs as two stacks (`/srv/gripl/dev/auth` and `/srv/gripl/prod/auth`), each with
its own MongoDB, signing key and `SECRETS_ENCRYPTION_KEY`. The stack files live in `deploy/`
(`docker-compose.yml`, `env.example`); the helper scripts are in `deploy/scripts/`.

The server-wide tutorials (updater, backups, releases, rollback, restore, users and roles) are maintained in
[GRIPL-v2/docs](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/tree/dev/docs). They apply to this service as well, and
the update and backup script is shared (`GRIPL-v2/deploy/scripts/update-stack.sh`).

| Script | What it does |
|---|---|
| `deploy/scripts/clone-prod-to-dev.sh [--yes]` | Replaces the dev database with a copy of prod (users, roles, application registry). Prod is only read. Use it to test a release against real data. |
| `deploy/scripts/clone-dev-to-prod.sh [--force] [--keep-dev-stopped] [--yes]` | One-time cutover: copies the dev database into an **empty** prod, so the people working on dev log in on prod with the same accounts and the same user ids. Dev is only read. |

Both scripts keep the RSA signing key of each environment separate (a token minted on dev must never be accepted by
prod), do not copy the sessions (`refresh_tokens`), and remove the stored OpenRouter keys from the copy, because they are encrypted with the source
environment's `SECRETS_ENCRYPTION_KEY` and cannot be read in the other one. Users enter their key again under
Account Settings. If both stacks deliberately share one `SECRETS_ENCRYPTION_KEY`, `clone-dev-to-prod.sh` keeps the keys.

`clone-dev-to-prod.sh` stops the auth-service containers of both stacks while it copies, refuses a prod that already
has users (unless `--force`, which replaces prod's database), refuses an empty dev, starts dev again at the end and
prints user and application counts of both sides. Everyone has to log in once more afterwards. Run it together
with its GRIPL counterpart, since GRIPL's data is owned by the auth user id; the full procedure is in
[docs/move-dev-to-prod.md](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/blob/dev/docs/move-dev-to-prod.md).

### Token lifetimes on the server

Both stacks run with the same lifetimes: an access token lives 15 minutes (`ACCESS_TOKEN_EXPIRE_MINUTES`) and a login
session 30 days (`REFRESH_TOKEN_EXPIRE_DAYS`). They come from `/srv/gripl/<env>/auth/.env` (template
`deploy/env.example`) and from the defaults in `deploy/docker-compose.yml`. Prod ran with 480 minutes before the
refresh tokens were released and was set back to 15; check that line when a stack is set up from an old `.env`.
A change applies to tokens issued afterwards, after `docker compose up -d` in the stack directory. How the tokens
behave (rotation, reuse detection, `/auth/refresh`, `/auth/logout`) is described once, under
[Sessions and refresh tokens](#sessions-and-refresh-tokens).

## TODOs

*(by design, staged as follow-up work)*

- **`/users/me` (GET/PUT)** — landed for the OpenRouter API key specifically (see below); still no read/update for other profile fields (email, preferred model, etc.).
- **`/users/lookup`** — username → id resolution, for future dataset-sharing use cases.
- **Admin UI** — no frontend yet; role assignment and superuser management are the `PUT` endpoints above, first-superuser bootstrap is the script.
- **Formal integration guide** — for now, the working integrations are the best reference: RAGulate_v2's `Backend/api_v2/app/core/jwt_verification.py` (Python) and GRIPL-v2's `JwtAuthenticationWebFilter` (Kotlin/Spring WebFlux). The short version for a new consumer: fetch `GET /.well-known/jwks.json`, cache it, verify incoming `Authorization: Bearer <token>` as a standard RS256 JWT against the matching `kid`. The verified `sub` claim is the user's id.

## Tech Stack

- [FastAPI](https://fastapi.tiangolo.com/) — web framework
- [MongoDB](https://www.mongodb.com/) via [PyMongo](https://pymongo.readthedocs.io/) — storage
- [`python-jose`](https://github.com/mpdavis/python-jose) + [`cryptography`](https://cryptography.io/) — RS256 JWT signing/verification, JWKS
- [`passlib`](https://passlib.readthedocs.io/) + `bcrypt` — password hashing
- [Pydantic](https://docs.pydantic.dev/) — request/response models and validation
- [Docker](https://www.docker.com/) / [Docker Compose](https://docs.docker.com/compose/) — running it

Extracted from RAGulate_v2's existing, working auth code rather than written
from scratch.
