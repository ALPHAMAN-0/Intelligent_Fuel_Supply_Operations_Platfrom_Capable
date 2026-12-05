# Architecture Decision Records

This folder records the significant technical decisions of FuelOps in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.
The records were backfilled from the code, `plan.json` and the root `architecture.md` on 2026-12-05 and converted to
MADR on 2026-12-06. Each file says in its More Information section what was backfilled.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-09-29 |
| [0002](0002-python-fastapi-with-separate-intelligence-process.md) | Python FastAPI backend and a separate intelligence process | accepted | 2026-09-29 |
| [0003](0003-rolling-horizon-lp-planner-with-heuristic-fallback.md) | Rolling-horizon LP planner with a heuristic fallback | accepted | 2026-09-29 |
| [0004](0004-sqlite-file-for-durable-state.md) | SQLite file for durable state | accepted | 2026-09-29 |
| [0005](0005-static-es-module-console-without-build.md) | Static ES-module operator console without a build step | accepted | 2026-09-29 |
| [0006](0006-simulator-as-unmodified-rest-source-of-truth.md) | Simulator as an unmodified external system with REST as the source of truth | accepted | 2026-09-29 |
| [0007](0007-human-in-the-loop-operating-modes.md) | Human-in-the-loop operating modes for plan approval | accepted | 2026-09-29 |

The root [architecture.md](../../architecture.md) has its own ADR table numbered 001 to 014. Those numbers are not
the numbers used here. Each record names the matching root entry in its More Information section.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it with the code change it describes.
3. Set `status: accepted` when the change is merged, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
