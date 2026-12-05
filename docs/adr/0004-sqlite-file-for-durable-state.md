# ADR-0004: SQLite file for durable state

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown. The root `plan.json` stack note still names Postgres, so this record supersedes that earlier choice. Matches root `architecture.md` ADR-012, which supersedes its ADR-004 (Postgres).

## Context
The backend stores demand history, world snapshots, plans, decisions, alerts, incidents and an audit log. The volume is
small: about 12 demand rows per tick plus JSON documents for plans and decisions. The system runs as one backend
replica. The brief asks for a one-command launch. Plans and decisions must survive a backend restart. The store must
also not stop the decision loop when it fails.

## Decision
We keep state in one SQLite file, opened in WAL mode and stored on a Docker volume (`backend-data`). The tables are
created at startup with `CREATE TABLE IF NOT EXISTS` in `server/fuelops/backend/state/store.py`. Database calls run in
a worker thread. Any database error marks the store as degraded and the backend keeps running from memory.

## Alternatives Considered
### Alternative 1: Postgres in its own container
- **Pros**: proper concurrency, a network database, mature migration tools.
- **Cons**: one more container and more configuration. The compose file would need health checks and credentials.
- **Why not**: root `architecture.md` ADR-012 gives "one fewer container and no network dependency". (inferred) the team wanted the same single-command launch.

### Alternative 2: In-memory state only
- **Pros**: no storage code.
- **Cons**: every restart loses plans and decisions.
- **Why not**: the restart drill in [docs/resilience-drills.md](../resilience-drills.md) requires plans and decisions to come back after a restart.

### Alternative 3: A schema migration tool
- **Pros**: versioned schema changes.
- **Cons**: an extra tool and more setup for a 24-hour build.
- **Why not**: root `architecture.md` ADR-009 chose `create_all` style table creation with no migrations. Rows written by an
  older schema are skipped when restored (`server/tests/test_backend_units.py` checks this).

## Consequences
### Positive
- The whole stack runs with one Docker volume and no database container.
- A store outage does not stop decisions. Writes made during the outage are replayed when the store returns (covered by `server/tests/test_hardening.py`).

### Negative
- Schema changes need code, not a migration script. Old rows are skipped, not converted.
- One writer at a time. This fits one backend replica only.

### Risks
- On the Render free plan there is no persistent disk, so the database is lost on every deploy, restart or sleep (`render.yaml` comments).
- The dependency list in `server/pyproject.toml` still names SQLAlchemy, asyncpg and aiosqlite, but the store uses the
  standard `sqlite3` module. The two manifests need to be reconciled (see [11-risks-and-technical-debt](../architecture/11-risks-and-technical-debt.md)).
