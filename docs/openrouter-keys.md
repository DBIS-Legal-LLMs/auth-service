# OpenRouter API key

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

The key is only checked for its length (200 characters at most); checking it against OpenRouter before saving is
[auth-service#24](https://github.com/DBIS-Legal-LLMs/auth-service/issues/24) and not built yet. `PUT /users/me` answers with the profile including
the key that was just saved, like `GET /users/me`; both are for the key's owner only.

Removing a user's key by hand (for example after a leak) is described in GRIPL-v2's
[users-and-roles.md](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/blob/dev/docs/users-and-roles.md#reset-a-users-openrouter-key).
