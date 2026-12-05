# Design: PostgreSQL persistence for multi-pod Hermes

Status: draft for owner review. Base: Hermes Agent `v0.23.6` (`a6d60eda2aa6d0bf59189a79647ca8e35600a141`), the pin of `jerbao/hermes-kubernetes`.

## 1. Goal

Run N Hermes gateway pods, each on a different Kubernetes node, against one PostgreSQL database.

- A failed upgrade must leave at least one pod serving, so Hermes can repair itself.
- Work must eventually spread across pods (stage 2).
- **Every** SQLite store moves to PostgreSQL, including features unused today (hosted rooms, kanban): they may be used later.

Non-goals:

- Webhook ingress for messaging platforms (Telegram, Discord and others keep one connection owner).
- Spreading terminal load: commands run on one SSH host regardless of pod count.
- Sending anything upstream before both stages work.

## 2. Measured starting point

### 2.1 SQLite stores in the code

Counted in `v0.23.6` application code (tests excluded). 65 application files open SQLite directly.

| Store | Contents | Code | Lines |
|---|---|---|---|
| `state.db` | sessions, messages, leases, admissions, hosted rooms (45 tables, 23 of them hosted rooms) | `persistence/sqlite/` behind the `persistence/` Protocols | 44,704 |
| `kanban.db` | kanban board | `hermes_cli/kanban_db*` | 10,541 |
| `metrics.sqlite3` | shared metrics | `hermes_cli/observability/shared_metrics*` | 10,259 |
| `cron/executions.db`, `deliveries.db` | cron runs and deliveries | `cron/executions.py`, `delivery_queue.py`, `incidents.py`, `notepad.py` | 1,656 |
| `response_store.db`, run idempotency | API server responses and runs | `gateway/platforms/api_server_*` | 788 |
| `verification_evidence.db` | verification evidence | `agent/verification_evidence.py` | 807 |
| `projects.db` | projects | `hermes_cli/projects_db.py` | 485 |
| plugin storage | plugin data | `plugins/plugin_storage.py` | 47 |

Only `state.db` sits behind a backend-neutral interface. The rest call `sqlite3.connect` directly (for example `hermes_cli/kanban_db_connect.py:67`).

### 2.2 The `state.db` interface

- `persistence/core/backend.py:43` `PersistenceStore`: 22 repository attributes. 35 Protocol classes, 638 public methods.
- The backend is chosen in `persistence_assembly.py:186-193`: a fixed `if provider == "sqlite"` branch. `_KNOWN_PROVIDERS = ("sqlite",)` at line 45. There is no extension point.
- `tests/contracts/` (179 test files) runs every repository against each registered backend. A backend registers through `tests/contracts/_<name>_backend.py`.
- Capability flags (`persistence/core/capabilities.py:14`) are ten booleans. Only `physical_admin=False` cleanly disables a surface.

### 2.3 Which repository methods the application calls

A pytest plugin wrapped each SQLite repository class and recorded every method called from application code (not from `persistence/` or `tests/`) over the gateway, agent, cron, hermes_cli, acp_adapter, tools and integration suites: 6,755 test files, 6,631 passed. Of the 124 that failed, 56 could not be collected (`ModuleNotFoundError`, a dependency missing from the venv), and 52 of the 56 failures also failed in an earlier pass. One failure involves the probe itself (`tests/gateway/test_sessiondb_loop_guard.py`).

All 22 repositories are used by application code, 446 distinct methods (488 counting methods only tests call):

| Repository | Methods used | Repository | Methods used |
|---|---|---|---|
| sessions | 70 | runtime | 17 |
| coordination | 70 | routing | 13 |
| messages | 53 | usage_analytics | 13 |
| admissions | 29 | worker_executions | 12 |
| hosted_rooms | 28 | usage | 8 |
| hosted_room_driver | 26 | hosted_room_attachments | 8 |
| lineage | 22 | state_meta | 4 |
| bindings | 22 | hosted_room_policy | 4 |
| maintenance | 18 | hosted_room_replicas | 4 |
| hosted_room_peers | 18 | search | 3 |
| | | health | 2 |
| | | profile_identity | 2 |

Since every store moves anyway (D1), the contract suite, not this list, defines done. The list orders the work and shows which methods have no application caller.

### 2.4 SQLite-specific code in the current backend

Occurrences in `persistence/sqlite/`: `sqlite3.` 580, `PRAGMA` 106, `BEGIN IMMEDIATE` 45, `CREATE TRIGGER` 34, `INSERT OR IGNORE/REPLACE` 40, `rowid` 127, `execute`/`executemany` calls 1,534. The SQLite backend cannot be translated mechanically; the PostgreSQL backend is written against the Protocols.

`persistence/conversation/messages.py:77` stores structured content behind `"\x00json:"`. PostgreSQL `text` rejects NUL.

### 2.5 Single-node assumptions

| Mechanism | Where | Breaks across nodes because |
|---|---|---|
| Cross-process locks by `fcntl.flock` | `persistence/sqlite/_state/dbfile.py:781`, `gateway/status.py:930` | flock works within one host only |
| Cron tick lock `.tick.lock` | `cron/scheduler.py:3` | file lock |
| "Owner is dead" by local PID | `agent/subagents/background.py:497`, `gateway/delivery_ledger.py:329`, lease holders `pid=<n>` (`persistence/authority/coordination.py:133`) | pod B cannot see pod A's PIDs |
| One authority epoch per profile | `runtime_epoch` single row (`persistence/sqlite/_schema_ddl.py:265`); `begin_epoch` refuses while another process owns the profile (`persistence/authority/runtime.py:534`) | one owner per profile by design |
| Turn claims fenced by epoch | `admissions.claim` checks the epoch first (`persistence/authority/admissions.py:263`); boot `recover` marks foreign-epoch turns `unknown` (`:306`) | a second owner invalidates the first one's turns |
| Volume | Deployment `replicas: 1`, `strategy: Recreate`, PVC `ReadWriteOnce` (Longhorn) | one node mounts it at a time |

### 2.6 Cluster

- CloudNativePG is installed and runs 5 clusters (`keycloak-db` and `n8n-db` with 2 instances, PostgreSQL `18.6`).
- Longhorn supports `ReadWriteMany` (2 PVCs in use).
- 8 nodes: 3 control-plane (`k3s-server-1..3`) and 5 workers (`pve0..4`).

### 2.7 Platform connections

| Platform | Mode in Hermes | Several pods at once? | Source |
|---|---|---|---|
| Telegram | long polling | no: a second `getUpdates` gets `409 Conflict` | `plugins/platforms/telegram/adapter.py:2196`; core.telegram.org/bots/api (getUpdates and webhooks exclude each other) |
| Discord | gateway WebSocket | no: one connection receives the events; sharding only splits by guild | discord.com/developers/docs/events/gateway (Sharding; 1000 `IDENTIFY` per day, exceeding it resets the token) |
| WhatsApp | bridge | no: the adapter reports `whatsapp_bridge_conflict` | `plugins/platforms/whatsapp/adapter.py:984` (code only; no external source found) |
| API server (Desktop, Webapp) | HTTP | yes | `gateway/platforms/api_server.py:3892` |

Decision: no webhooks for now. Each platform connection has one owner pod; another pod takes it over when the owner dies.

## 3. Lessons from upstream PR #118142 (nuffin)

Read at head `eb9dca8439`. Reuse:

1. `pg_advisory_xact_lock(hashtextextended(key, 0))` before checking a row that may not exist yet, with keys sorted when several are taken (`state_store_postgresql.py:241`).
2. Leases and fences on the server clock (`clock_timestamp()`), never the client clock.
3. Fail closed: when PostgreSQL is configured and unreachable, raise a typed error; never fall back to SQLite silently. DSN from an environment variable only.
4. Compound writes on one transaction (`SELECT ... FOR UPDATE` plus `RETURNING`).
5. Search with a generated `tsvector` column and a GIN index, plus a parameterized parser of the FTS5 query subset.
6. Structured content with an ASCII prefix instead of `\x00json:` (`state_store_postgresql.py:659`), and escape the literal prefix.
7. Message order by an `IDENTITY` column, not by timestamps.

Avoid:

1. Every pod requires the exact migration head (`state_store_alembic/runner.py:151`): during a rolling update the new pod's migration makes the old pods fail. Migrations here must be expand/contract.
2. Owner liveness by local PID (`tools/async_delegation_ledger_postgresql.py:274`).
3. Schema name from a hash of the filesystem path (`state_store.py:804`): pods mounting at different paths split the data.
4. A hand-written connection pool with session-level `SET search_path`.
5. The greptile P1 (store cache not keyed by profile) does not apply to `v0.23.6`: `gateway/session_persistence.py:190` already keys by `scope.profile_dir`.

## 4. Decisions

| # | Decision | Status |
|---|---|---|
| D1 | All SQLite stores move to PostgreSQL, used or not | owner |
| D2 | PostgreSQL by CloudNativePG in the cluster, 3 instances, one per node (`podAntiAffinityType: required`) | owner |
| D3 | Final target is stage 2 (distribution); stage 1 (failover) first | owner |
| D4 | No webhook ingress; one owner pod per platform connection | owner |
| D5 | Nothing goes upstream before both stages work | owner |
| D6 | The `state.db` backend is a plugin in this repository; core changes are numbered patches in `hermes-kubernetes` | owner |
| D7 | Driver: `psycopg` 3 with **one `psycopg_pool.ConnectionPool` per pod**, shared by every profile the pod serves; schema-qualified SQL instead of `SET search_path`; connects to the CNPG read-write service (primary only) | owner |
| D8 | Migrations are versioned, run under an advisory lock, expand/contract only, and **each migration is one transaction** (all or nothing); a pod accepts any schema at or above its minimum | owner |
| D9 | One PostgreSQL schema per Hermes profile, named from the profile name, not a path | owner |

D7 sizing. The 3 CNPG instances are not 3 pools: only the primary accepts writes, the other two are replicas for failover. Pools live in the Hermes pods. `psycopg_pool` defaults to `min_size=4` per pool (psycopg.org/psycopg3/docs/api/pool.html); PostgreSQL defaults to `max_connections` "typically 100" (postgresql.org/docs/18/runtime-config-connection.html), and no CNPG cluster here overrides it. One pool per profile would need 3 pods x 9 profiles x 4 = 108 idle connections, above the default. One pool per pod with `min_size=2`, `max_size=10` keeps 3 pods at 6 to 30. `max_size` is set from measured concurrency in S1.2, not guessed.

D8 limit. PostgreSQL DDL is transactional (wiki.postgresql.org/wiki/Transactional_DDL_in_PostgreSQL:_A_Competitive_Analysis), so a migration of tables, columns and constraints commits or rolls back whole. `CREATE INDEX CONCURRENTLY` "cannot" run inside a transaction block (postgresql.org/docs/18/sql-createindex.html); a plain `CREATE INDEX` can, but blocks writes on that table while it builds. Index builds on large tables (`messages` of a 2.4 GB profile) are therefore a separate, idempotent step after the transactional migration: build concurrently, check `pg_index.indisvalid`, drop and rebuild an invalid one. Code never depends on a new index existing.

## 5. Stage 1: every store on PostgreSQL, one serving pod

### 5.1 Shape

```text
node A              node B              node C
hermes pod (lead)   hermes pod (ready)  hermes pod (ready)
     \                  |                  /
      +------ PostgreSQL (CNPG, 3 instances, one per node) ------+
```

- One pod holds the **lead lease** in PostgreSQL and serves everything: platform connections, cron tick, turns, API.
- Standby pods start, pass readiness, renew a heartbeat and wait for the lead lease.
- When the lead dies, its lease expires; a standby takes it, begins a new authority epoch (`begin_epoch`), runs boot recovery (turns of the old epoch become `unknown`, as upstream already does) and connects the platforms.
- Upgrade: a new pod comes up as standby; if it fails readiness, the old lead keeps serving. Handover happens only to a healthy pod.

### 5.2 Work items

| # | Item | Form | Notes |
|---|---|---|---|
| S1.1 | Provider hook: select a persistence backend from a plugin | patch | Same shape as upstream PR #160383 (`persistence/core/provider.py`, `persistence_assembly.py`, `plugins/persistence_providers/`). Also removes the SQLite-only paths in `storage_health`, `store_location`, `live_stores`, `close_*`, `transcript_write_patience_s` (`persistence_assembly.py:57`, `:312-362`, to be confirmed). |
| S1.2 | PostgreSQL backend for all 21 repositories plus `health` | plugin (this repo) | Passes `tests/contracts/` through `tests/contracts/_postgres_backend.py`. Hosted rooms included (D1). |
| S1.3 | Store interfaces plus PostgreSQL for kanban, cron, projects, metrics, API responses and idempotency, verification evidence, plugin storage | patch per store | Each gets a narrow interface in core and a SQLite and a PostgreSQL implementation. |
| S1.4 | Locks: `flock` and the cron `.tick.lock` become PostgreSQL leases | patch | `gateway/status.py:930`, `cron/scheduler.py:3`, `persistence/sqlite/_state/dbfile.py:781`. |
| S1.5 | Liveness: pod identity (pod name plus start time) with a heartbeat row; "owner is dead" means heartbeat expired | patch | Replaces the PID checks in §2.5. Lease holders carry the pod identity. |
| S1.6 | Lead lease: who serves platforms, cron and turns | patch | Uses S1.5. Standby pods report ready without serving. |
| S1.7 | Import of existing SQLite data | plugin command | Current sizes: `state.db` 2.16 GB, `profiles/analista` 2.41 GB, `profiles/testador` 0.73 GB, `profiles/revisor` 0.21 GB, `profiles/pesquisa` 0.18 GB, five smaller profiles under 10 MB. Offline snapshot, integrity check, parent-first session order, identity sequences reset (as in #118142). |
| S1.8 | Files on the volume | manifests | `attachments` (271 MB), `sessions`, `skills`, `plugins`, `checkpoints`, `cache` are not SQLite. Stage 1 moves the volume to Longhorn `ReadWriteMany` so a standby on another node can mount it. Measured before the move: write patterns that assume one writer. |
| S1.9 | CNPG cluster, Deployment `replicas: 3` with `RollingUpdate`, pod anti-affinity, readiness on lead/standby state | manifests | Private manifests repository. |
| S1.10 | CI with a real PostgreSQL | CI | Same pattern as upstream `.github/workflows/remote-backends.yml`: a throwaway service and the contract suite against it. |

### 5.3 Done when

- `tests/contracts/` passes against the PostgreSQL backend with every capability the SQLite backend declares.
- A SQLite store opened anywhere in application code is a failure in CI (a grep guard on `sqlite3.connect` outside the SQLite implementations).
- On the cluster: kill the lead pod; a standby on another node serves within the lease TTL; no session loses committed messages.
- On the cluster: deploy a broken image; the old lead keeps serving.

## 6. Stage 2: distribution

### 6.1 Why it is a core change

Upstream models one owner per profile: a single `runtime_epoch` row, `begin_epoch` refusing a second owner, turn claims fenced by that epoch, and boot recovery that marks other epochs' turns `unknown` (§2.5). Several pods processing turns at once contradicts that model. No plugin can change it.

### 6.2 Shape

- **Authority per pod.** Each pod has its own epoch (a row per pod instead of a singleton). A turn claim is fenced by the claiming pod's epoch.
- **Owner per session.** The existing per-session turn lease (`coordination.try_acquire_turn_lease`) decides which pod runs a session's turn. Different sessions run on different pods.
- **Queue between pods.** An inbound message is admitted (`admissions.admit`) by the pod that owns the platform connection. Any pod with capacity claims the next queued turn of a session nobody runs. Replies go back through the connection owner.
- **Recovery per pod.** When a pod's heartbeat expires, only its own in-flight turns become `unknown`; other pods are untouched.
- **API server.** Requests reach any pod through the Kubernetes Service.
- **Cron.** One pod holds the tick lease and admits due jobs; any pod runs them.

### 6.3 Work items

| # | Item | Form |
|---|---|---|
| S2.1 | Per-pod epoch in `runtime`; `begin_epoch` no longer exclusive per profile | patch + plugin |
| S2.2 | `admissions.claim` and `recover` scoped to the pod's epoch | patch + plugin |
| S2.3 | Session ownership in `gateway/session_authority.py` through the turn lease | patch |
| S2.4 | Cross-pod dispatch: a claimer loop on every pod; reply routing to the connection owner | patch |
| S2.5 | Process-local state audit: caches, in-memory queues and timers in the gateway that assume they see every session (to be measured before S2.1) | measurement, then patches |
| S2.6 | Contract cases for two backends sharing one database (two pods) | tests |

### 6.4 Done when

- Two pods on different nodes run turns of different sessions at the same time.
- Killing one pod affects only the turns it was running.
- The same session never runs a turn on two pods at once (contract test with concurrent claimers).

## 7. Order

1. S1.10 (CI with PostgreSQL) and S1.2 skeleton: contract suite running against an empty backend.
2. S1.1 provider hook.
3. S1.2 repositories, in contract-suite order; hosted rooms last.
4. S1.5, S1.4, S1.6: liveness, locks, lead lease.
5. S1.3 other stores, one at a time.
6. S1.7 import, S1.8 volume, S1.9 manifests; cluster tests of §5.3.
7. Stage 2 from S2.5 (measurement) onwards.

## 8. Risks

| Risk | Effect | Mitigation |
|---|---|---|
| Upstream changes `persistence/` Protocols on each release | plugin and patches break on update | contract suite in CI on every adopted release; patches small and isolated |
| Upstream adds a new SQLite store | silent SQLite use on a multi-pod deploy | CI grep guard on `sqlite3.connect` (§5.3) |
| Platform reconnect storms during failover | Discord resets the bot token after 1000 `IDENTIFY` per day | lead lease with a minimum hold time; reconnect backoff |
| `ReadWriteMany` volume write races | corrupted files on the shared volume | measure single-writer assumptions before S1.8 |
| Expand/contract discipline broken by one migration | rolling update kills old pods | migration check in CI: the previous release's code runs against the new schema |

## 9. Open questions

1. S1.1: which `persistence_assembly.py` functions besides `_assemble` assume SQLite (`storage_health`, `store_location`, `live_stores`, `close_*`). Reported by a model review, not yet read.
2. S1.8: whether stage 1 needs `ReadWriteMany` for every folder or only some can move into PostgreSQL.
3. S2.5: size of the process-local state in the gateway.
4. Final count of used methods including the re-measured `hermes_cli` suites (§2.3).