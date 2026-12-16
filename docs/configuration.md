# Configuration

rosso reads its settings from environment variables, and from `backend/.env` during
development. Everything about reading, such as the description of what you want to read,
is in the settings dialog instead.

## Hosting

The container listens on port 3008, runs as user 1000, and keeps its database in `/data`.
Mount a directory there that this user can write to.

**rosso has no login.** It serves every request that has an `X-Auth-Request-User` header
and answers `401` to the rest. A reverse proxy has to do three things:

1. Ask for a login, for example with
   [oauth2-proxy](https://oauth2-proxy.github.io/oauth2-proxy/).
2. Remove any `X-Auth-Request-User` header that the client sent. Otherwise anyone can get
   in by sending one.
3. Set the header on requests from people who are logged in.

Make sure that rosso's port can't be reached past the proxy.

## Variables

| Variable | Default | Purpose |
|---|---|---|
| `ROSSO_BIND` | `0.0.0.0:3008` | Address and port to listen on |
| `ROSSO_DB_PATH` | `rosso.db` | SQLite file. The container uses `/data/rosso.db`. |
| `STATIC_DIR` | `./dist` | The built frontend. The container sets this. |
| `DEV_AUTH` or `ROSSO_OPEN` | unset | `1` lets everyone in without the header. For development only. |
| `RUST_LOG` | `info,rosso_backend=debug` | Log filter |

### Language model

| Variable | Default | Purpose |
|---|---|---|
| `ROSSO_OLLAMA_URL` | unset | Ollama's address. Without it there are no summaries, scores or digests. |
| `ROSSO_LLM_MODEL` | `gemma4:e4b-mlx` | Model that summarises and scores. Can also be picked in settings. |
| `ROSSO_EMBED_MODEL` | `embeddinggemma:300m` | Embedding model that finds duplicate stories |
| `ROSSO_LLM_CONCURRENCY` | `1` | Items handed to the model at the same time |

Pull both models in Ollama first.

### Fetching

| Variable | Default | Purpose |
|---|---|---|
| `ROSSO_EXTRACT` | `1` | `0` never fetches articles and shows feeds as published |
| `ROSSO_EXTRACT_ALLOW_PRIVATE` | unset | `1` allows articles on private addresses. This turns off [a protection](../SECURITY.md#trust-boundaries), so use it only for a feed on your own network. |
| `ROSSO_FETCH_CONCURRENCY` | `4` | Feeds fetched at the same time |
| `ROSSO_POLL_TICK_S` | `60` | Seconds between checks for feeds that are due, at least 10 |
| `ROSSO_MAX_FEED_MB` | `16` | Largest feed that is accepted, 1 to 256 |

Each feed is checked every 15 minutes to 6 hours, depending on how often it publishes. A
feed that asks for a longer interval gets it.
