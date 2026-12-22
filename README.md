# ❄️ winter-test-service

A small full-stack application for exercising the service orchestration of [Winter Workspace](https://github.com/c5xlabs/winter-workspace): a React web UI, a FastAPI JSON API, a Postgres database, and a background worker that together record and list "items". It also exposes diagnostic controls that drive its runtime behavior on demand: crashes, slow boots, and error output.

## 🚀 Getting started

Every setting has a sensible default, so the whole stack runs locally with no configuration. It needs:

- **Docker**
- **[uv](https://docs.astral.sh/uv/)** — Python environment and dependency manager. Install: `curl -LsSf https://astral.sh/uv/install.sh | sh`.
- Python 3.13+
- Node 20+

```sh
# 1. Install dependencies (Python venv via uv, web deps via npm)
uv sync
( cd web && npm install )

# 2. Start Postgres in Docker — first, in its own terminal
#    (publishes localhost:5545, persists data in the named volume wts-pgdata)
docker run --rm --name wts-db \
  -e POSTGRES_USER=wts -e POSTGRES_PASSWORD=wts -e POSTGRES_DB=wts \
  -p 5545:5432 -v wts-pgdata:/var/lib/postgresql/data postgres:16

# 2b. (optional) Start RabbitMQ for the worker's heartbeat publisher.
#     Without it the worker just logs publish warnings and keeps running.
docker run --rm --name wts-rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management

# 3. Start the api, worker, and web UI — each in its own terminal
PYTHONPATH=.:api uv run python -m app
uv run python -m worker.main
( cd web && npm run dev )

# 4. Open the UI
open http://localhost:9000
```

`PYTHONPATH=.:api` puts the repo root (for the shared `wts_persistence`/`wts_logging` modules) and `api/` (for the `app` package) on `sys.path`; the worker needs only the root, which `python -m` already adds. The api binds `WTS_API_PORT` (`7503`) by default — no port argument needed. To point at your own Postgres instead of the container, set `DATABASE_URL`.

## 🧩 What runs

- **web** — a React + Vite single-page UI: lists items, adds items, shows an API/DB health badge, and can trigger a controlled API crash.
- **api** — a FastAPI/uvicorn service: serves item read/create and health, and exposes the diagnostic endpoints.
- **worker** — a background Python loop that writes a heartbeat row to the database on a fixed cadence, and publishes each heartbeat to a RabbitMQ queue.
- **db** — Postgres 16, run as a Docker container.
- **broker** — RabbitMQ. The worker publishes each heartbeat to a `heartbeats` queue. In [winter-dev](https://github.com/c5xlabs/winter-dev), the workspace Winter is developed in, this is one broker shared by every environment, with a per-env vhost provisioned by `winter workspace provision <env>` (see [Per-env RabbitMQ vhost](#per-env-rabbitmq-vhost) below).

Everything runs from source against one `uv`-managed virtualenv.

## ⚙️ Configuration

Everything is an environment variable with a default; override any of them in the shell. Defaults live in the code and in the [Getting started](#-getting-started) commands — there is no config file to edit.

| Variable | Default | Purpose |
|----------|---------|---------|
| `DATABASE_URL` | `postgresql://wts:wts@localhost:5545/wts` | api + worker database connection |
| `WTS_API_PORT` | `7503` | api listen port (and the web dev-server's `/api` proxy target) |
| `WTS_API_HOST` | `0.0.0.0` | api listen host |
| `WTS_WEB_PORT` | `9000` | web dev-server port |
| `WTS_BOOT_DELAY_SECONDS` | `0` | api: sleep this long before binding (simulate a slow boot) |
| `WTS_WORKER_INTERVAL_SECONDS` | `2` | worker: seconds between heartbeats |
| `WTS_WORKER_CRASH_AFTER` | `0` (never) | worker: exit(1) after this many ticks |
| `RABBITMQ_URL` | derived (see below) | worker: full AMQP URL — overrides the derived per-env URL |
| `RABBITMQ_HOST` / `RABBITMQ_PORT` | `localhost` / `5672` | worker: broker host/port when `RABBITMQ_URL` is unset |

Every default lives in the code (or `vite.config.ts` for the web port) — there is nothing to configure to run locally. The database host/port/credentials are all part of `DATABASE_URL`.

The broker is a **soft** dependency: if it can't be reached, the worker logs a warning and keeps writing DB heartbeats, retrying the publish each tick. So a missing or un-provisioned vhost shows up as recurring warnings rather than a dead worker.

### Per-env RabbitMQ vhost

The worker resolves its AMQP URL in this order:

1. `RABBITMQ_URL` if set — used verbatim.
2. else if `WINTER_ENV` is set (running inside a winter feature env) — `amqp://wts-<env>:wts-<env>@$RABBITMQ_HOST:$RABBITMQ_PORT/wts-<env>`, i.e. the per-env vhost + user provisioned by `winter workspace provision <env>`.
3. else — `amqp://guest:guest@localhost:5672/` (the default `/` vhost, for a plain local run).

In winter-dev, a `[[provision.resource]]` handler creates the vhost and user `wts-<env>` in the shared `wdv-rabbitmq` broker. Run `winter workspace env create <env>`, then `winter workspace provision <env>`, then start the services as winter-dev's [Running an environment](https://github.com/c5xlabs/winter-dev/blob/master/context/project.md#running-an-environment) says. `winter workspace provision <env> --stage resource --destroy` removes the vhost and user, along with the environment's Postgres database.

## 🔌 API

- `GET  /api/health` — `{status, db}`, where `db` is `ok` or `down`.
- `GET  /api/items` — recent items, newest first.
- `POST /api/items` — body `{ "label": "..." }`; inserts a `source='api'` row and returns it.
- `POST /api/chaos/crash` — hard-crash the api process (`os._exit(1)`).
- `POST /api/chaos/error-log?n=N` — write N error lines to stderr (default `5`).

Requests are logged to stdout; warnings and errors go to stderr.

## 📨 Messaging

The worker publishes each heartbeat as a persistent JSON message (`{env, tick, label}`) to a durable `heartbeats` queue in its resolved vhost (see [Per-env RabbitMQ vhost](#per-env-rabbitmq-vhost)). Inspect it in winter-dev's shared broker with:

```sh
docker exec wdv-rabbitmq rabbitmqctl list_queues -p wts-<env>     # message count
docker exec wdv-rabbitmq rabbitmqctl list_vhosts                  # confirm wts-<env> exists
```

## Contributing

winter-test-service is built by its maintainers and the agents they run. Ideas and suggestions are very welcome. [CONTRIBUTING.md](./CONTRIBUTING.md) says how a change lands here.

## License

Source-available under the Functional Source License 1.1 (FSL-1.1-ALv2). Each version converts to Apache License 2.0 two
years after it is made available. See [LICENSE](./LICENSE).
