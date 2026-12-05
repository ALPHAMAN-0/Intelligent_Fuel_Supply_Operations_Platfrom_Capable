# FuelOps architecture (arc42)

This folder holds the architecture documentation in the arc42 template (https://arc42.org), one file per section.
It describes the code as it is on 2026-12-05.

FuelOps observes a simulated fuel supply network, forecasts stockouts, plans shipments with a linear program, and keeps
a human in the loop before anything is executed. The backend and the intelligence service are two processes built from
one Python image. The operator console is static and served by the backend. The simulator is an external, unmodified
image.

| Section | File | Content |
|---------|------|---------|
| 1 | [01-introduction-and-goals.md](01-introduction-and-goals.md) | Purpose, key features, quality goals, stakeholders |
| 2 | [02-architecture-constraints.md](02-architecture-constraints.md) | Technical, organisational and convention constraints |
| 3 | [03-context-and-scope.md](03-context-and-scope.md) | Business and technical context, context diagram |
| 4 | [04-solution-strategy.md](04-solution-strategy.md) | Key choices, each linked to its record |
| 5 | [05-building-block-view.md](05-building-block-view.md) | Level 1 and level 2 blocks with source paths |
| 6 | [06-runtime-view.md](06-runtime-view.md) | Four scenarios as sequence diagrams |
| 7 | [07-deployment-view.md](07-deployment-view.md) | Compose services, image, Render, CI, environment variable names |
| 8 | [08-crosscutting-concepts.md](08-crosscutting-concepts.md) | Security, validation, errors, logs, metrics, persistence |
| 9 | [09-architecture-decisions.md](09-architecture-decisions.md) | Table of decision records |
| 10 | [10-quality-requirements.md](10-quality-requirements.md) | Quality tree and quality scenarios |
| 11 | [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md) | Risks and debt, each with a mitigation |
| 12 | [12-glossary.md](12-glossary.md) | Domain and technical terms |

## Related documents

- Decision records: [../adr/README.md](../adr/README.md)
- Requirements and traceability: [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md)
- Full design document at the repository root: [../../architecture.md](../../architecture.md)
- Evidence: [benchmark](../benchmark.md), [scenarios](../scenarios/), [resilience evidence](../resilience-evidence.md),
  [resilience drills](../resilience-drills.md), [load test report](../load-test-report.md),
  [model selection](../model-selection.md)
