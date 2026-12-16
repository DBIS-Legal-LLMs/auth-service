# Error log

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

How to look at the logs of a stack in general (container logs, finding a failure by request id for GRIPL) is in GRIPL-v2's
[server-operations.md](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/blob/dev/docs/server-operations.md#error-logs).
