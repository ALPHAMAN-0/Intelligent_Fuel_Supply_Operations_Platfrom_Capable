# Architecture Decision Records

Decisions that shape this system. Format: [template.md](template.md), Nygard style (adr.github.io).
Files are numbered in creation order. Each record was reconstructed from the code, `plan.json` and `architecture.md`
on 2026-12-05 (see the `Backfilled` line in each file).

Note: the root [architecture.md](../../architecture.md) has its own ADR table numbered 001 to 014. Those numbers are
not the numbers used here. Each ADR below names the matching entry in that table where one exists.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-09-29 |
| [0002](0002-python-fastapi-with-separate-intelligence-process.md) | Python FastAPI backend and a separate intelligence process | accepted | 2026-09-29 |
| [0003](0003-rolling-horizon-lp-planner-with-heuristic-fallback.md) | Rolling-horizon LP planner with a heuristic fallback | accepted | 2026-09-29 |
| [0004](0004-sqlite-file-for-durable-state.md) | SQLite file for durable state | accepted | unknown |
| [0005](0005-static-es-module-console-without-build.md) | Static ES-module operator console without a build step | accepted | unknown |
| [0006](0006-simulator-as-unmodified-rest-source-of-truth.md) | Simulator as an unmodified external system with REST as the source of truth | accepted | 2026-09-29 |

To add a record, copy [template.md](template.md), take the next number, and add a row here.
