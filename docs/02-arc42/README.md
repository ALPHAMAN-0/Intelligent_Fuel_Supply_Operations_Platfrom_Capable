# FuelOps architecture (arc42)

This folder holds the architecture of FuelOps in the arc42 template (https://arc42.org), one file per section. It
describes the code as it is at commit `520e6ee`, checked on 2026-12-06.

FuelOps is a decision-support platform for a simulated fuel supply network. It observes the simulator, forecasts
stockouts, plans shipments with a linear program, and keeps a human in the loop before anything is executed. The
backend and the intelligence service are two processes built from one Python image. The operator console is static
and served by the backend. The simulator is an external, unmodified image.

| § | File | Summary for FuelOps |
|---|------|---------------------|
| 1 | [01-introduction-and-goals.md](01-introduction-and-goals.md) | Purpose, key features, top quality goals and stakeholders |
| 2 | [02-architecture-constraints.md](02-architecture-constraints.md) | Python 3.11, SQLite, PuLP, static console, simulator image pinned and never modified |
| 3 | [03-context-and-scope.md](03-context-and-scope.md) | Operator, simulator, Claude API and monitoring; what is in and out of scope |
| 4 | [04-solution-strategy.md](04-solution-strategy.md) | Key technology and design choices, each linked to its ADR or the root design document |
| 5 | [05-building-block-view.md](05-building-block-view.md) | The backend, intelligence and console blocks, with source paths |
| 6 | [06-runtime-view.md](06-runtime-view.md) | Four scenarios: one tick, intelligence down, operator approval, simulator returns 503 |
| 7 | [07-deployment-view.md](07-deployment-view.md) | Compose services, image, Render Blueprint, CI jobs and environment variable names |
| 8 | [08-crosscutting-concepts.md](08-crosscutting-concepts.md) | Operator token, validation, errors, logs, metrics, persistence, concurrency |
| 9 | [09-architecture-decisions.md](09-architecture-decisions.md) | The table of decision records |
| 10 | [10-quality-requirements.md](10-quality-requirements.md) | Quality tree and quality scenarios with their evidence |
| 11 | [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md) | Documentation drift, build, security, and operations risks, each with a mitigation |
| 12 | [12-glossary.md](12-glossary.md) | Domain and technical terms |

## Quick tour

For a ten-minute overview, read §1 (purpose and goals), then the [C4 Level 1 and Level 2 pages](../03-c4-model/02-container.md),
then §4 (strategy) and §5 (building blocks).

## Related documents

- Diagrams: [C4 model](../03-c4-model/README.md)
- Decision records: [ADR index](../04-adr/README.md)
- Requirements and traceability: [RTM](../05-rtm/README.md)
- Full design document at the repository root: [architecture.md](../../architecture.md)
- Evidence: [benchmark](../benchmark.md), [scenarios](../scenarios/), [resilience evidence](../resilience-evidence.md),
  [resilience drills](../resilience-drills.md), [load test report](../load-test-report.md),
  [model selection](../model-selection.md)

**Evidence:** `README.md`, `architecture.md`, `server/fuelops/backend/main.py`, `server/fuelops/intelligence/main.py`, `frontend/js/app.js`
