# Sessions and refresh tokens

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
  password: browser JavaScript should never see it (GRIPL and RAGulate keep it in an httpOnly cookie, see [../INTEGRATION.md](../INTEGRATION.md)).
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
- To log everybody out (for example after restoring a backup, which also restores sessions that were revoked since), drop the
  collection and restart the service so the indexes are created again (run in the stack folder `/srv/gripl/<env>/auth`):

  ```bash
  docker compose exec auth-mongo sh -c 'mongosh --quiet -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin auth_db --eval "db.refresh_tokens.drop()"'
  docker compose restart auth-service
  ```

Lifetimes on the server: [deployment.md](deployment.md#token-lifetimes).
