# Development

Run it locally, run the tests, know where things are.

## Run it with Docker

Needs Docker with Compose. From the repository root:

```bash
cp .env.example .env
# fill in SECRETS_ENCRYPTION_KEY (a Fernet key: 32 random bytes, url-safe base64)
sed -i "s|^SECRETS_ENCRYPTION_KEY=.*|SECRETS_ENCRYPTION_KEY=$(openssl rand -base64 32 | tr '+/' '-_')|" .env
docker compose up --build
```

This starts `auth-mongo` (MongoDB, also published on the host at `localhost:27018` for tools like Compass; no password, local use only) and
`auth-service` on `http://localhost:8100`. State lives in the volumes `auth-service-keys` (the RSA signing key: removing it logs everybody out)
and `auth-mongo-data`. The compose file mounts `./logs` for the [error log](error-log.md); Docker creates that folder as root, it is
not in git.

The container names are fixed (`auth-service`, `auth-mongo`) and the ports `8100` and `27018` must be free. Check:

```bash
curl http://localhost:8100/health                  # {"status":"ok","version":"dev"}
curl http://localhost:8100/.well-known/jwks.json   # the public signing key
```

Interactive API docs: <http://localhost:8100/docs>. A first smoke test (registration checks that the e-mail domain really exists, so
use a real domain such as `@gmail.com`, not `@example.com`):

```bash
curl -s -X POST http://localhost:8100/auth/register -H 'Content-Type: application/json' \
  -d '{"email":"you@gmail.com","username":"tester","password":"Sup3rSecret!pw"}'
curl -s -X POST http://localhost:8100/auth/login -d 'username=tester&password=Sup3rSecret!pw'
docker compose exec auth-service python scripts/promote_superuser.py tester     # makes this account the first superuser
```

The `access_token` is a standard RS256 JWT: paste it into jwt.io to read `sub`, `app_roles` and `is_superuser`.

## Run it without Docker

With a MongoDB at hand (for example `docker compose up -d auth-mongo`, which listens on `localhost:27018`; set `MONGO_URL=mongodb://localhost:27018` in `.env` then):

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt
set -a; . ./.env; set +a
uvicorn app.main:app --reload --port 8100
```

## Tests

```bash
pip install -r requirements-dev.txt
SECRETS_ENCRYPTION_KEY=$(openssl rand -base64 32 | tr '+/' '-_') pytest
```

The tests need no Docker and no real MongoDB (services and collections are faked), but the ones that encrypt secrets need a key in
`SECRETS_ENCRYPTION_KEY`; without it four tests fail. CI does the same (`.github/workflows/ci.yml`, job `test`) on every pull request.

## Settings

All settings are environment variables read in `app/config.py`. Local defaults come from `.env.example`; the server's values are in the
stack's `.env` (template `deploy/env.example`, see [deployment.md](deployment.md)).

| Variable | Default | Meaning |
|---|---|---|
| `MONGO_URL`, `MONGO_DB_NAME` | `mongodb://localhost:27017`, `auth_service` | the database (the compose files set them for you) |
| `KEYS_DIR` | `./keys` | where the RSA signing key pair is created and kept. Losing it logs everybody out |
| `SECRETS_ENCRYPTION_KEY` | none, required | Fernet key that encrypts stored [OpenRouter keys](openrouter-keys.md). Losing or changing it makes them unreadable |
| `ACCESS_TOKEN_EXPIRE_MINUTES`, `REFRESH_TOKEN_EXPIRE_DAYS` | 15, 30 | token lifetimes, see [sessions-and-refresh-tokens.md](sessions-and-refresh-tokens.md) |
| `LOG_DIR`, `LOG_RETENTION_DAYS`, `LOG_MAX_FILE_MB` | `./logs`, 30, 20 | the daily [error log](error-log.md) |
| `CORS_ALLOWED_ORIGINS` | empty | browser origins that call the service directly; not needed behind a same-origin proxy |
| `APP_VERSION` | `dev` | set by CI at build time; returned by `GET /health` |

## Where things are

| Path | What |
|---|---|
| `app/main.py` | the FastAPI app, startup (error log, database indexes), `/health` |
| `app/api/routes/` | `auth_routes` (register, login, refresh, logout), `user_routes`, `application_routes`, `jwks_routes` |
| `app/services/` | users, applications, role resolution, refresh tokens |
| `app/core/` | JWT and signing keys, password hashing, secret encryption, dependencies, logging setup |
| `scripts/` | `register_application.py`, `promote_superuser.py`, `admin_user.py`, run inside the container |
| `deploy/` | the server stack: `docker-compose.yml`, `env.example`, clone scripts |
| `.github/` | CI, release and promote workflows, the version script |

Work on a branch off `dev`, open a pull request into `dev` with a conventional title (`feat:`, `fix:`, `docs:` ...); the title decides
the version, see [releases.md](releases.md). Change docs in a separate commit of the same pull request.
