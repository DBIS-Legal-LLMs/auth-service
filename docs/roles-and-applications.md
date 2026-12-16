# Roles and applications

Every project that uses auth-service (GRIPL, RAGulate, future ones) is an **application** with its own role vocabulary. The service
owns the bookkeeping (who has which role); what a role may *do* is each project's own concern. Adding a project:
[../INTEGRATION.md](../INTEGRATION.md). The server tasks (promote someone, change a role) as a checklist:
GRIPL-v2's [users-and-roles.md](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/blob/dev/docs/users-and-roles.md).

## The application registry

One document per app in the `applications` collection:

```json
{ "_id": "gripl", "display_name": "GRIPL",
  "roles": [ {"key": "admin", "label": "Admin"}, {"key": "dpo", "label": "Data Protection Officer"},
             {"key": "researcher", "label": "Researcher"}, {"key": "user", "label": "End User"} ],
  "default_role": "user" }
```

- The id is the key in the token's `app_roles` claim: 2 to 40 characters of lowercase letters, digits and hyphens.
- `roles` **must** contain `admin` (the superuser tier resolves to it) and `user`; `default_role` is always `user`, so "no role yet" is
  named the same in every project. More roles are allowed.
- Registering is a rare deployment-time action and **not an HTTP endpoint**. Run the script inside the container of the stack:

  ```bash
  docker compose exec auth-service python scripts/register_application.py gripl --name "GRIPL" \
      --role admin=Admin --role dpo="Data Protection Officer" --role researcher=Researcher --role user="End User"
  docker compose exec auth-service python scripts/register_application.py --list
  ```

  `--overwrite` replaces an existing registration. Do not remove a role key people already hold.
- `GET /applications` (any logged-in user) returns the registry, for admin screens and new consumers.

## How a role is resolved

Every access token carries the fully resolved role for **every** registered app, so a project reads its own key and ignores the rest:

```json
"app_roles": { "gripl": "researcher", "ragulate": "user" }
```

Resolution (`app/services/role_resolution.py`) happens when a token is issued, at login **and at every refresh**:

1. a global superuser is `"admin"` for every app;
2. otherwise the user's explicitly assigned role for the app;
3. otherwise the app's `default_role`.

The token is therefore always correct. The result is also written back to the user document (`app_roles`), so it stays readable in
the database: registration stores every app's `default_role`, and every login or refresh fills in the apps the user has no entry for yet
(`"admin"` for a superuser). Existing entries are never overwritten. One consequence: once an entry has been filled in, it no
longer follows a later change of the app's `default_role`; it stays until someone assigns a role explicitly.

A role change reaches the user at the **next refresh** (within one access token lifetime, 15 minutes), not instantly and without a new
login. [sessions-and-refresh-tokens.md](sessions-and-refresh-tokens.md).

## Assigning roles

`PUT /users/{id}/roles/{app_id}` with `{"role": "<key>"}`: the caller must be a global superuser or an admin of that app. It refuses
with `409` if the target is a superuser. The script wraps it, logging in as you (it asks for your username and password, or reads
`ADMIN_USER` and `ADMIN_PASSWORD`):

```bash
docker compose exec auth-service python scripts/admin_user.py role <user> gripl researcher
docker compose exec auth-service python scripts/admin_user.py show <user>      # id, superuser flag, roles; needs no login
```

`<user>` is a username or an e-mail address. Refused attempts are logged ([error-log.md](error-log.md)).

## The global superuser tier

A user with `is_superuser: true` is `admin` of every app, now and for apps registered later. The tokens carry `is_superuser` too.

- **First superuser:** no API path exists (every route that grants it needs a superuser), so run once
  `docker compose exec auth-service python scripts/promote_superuser.py <email-or-username>`. It **refuses to run once a superuser exists**.
- **Everybody else:** `PUT /users/{id}/superuser`, which needs a superuser caller **and their own current password** (a valid token is not
  enough). The script wraps it:

  ```bash
  docker compose exec auth-service python scripts/admin_user.py superuser <user>
  docker compose exec auth-service python scripts/admin_user.py superuser <user> --revoke
  ```

- The last superuser cannot be demoted (`409`) and cannot delete their own account (`DELETE /users/me`); promote a replacement first.
- Demoting a superuser or deleting an account also deletes the user's refresh tokens, so they cannot renew a session minted with the old tier.
