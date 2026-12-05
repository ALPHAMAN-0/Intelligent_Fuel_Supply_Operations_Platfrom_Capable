# 9. Architecture decisions

[Back to index](README.md)

Full records are in the [ADR folder](../adr/README.md). Each record has its context, alternatives and consequences.

| ADR | Title | Status | Date | Section that depends on it |
|-----|-------|--------|------|----------------------------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-09-29 | This document |
| [0002](../adr/0002-python-fastapi-with-separate-intelligence-process.md) | Python FastAPI backend and a separate intelligence process | accepted | 2026-09-29 | [5](05-building-block-view.md), [7](07-deployment-view.md) |
| [0003](../adr/0003-rolling-horizon-lp-planner-with-heuristic-fallback.md) | Rolling-horizon LP planner with a heuristic fallback | accepted | 2026-09-29 | [4](04-solution-strategy.md), [6](06-runtime-view.md) |
| [0004](../adr/0004-sqlite-file-for-durable-state.md) | SQLite file for durable state | accepted | unknown | [7](07-deployment-view.md), [8](08-crosscutting-concepts.md) |
| [0005](../adr/0005-static-es-module-console-without-build.md) | Static ES-module operator console without a build step | accepted | unknown | [5](05-building-block-view.md) |
| [0006](../adr/0006-simulator-as-unmodified-rest-source-of-truth.md) | Simulator as an unmodified external system with REST as the source of truth | accepted | 2026-09-29 | [3](03-context-and-scope.md), [6](06-runtime-view.md) |

## Decisions recorded only in the root architecture.md

Some choices have no ADR file here yet. They are listed in the root `architecture.md`, section 13, under its own numbers.
They include the rule that detectors run in the backend (ADR-009 there), plans are approved per cycle (ADR-010),
and explanations use Claude with templates as fallback (ADR-005 there). Each one should get a record in this folder when
it is next changed.

Related: [4. Solution strategy](04-solution-strategy.md).
