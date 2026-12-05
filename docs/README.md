# FuelOps documentation index

FuelOps is a decision-support platform for a **simulated** fuel supply network. The docs in this folder describe
the code as it is on 2026-12-05. Every fact comes from the code, the config files or the repository's own design
notes. Items marked `(inferred)` are reasoning, not stated facts.

## What is where

| Folder or file | Holds | Start here |
|----------------|-------|------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, sections 01 to 12 | [architecture/README.md](architecture/README.md) |
| [adr/](adr/README.md) | Architecture Decision Records (format: Nygard, adr.github.io) | [adr/README.md](adr/README.md) |
| [requirements/](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM) | [requirements/traceability-matrix.md](requirements/traceability-matrix.md) |

### Existing evidence and reference docs (kept as they were)

These files were written before this docs set. They are linked from the arc42 and RTM pages and are not copied.

| File | What it covers |
|------|----------------|
| [benchmark.md](benchmark.md) and [benchmark.json](benchmark.json) | Policy benchmark: no action, heuristic and planner replays |
| [scenarios/](scenarios/) | Crisis scenario timelines and checks (five `.md` files with matching `.json` files) |
| [resilience-evidence.md](resilience-evidence.md) | Map from each required failure to its mechanism, drill and tests |
| [resilience-drills.md](resilience-drills.md) | Results of the live resilience drills |
| [load-test-report.md](load-test-report.md) | Load test results and the explained saturation limit |
| [model-selection.md](model-selection.md) | Why the structural demand forecast was chosen, and its data |

### Root-level design documents (not moved)

| File | Purpose |
|------|---------|
| [../README.md](../README.md) | Quick start, operating loop, configuration, rollback |
| [../architecture.md](../architecture.md) | Full design: context, services, runtime flows, data model, ADR table (numbered 001 to 014) |
| [../plan.md](../plan.md) and [../plan.json](../plan.json) | Iterations, demo script, requirement tracker and decision log |
| [../CLAUDE.md](../CLAUDE.md) | Hard rules and coding conventions for contributors |

## Docs as code

These rules apply to every change in this repository.

1. Docs live in the repository next to the code they describe.
2. Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
3. A pull request that changes behaviour, architecture, configuration or requirements also changes the matching docs.
4. A new architectural decision gets a new ADR in [adr/](adr/README.md). Never rewrite an accepted ADR. Supersede it
   with a new one and set the old one's status to `superseded`.
5. Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
6. Docs never contain secrets. Configuration is described by variable name only, as in `.env.example`.
7. Docs state only what the code and config show. Gaps are written down, not hidden.
