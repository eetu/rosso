# rosso — repo overview

A background-polling feed reader with a local-LLM summary/scoring layer. Sibling
of `../chat`, `../scribe`, `../nib`; deployed by `../keel`; the LLM host is the
Mac mini provisioned by `../mini`.

## Layout

```text
backend/      Rust axum service — polling, storage, LLM jobs, serves the SPA
frontend/     SvelteKit SPA (pure client, built to dist/ and embedded)
integration/  spawned-binary tests: real backend, wiremocked feeds + Ollama
```

## Conventions

- **The LLM is optional, always.** Every LLM-derived column on `items` is
  nullable, work left undone is found from row state and tried again, and no reader
  path reads one without a fallback. A change that makes the reader depend on Ollama
  being up is a bug.
- **Auth is the edge's job.** `auth: "edge"` in keel: oauth2-proxy vouches, the
  binary only checks `X-Auth-Request-User` is present. Single user — there is no
  per-user scoping anywhere, and adding a second user means a schema change, not a
  filter.
- **Timestamps are ISO 8601 TEXT.** Never let a column mix storage classes;
  SQLite sorts INTEGER before TEXT, so one stray integer silently reorders a feed.
- **The schema is declarative and re-applied every boot.** `user_version` is
  informational and does not gate migrations — it is read only for genuine
  one-shot data fixes. Add columns via the add-if-missing helper, never by
  editing a `CREATE TABLE` and expecting an existing DB to follow.
- **Feed content is untrusted.** Sanitize before storing, cap every response body,
  and never build a filesystem path from it.
- **Memory is the binding constraint.** The target board is a 1 GB Pi 4 running
  the whole house catalog; rosso's cap is 256 MB. Bound concurrency and response
  sizes rather than assuming headroom.

## Working on this repo

- Run `./install-hooks.sh` once per clone. The pre-commit hook lints and
  format-checks the frontend or the Rust workspace, whichever has staged changes.
- `just` lists the recipes: `build`, `lint`, `format`, `test`, `test-integration`.
- A new or changed env var goes into `docs/configuration.md` and
  `backend/.env.example`.
- CI publishes the arm64 image as `ghcr.io/eetu/rosso:main`. `latest` and version
  tags appear only for `v*` git tags.
- Ports: backend `3008`, Vite `5173` (proxies `/api` and `/status`).
- `just dev` runs both; `DEV_AUTH=1` in `backend/.env` bypasses forward-auth.
- `ROSSO_OLLAMA_URL` unset = plain reader, no LLM features. That is a supported
  mode, not a broken one — test in it.
- Integration tests are `#[ignore]`: `just test-integration`. Use the recipe, not
  a bare `cargo test -p rosso-integration` — the harness spawns the *built*
  backend binary, which cargo will not rebuild for you when only backend sources
  changed. The suite then tests the previous build and cheerfully agrees with
  whatever you were about to conclude.

## Out of scope

- Third-party sync APIs (Fever, Google Reader) — the web UI is the only client.
- Multi-user anything.
- Server-side rendering; the SPA is pure client, `fallback: index.html`.
