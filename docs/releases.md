# Releases and promotion

Versions are computed, never typed. The branch rules, the commit prefixes and the promotion steps are the same as in GRIPL and are
explained once, in GRIPL-v2: [develop-and-release.md](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/blob/dev/docs/develop-and-release.md)
(branches, squash merge, prefix to version table) and [deploy-to-prod.md](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/blob/dev/docs/deploy-to-prod.md)
(promote, verify, roll back). What differs here:

- There is **one image**, `ghcr.io/dbis-legal-llms/auth-service`, with the tags `:dev`, `:sha-<commit>`, `:X.Y.Z` and `:prod`.
- The version is built into the image (build argument `APP_VERSION`, see `Dockerfile`) and returned by `GET /health` as
  `version` (`v1.2.3`; a pull request build is prefixed with its branch). A local build reports `dev`.
- Tags and GitHub Releases (`vX.Y.Z`) of this repository are independent of GRIPL's and RAGulate's.
- Only pushes to `dev` publish an image. `main` builds nothing: merging `dev` into `main` runs `.github/workflows/promote.yml`,
  which points `:prod` at the newest `:X.Y.Z` image (no rebuild) and clears the pre-release flag of the releases up to it.

## Release a change, step by step

1. Branch off `dev`, open a pull request into `dev`. The title must be a conventional commit (`feat: ...`, `fix: ...`, `docs: ...`,
   `feat!: ...` for a breaking change); the `PR title` check enforces it. CI runs the tests and builds the image without publishing it.
2. **Squash and merge** (the title becomes the commit). If the title is `feat:`/`fix:`/`perf:` or breaking, CI computes the next version,
   publishes `:dev`, `:sha-...` and `:X.Y.Z`, and creates the tag and a GitHub **pre-release**. Titles like `chore:` or `docs:` only rebuild `:dev`.
3. The dev stack on the server pulls `:dev` within a few minutes. Test there; `GET /health` shows the version that runs.
4. To go live, open a pull request `dev` -> `main` titled `chore: promote vX.Y.Z to prod` and merge it with **Create a merge commit**
   (never squash). The `Promote` workflow points `:prod` at `:X.Y.Z`, marks the release as the latest one, and the prod stack pulls it.
   It fails if a `feat:`/`fix:` commit is newer than the newest tag (the release build is still running: wait, re-run it) and warns
   about commits after the tag that are not in the image.
5. Check: `gh run list --workflow Promote --limit 2` (the summary says "Prod now runs vX.Y.Z"), and on the server
   `docker compose exec auth-service python -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:8000/health').read())"` in `/srv/gripl/prod/auth`.

The server updater runs by timer, so the stack may take until its next run (prod can be set to nightly, see GRIPL-v2's
[server-operations.md](https://github.com/DBIS-Legal-LLMs/GRIPL-v2/blob/dev/docs/server-operations.md)).

## Roll back

Run the **Promote** workflow by hand on `main` (Actions, *Run workflow*) with an older version. Or pin `IMAGE_TAG=X.Y.Z` in
`/srv/gripl/prod/auth/.env` (it ships as `prod`) and run `docker compose up -d`; set it back to `prod` afterwards. A rollback does not undo
data changes: auth-service has no schema migrations, but new fields written by a newer version stay in the database and are ignored.

## Dependencies between the projects

GRIPL and RAGulate depend on auth-service (token verification, `app_roles`, `/users/me`, and since v0.1.0 the refresh flow). Promote
auth-service to prod **before** a project that needs a new feature of it. The collected "needs at least" list is planned in
[auth-service#32](https://github.com/DBIS-Legal-LLMs/auth-service/issues/32); until it exists, check the project's release notes and the
table below.

| Version | What it introduced | Needed by |
|---|---|---|
| v0.1.0 | first release: everything before it, including refresh tokens (`/auth/refresh`, `/auth/logout`) | the session routes of the GRIPL and RAGulate frontends |
| v0.2.0 | the daily error log (`logs/` on the server) | nothing, operations only |

## Where it is implemented

| What | Where |
|---|---|
| Version rules (`fix:`/`perf:` patch, `feat:` minor, `!` or `BREAKING CHANGE:` major, others none) | `.github/scripts/next-version.sh`; run it in a checkout to see the next version |
| Test, version, image, release jobs | `.github/workflows/ci.yml` |
| Pull request title must be a conventional commit | `.github/workflows/pr-title.yml` |
| Move `:prod` to a version | `.github/workflows/promote.yml` |
