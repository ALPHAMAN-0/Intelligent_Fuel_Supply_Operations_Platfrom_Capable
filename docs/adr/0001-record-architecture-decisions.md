# ADR-0001: Record architecture decisions

**Date**: 2026-09-29
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is the earliest evidence: the decision log in `plan.json` (entry DEC-05, which makes `plan.json` the progress tracker) is dated 2026-09-29.

## Context
The team made many structural choices in a short build window of 24 hours with two or three people. The reasons for
those choices live in `architecture.md`, `plan.json` and the code comments. They are spread over several files and
some of them now disagree with the code. A reviewer or a new contributor cannot tell which choice is current.

## Decision
We record each architecture decision that shapes the system as a numbered Markdown file in `docs/adr/`, in the
Nygard format from adr.github.io. Records are never rewritten once accepted. A changed decision gets a new record
that supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep decisions only in architecture.md
- **Pros**: one file to read. The team already maintains it.
- **Cons**: one long file with no status or history. Its values have already drifted from the code (see
  [11-risks-and-technical-debt](../architecture/11-risks-and-technical-debt.md)).
- **Why not**: a single file cannot show which decision was superseded and when.

### Alternative 2: Use a wiki or a tracker issue per decision
- **Pros**: easy to edit and discuss.
- **Cons**: lives outside the repository, so it is not reviewed with the code.
- **Why not**: the docs-as-code rules in [docs/README.md](../README.md) require docs to live in the repository,
  next to the code. (inferred) the team keeps everything in one repository.

## Consequences
### Positive
- Decisions are reviewed in the same pull request as the code they change.
- Superseded decisions stay visible.

### Negative
- Each decision costs a little more writing than a line in a table.
- The root `architecture.md` ADR table (001 to 014) and this numbering are two systems. Both must be kept in step
  until the root table is retired.

### Risks
- Records may stop being written as the team moves fast. The rule in [docs/README.md](../README.md) and the
  checklist in the pull request process are the only protection.
