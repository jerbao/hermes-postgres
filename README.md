# hermes-postgres

PostgreSQL persistence for [Hermes Agent](https://github.com/NousResearch/hermes-agent), so several Hermes gateway pods on different Kubernetes nodes can share one database.

Status: **design**. No code yet. The plan is in [`docs/design.md`](docs/design.md).

## Why

Hermes keeps its state in SQLite files on one volume. That pins a deployment to one process on one node: a failed upgrade leaves no running gateway, and load cannot spread across nodes. This project moves every SQLite store to PostgreSQL in two stages:

1. **Stage 1 — failover.** Every store moves to PostgreSQL; one pod serves, others stand by on other nodes and take over when it dies.
2. **Stage 2 — distribution.** Several pods serve at the same time and share the turns.

## Layout

| Piece | Where |
|---|---|
| PostgreSQL backend for the `persistence/` Protocols (`state.db`) | this repository, as a Hermes plugin |
| Core changes Hermes needs (provider hook, store interfaces, leases, liveness) | numbered patches in [`jerbao/hermes-kubernetes`](https://github.com/jerbao/hermes-kubernetes) |
| PostgreSQL cluster, deployment, volumes | private manifests repository |

Upstream proposals go out only after both stages work.

## License

MIT
