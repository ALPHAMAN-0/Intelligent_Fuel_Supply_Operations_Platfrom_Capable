---
status: accepted
date: 2026-09-29
decision-makers: project maintainers
---

# SQLite file for durable state

## Context and Problem Statement

The backend stores demand history, world snapshots, plans, decisions, alerts, incidents and an audit log. The volume is small: about 12 demand rows per tick, plus JSON documents for plans and decisions. The system runs as one backend replica, and the brief asks for a one-command launch. Plans and decisions must survive a backend restart, and the store must not stop the decision loop when it fails. Which store should hold the state?

## Decision Drivers

* One command launches the whole stack
* Plans and decisions survive a restart
* A store failure must not stop decisions
* Few moving parts for a short build window

## Considered Options

* One SQLite file in WAL mode on a Docker volume, with tables created at startup
* Postgres in its own container
* In-memory state only
* A schema migration tool

## Decision Outcome

Chosen option: "One SQLite file in WAL mode on a Docker volume", because the data volume is small, it needs no extra container or network dependency, and it lets plans and decisions survive a restart. Any database error marks the store as degraded and the backend keeps running from memory.

### Consequences

* Good, because the whole stack runs with one Docker volume (`backend-data`) and no database container.
* Good, because a store outage does not stop decisions. Writes made during the outage are replayed when the store returns (covered by `server/tests/test_hardening.py`).
* Bad, because schema changes need code, not a migration script. Old rows are skipped, not converted (`server/tests/test_backend_units.py` checks this).
* Bad, because there is one writer at a time, which fits one backend replica only.
* Risk: on the Render free plan there is no persistent disk, so the database is lost on every deploy, restart or sleep (`render.yaml` comments).
* Risk: `server/pyproject.toml` still lists SQLAlchemy, asyncpg and aiosqlite, but the store uses the standard `sqlite3` module. The two manifests need to be reconciled.

### Confirmation

`server/fuelops/backend/state/store.py` runs `PRAGMA journal_mode=WAL` and creates its tables with `CREATE TABLE IF NOT EXISTS` at startup. No migration tool is present in `server/requirements.txt`.

## Pros and Cons of the Options

### SQLite file in WAL mode (chosen)

* Good, because it needs no separate service and no credentials.
* Bad, because it allows one writer and no horizontal scaling.

### Postgres in its own container

* Good, because it gives proper concurrency, a network database and mature migration tools.
* Bad, because it adds a container, configuration, health checks and credentials. The root `architecture.md` (ADR-012) gives "one fewer container and no network dependency" as the reason against it.

### In-memory state only

* Good, because there is no storage code.
* Bad, because every restart loses plans and decisions. The restart drill in `docs/resilience-drills.md` requires them to come back.

### A schema migration tool

* Good, because schema changes are versioned.
* Bad, because it adds a tool and setup for a 24-hour build. The root `architecture.md` (ADR-009) chose table creation at startup with no migrations (inferred reason: the build window).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `server/fuelops/backend/state/store.py`, `server/fuelops/backend/container.py`, `docker-compose.yml`, `render.yaml`. The earliest git evidence is 2026-09-29, the first commit that added `store.py`. The root `plan.json` stack note still names Postgres, which this record supersedes. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Matches root [architecture.md](../../architecture.md) ADR-012, which supersedes its ADR-004 (Postgres). See the [ADR index](README.md).
