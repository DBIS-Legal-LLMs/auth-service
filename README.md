# auth-service

Standalone identity service for DBIS tools (GRIPL, RAGulate, and future projects). It owns accounts, passwords, roles and sessions, issues
RS256-signed JWTs and publishes the public key as a JWKS, so every project verifies tokens locally: no shared secret between repositories,
no per-project copy of user and password logic. Each project defines its own role vocabulary in a small registry here, and every token
carries each user's resolved role for *every* registered project. What a role may *do* stays each project's own concern.

**Adding a new project?** Follow [INTEGRATION.md](INTEGRATION.md).

## Documentation

| Page | Read it when you want to ... |
|---|---|
| [INTEGRATION.md](INTEGRATION.md) | connect a new project: register it, verify tokens, build the login session, make the first admin |
| [docs/development.md](docs/development.md) | run it locally, run the tests, see all settings and where things are in the code |
| [docs/roles-and-applications.md](docs/roles-and-applications.md) | register an application, understand role resolution, promote users and superusers |
| [docs/sessions-and-refresh-tokens.md](docs/sessions-and-refresh-tokens.md) | understand access and refresh tokens, `/auth/refresh`, `/auth/logout` |
| [docs/openrouter-keys.md](docs/openrouter-keys.md) | see how each user's OpenRouter key is stored and read |
| [docs/releases.md](docs/releases.md) | release a change, promote a version to prod, roll back, see which version needs which |
| [docs/deployment.md](docs/deployment.md) | operate the server stacks: configuration, exposure, restart, troubleshooting, copying data between environments |
| [docs/error-log.md](docs/error-log.md) | find the daily error files on the server and read them |

Server-wide tutorials (updater, backups, restore, certificates) are written once, in
[GRIPL-v2/docs](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/tree/dev/docs), and apply to this service as well.

## Quick start

```bash
cp .env.example .env
sed -i "s|^SECRETS_ENCRYPTION_KEY=.*|SECRETS_ENCRYPTION_KEY=$(openssl rand -base64 32 | tr '+/' '-_')|" .env
docker compose up --build
curl http://localhost:8100/health        # {"status":"ok","version":"dev"}
```

Swagger UI is at <http://localhost:8100/docs>. Tests: `pip install -r requirements-dev.txt`, then
`SECRETS_ENCRYPTION_KEY=$(openssl rand -base64 32 | tr '+/' '-_') pytest`. Details: [docs/development.md](docs/development.md).

## Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/health` | none | liveness; returns the build label (`version`, e.g. `v1.2.3`; `dev` for a local build) |
| `POST` | `/auth/register` | none | create an account (email, username, password) |
| `GET` | `/auth/register/genuser` | none | suggest a random unique username |
| `POST` | `/auth/login` | none | OAuth2 password form (`username` accepts email or username) → access token (carrying `app_roles` and `is_superuser`), refresh token, profile |
| `POST` | `/auth/refresh` | refresh token | new access token and new refresh token ([details](docs/sessions-and-refresh-tokens.md)) |
| `POST` | `/auth/logout` | refresh token | end the session |
| `GET` | `/.well-known/jwks.json` | none | the RSA public signing key in JWK format; how every project verifies tokens |
| `GET` | `/applications` | any user | the role registry |
| `PUT` | `/users/{id}/roles/{app_id}` | superuser or admin of that app | assign a user's role for one app |
| `PUT` | `/users/{id}/superuser` | superuser and their own password | grant or revoke the superuser tier |
| `GET` | `/users/me` | self | own profile, including the user's OpenRouter key if set |
| `PUT` | `/users/me` | self | set or clear the own OpenRouter key |
| `DELETE` | `/users/me` | self and own password | delete the own account |

## Who depends on it

| Project | What it uses |
|---|---|
| GRIPL ([GRIPL-v2](https://github.com/DBIS-Legal-LLMs/GRIPL-v2)) | JWKS verification and `app_roles.gripl` in the backend; login, refresh and logout through its frontend's session routes; `GET /users/me` for the user's OpenRouter key |
| RAGulate ([RAGulate_v2](https://github.com/DBIS-Legal-LLMs/RAGulate_v2)) | JWKS verification in the backend; login, refresh and logout through its frontend's session routes |

Both need auth-service v0.1.0 or later for the refresh flow. Promote auth-service to prod before a project that needs a newer feature;
the list of minimum versions is planned in [#32](https://github.com/DBIS-Legal-LLMs/auth-service/issues/32), see [docs/releases.md](docs/releases.md).

## Not built yet

- An admin UI: roles and superusers are managed with `scripts/admin_user.py` and the API, the first superuser with `scripts/promote_superuser.py`.
- Read and update of profile fields other than the OpenRouter key; a lookup of other users (username to id).
- Registration of applications by the applications themselves instead of the script ([#22](https://github.com/DBIS-Legal-LLMs/auth-service/issues/22)).
- Validating a saved OpenRouter key against OpenRouter ([#24](https://github.com/DBIS-Legal-LLMs/auth-service/issues/24)).

## Tech stack

[FastAPI](https://fastapi.tiangolo.com/), MongoDB via [PyMongo](https://pymongo.readthedocs.io/), `python-jose` and `cryptography`
(RS256 JWT and JWKS), `passlib` with `bcrypt` (passwords), [Pydantic](https://docs.pydantic.dev/), Docker Compose. Extracted from
RAGulate_v2's original auth code. Design background: [GRIPL-v2#32](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/issues/32) and
RAGulate_v2#121 to #123.
