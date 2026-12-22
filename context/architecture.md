# Architecture

The api and worker share one persistence layer (`wts_persistence/`): SQLAlchemy ORM entities and read/write repositories
behind Protocol interfaces, with a domain service in the api that owns the item-creation rules. Neither service writes
SQL directly.

The worker's broker access follows the same shape in `wts_messaging/`: a pika publisher behind a Protocol interface,
with pika confined to `wts_messaging/internal/`.

## Database schema

One table, `items`, which the api creates idempotently on startup and both the api and worker write to. Its columns are
mapped only in [entities.py](../wts_persistence/internal/entities.py). `source` is `api` for an item a user added and
`worker` for a heartbeat.
