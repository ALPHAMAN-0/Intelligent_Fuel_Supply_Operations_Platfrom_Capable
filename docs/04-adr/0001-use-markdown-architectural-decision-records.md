---
status: accepted
date: 2026-09-29
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were kept in `architecture.md`, `plan.json` and code comments. The reasons behind the current design are spread over those files, and some of them now disagree with the code, so a reviewer cannot easily tell which choice is current. How should decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.
* Risk: the root `architecture.md` ADR table (001 to 014) and this numbering are two systems. The [ADR index](README.md) names the matching root entry where one exists.

### Confirmation

Changes that alter the architecture include a new ADR, and the [ADR index](README.md) lists every record. The rule is written in [Docs as Code](../01-docs-as-code/README.md).

## More Information

Backfilled on 2026-12-05 and replaced on 2026-12-06. This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The earliest git evidence is 2026-09-29 (the decision log in `plan.json`, entry DEC-05, which makes `plan.json` the progress tracker). Evidence: `plan.json`, `architecture.md`, `docs/04-adr/template.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Decisions made before this record were backfilled from the code. See the [ADR index](README.md). MADR: https://adr.github.io/madr/
