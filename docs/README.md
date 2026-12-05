# FuelOps: documentation

FuelOps is a decision-support platform for a **simulated** fuel supply network. It watches the BUP Fuel Supply Simulator,
forecasts stockouts, plans shipments with a linear program, and keeps a human in the loop before any allocation is
submitted. It is written in Python 3.11 (FastAPI) with a static JavaScript console, and it runs with Docker Compose.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|---------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) and the [deployment diagram](03-c4-model/05-deployment.md) |

## Other documentation

These files were written for the project, not by this documentation set. They are linked from the arc42 and RTM
pages and are not copied. This set did not change them.

- [benchmark.md](benchmark.md) and [benchmark.json](benchmark.json): policy benchmark, with no-action, heuristic and planner replays
- [scenarios/](scenarios/): crisis scenario timelines and checks (five `.md` files with matching `.json` files)
- [resilience-evidence.md](resilience-evidence.md): map from each required failure to its mechanism, drill and tests
- [resilience-drills.md](resilience-drills.md): results of the live resilience drills
- [load-test-report.md](load-test-report.md): load test results and the explained saturation limit
- [model-selection.md](model-selection.md): why the structural demand forecast was chosen, and its data

Root-level documents, outside `docs/`:

- [../README.md](../README.md): quick start, operating loop, configuration, rollback
- [../architecture.md](../architecture.md): the full design document, with its own ADR table (001 to 014)
- [../plan.md](../plan.md): problem understanding, iterations and demo script

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `520e6ee` | Whole repository. Migrated the 2026-12-05 layout to the five pillars. Added C4 model, ADR-0007 and RTM rows FR-25 and NFR-16. Re-checked the facts against the code at this commit. |
| 2026-12-05 | `520e6ee` | arc42, ADRs and RTM written in the earlier layout. |
