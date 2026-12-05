# 9. Architecture decisions

The full records are in the [ADR folder](../04-adr/README.md). Each record has its context, options, decision and
consequences.

| ADR | Title | Status | Date | Sections that depend on it |
|-----|-------|--------|------|----------------------------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-09-29 | This document |
| [0002](../04-adr/0002-python-fastapi-with-separate-intelligence-process.md) | Python FastAPI backend and a separate intelligence process | accepted | 2026-09-29 | [5](05-building-block-view.md), [7](07-deployment-view.md) |
| [0003](../04-adr/0003-rolling-horizon-lp-planner-with-heuristic-fallback.md) | Rolling-horizon LP planner with a heuristic fallback | accepted | 2026-09-29 | [4](04-solution-strategy.md), [6](06-runtime-view.md) |
| [0004](../04-adr/0004-sqlite-file-for-durable-state.md) | SQLite file for durable state | accepted | 2026-09-29 | [7](07-deployment-view.md), [8](08-crosscutting-concepts.md) |
| [0005](../04-adr/0005-static-es-module-console-without-build.md) | Static ES-module operator console without a build step | accepted | 2026-09-29 | [5](05-building-block-view.md) |
| [0006](../04-adr/0006-simulator-as-unmodified-rest-source-of-truth.md) | Simulator as an unmodified external system with REST as the source of truth | accepted | 2026-09-29 | [3](03-context-and-scope.md), [6](06-runtime-view.md) |
| [0007](../04-adr/0007-human-in-the-loop-operating-modes.md) | Human-in-the-loop operating modes for plan approval | accepted | 2026-09-29 | [4](04-solution-strategy.md), [6](06-runtime-view.md), [8](08-crosscutting-concepts.md) |

The dates are the earliest git evidence for each decision. The records were backfilled from the code on 2026-12-05.

Some choices in the root `architecture.md` (section 13) are not yet recorded as ADR files. Each one should get a record in
this folder when it is next changed.

Related: [4. Solution strategy](04-solution-strategy.md).

**Evidence:** `docs/04-adr/README.md`, `architecture.md`, `plan.json`
