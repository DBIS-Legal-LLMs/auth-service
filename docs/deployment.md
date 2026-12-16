# Deployment and server operations

On the shared server auth-service runs as two independent stacks: `/srv/gripl/prod/auth` and `/srv/gripl/dev/auth`. Each has its own
MongoDB, its own RSA signing key (a token minted on dev is never accepted by prod) and its own `SECRETS_ENCRYPTION_KEY`. The server layout,
the updater, backups, restore, HTTPS and the server-wide troubleshooting are written once, in GRIPL-v2's
[docs](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/tree/dev/docs) (start with `server-operations.md`) and apply to this service as well.
This page only holds what is specific to auth-service. Run every command below in the stack folder `/srv/gripl/<env>/auth`.

## The stack folder

```
/srv/gripl/<env>/auth/
  compose.yaml   symlink to repo/deploy/docker-compose.yml (this repository, branch main for prod, dev for dev)
  .env           the stack's configuration and secrets, not in git (template: deploy/env.example)
  logs/          the daily error log, created by Docker, not in git, not in backups
  repo/          checkout the updater keeps current
```

Services: `auth-service` and `auth-mongo` (MongoDB, no published port). The stack is created with GRIPL-v2's `deploy/scripts/init-stack.sh`
and kept current by the timer that runs `update-stack.sh` (shared script, in GRIPL-v2); it pulls the image tag in `IMAGE_TAG`
(`prod`, `dev`, or a pinned `X.Y.Z`).

## Configuration (`.env`)

`deploy/env.example` documents every line. The ones that matter:

| Variable | Meaning |
|---|---|
| `ENVIRONMENT`, `COMPOSE_PROJECT_NAME`, `IMAGE_TAG` | `prod`/`dev`; decides the Docker network `dbis-<env>`, the project name and the image tag |
| `MONGO_ROOT_PASSWORD`, `SECRETS_ENCRYPTION_KEY` | secrets; the compose file refuses to start without them. Use a **different** encryption key on dev and prod. Changing a secret after the database exists does not change the database's own password |
| `AUTH_EXPOSE`, `AUTH_HOST`, `ALLOWED_CIDRS`, `CORS_ALLOWED_ORIGINS` | whether and how the service gets its own public name, see below |
| `ACCESS_TOKEN_EXPIRE_MINUTES`, `REFRESH_TOKEN_EXPIRE_DAYS` | token lifetimes, see below |
| `LOG_RETENTION_DAYS` | days of error log files to keep (default 30), see [error-log.md](error-log.md) |
| `MEM_AUTH`, `MEM_MONGO` | container memory limits |

After editing `.env`, apply it with `docker compose up -d` (only what changed restarts).

## Reachability and `AUTH_EXPOSE`

- Inside the environment network the service is `http://auth-service:8000`. GRIPL's and RAGulate's server code call it there; the name must
  not change.
- By default (`AUTH_EXPOSE=false`) there is **no public route**. GRIPL's frontend server proxies the `/auth/*` calls of the browser to it.
- `AUTH_EXPOSE=true` gives it its own host name (`AUTH_HOST`, an `nip.io` name built from the VM's address, so it changes when the
  address changes), restricted to `ALLOWED_CIDRS`, with per-IP rate limits on `/auth/login` and `/auth/register` and the API docs
  (`/docs`, `/redoc`, `/openapi.json`) blocked. Needed only if a browser must call it directly; add that origin to `CORS_ALLOWED_ORIGINS`.

## Token lifetimes

Both stacks run with the same lifetimes: an access token lives 15 minutes (`ACCESS_TOKEN_EXPIRE_MINUTES`) and a login session 30 days
(`REFRESH_TOKEN_EXPIRE_DAYS`). They come from the stack's `.env` and, if absent, from the defaults in `deploy/docker-compose.yml`. Prod ran
with 480 minutes before the refresh tokens were released and was set back to 15; check that line when a stack is set up from an old `.env`.
A change applies to tokens issued afterwards, after `docker compose up -d`. How the tokens behave:
[sessions-and-refresh-tokens.md](sessions-and-refresh-tokens.md).

## Daily tasks

```bash
docker compose ps                                  # state and health
docker compose logs --tail 80 auth-service         # console log (everything); warnings and errors are also in logs/
docker compose restart auth-service                # restart without recreating
docker compose exec auth-service python -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:8000/health').read())"
docker compose exec auth-service python scripts/admin_user.py show <user>      # look at one account
```

Promote someone, change a role, register an application: [roles-and-applications.md](roles-and-applications.md). Update by hand,
switch the updater off, make and restore a backup: GRIPL-v2's `server-operations.md` (the updater dumps the `auth_db` database before every
update; a restore drops and reloads it). After restoring a backup, log everybody out by dropping the sessions, see
[sessions-and-refresh-tokens.md](sessions-and-refresh-tokens.md). A look into the database:

```bash
docker compose exec auth-mongo sh -c 'mongosh -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin auth_db'
```

Stop the stack without losing data with `docker compose down`; **never add `-v`**, it deletes the database and the signing key.

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| The stack does not start, the message says `set ... in .env` | a required line (`MONGO_ROOT_PASSWORD`, `SECRETS_ENCRYPTION_KEY`, `ENVIRONMENT`, `IMAGE_TAG`) is missing | fix `.env`, `docker compose up -d` |
| Everybody has to log in again, tokens are rejected | the signing key changed (the `auth-keys` volume was lost or recreated), or the refresh tokens were dropped | expected after those actions; logins work again at once |
| Dev tokens are rejected by prod, or the other way round | each environment has its own signing key | on purpose |
| GRIPL says the token carries no GRIPL role (`403`) | GRIPL is not registered in this stack | `register_application.py`, see [roles-and-applications.md](roles-and-applications.md) |
| A user's role change does not show | roles are part of the token | it arrives at the next refresh (up to 15 minutes) |
| `GET /users/me` answers `500` for one user, `SECRET_UNDECRYPTABLE` in the log | `SECRETS_ENCRYPTION_KEY` was changed or lost after that user saved their key | the user saves the key again, or clear it ([openrouter-keys.md](openrouter-keys.md)) |
| `429` on login or register | per-IP rate limit, only where `AUTH_EXPOSE=true` | wait a minute |
| A failure the user saw, nothing obvious | | `grep -h ... logs/*.log` ([error-log.md](error-log.md)), then `docker compose logs --tail 200 auth-service` |

## Copy data between environments

| Script | What it does |
|---|---|
| `deploy/scripts/clone-prod-to-dev.sh [--yes]` | Replaces the dev database with a copy of prod (users, roles, application registry). Prod is only read. Use it to test a release against real data. |
| `deploy/scripts/clone-dev-to-prod.sh [--force] [--keep-dev-stopped] [--yes]` | One-time cutover: copies the dev database into an **empty** prod, so the people working on dev log in on prod with the same accounts and user ids. Dev is only read. |

Both keep the RSA signing key of each environment separate, do not copy the sessions (`refresh_tokens`), and remove the stored OpenRouter
keys from the copy, because they are encrypted with the source environment's `SECRETS_ENCRYPTION_KEY` and cannot be read in the other
one (users enter their key again under Account Settings; if both stacks deliberately share one key, `clone-dev-to-prod.sh` keeps them).

`clone-dev-to-prod.sh` stops the auth-service containers of both stacks while it copies, refuses a prod that already has users (unless
`--force`, which replaces prod's database), refuses an empty dev, starts dev again at the end and prints user and application counts of
both sides. Everyone logs in once more afterwards. Run it together with its GRIPL counterpart, since GRIPL's data is owned by the auth
user id: [move-dev-to-prod.md](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/blob/dev/docs/move-dev-to-prod.md).
