# Verifying winter-test-service

The verification methods for a change to this repository.

## Commands

Run from the repository root, after `uv sync` and `(cd web && npm install)`.

| Method                          | Command                        |
| ------------------------------- | ------------------------------ |
| `winter-test-service:lint`      | `uv run ruff check .`          |
| `winter-test-service:format`    | `uv run ruff format --check .` |
| `winter-test-service:test`      | `uv run pytest`                |
| `winter-test-service:web-build` | `(cd web && npm run build)`    |

[CI](../../.github/workflows/ci.yml) runs all four on every push and pull request.

`uv sync` installs the dev tools (ruff, pytest, httpx) alongside the app dependencies. The suite needs no Postgres or
RabbitMQ: it runs the repository against in-memory SQLite and the broker against a fake `pika` connection. pytest sets
its own import paths (`.` and `api`), so no `PYTHONPATH` is needed.

## Manual testing

### Running stack (`winter-test-service:manual`)

No test covers the web UI or the services running together. Start the stack as
[Getting started](../../README.md#-getting-started) says. A pass shows an added item in the list, worker heartbeats
arriving, and the health badge reporting the api and the database up. For a change to `wts_messaging/`, start RabbitMQ
too: a pass also shows no publish warnings in the worker's log and the `heartbeats` queue filling, since the automated
tests use a fake broker.

## Tools

`tool:chaos` — the api's `/api/chaos/` endpoints and the `WTS_BOOT_DELAY_SECONDS` and `WTS_WORKER_CRASH_AFTER` settings
put the running stack into a failing state. The [README](../../README.md) describes each.
