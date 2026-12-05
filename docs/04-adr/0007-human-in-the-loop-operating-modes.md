---
status: accepted
date: 2026-09-29
decision-makers: project maintainers
---

# Human-in-the-loop operating modes for plan approval

## Context and Problem Statement

FuelOps can submit allocations to the simulator, and each cycle produces a plan. Operators cannot review one recommendation per tick at simulation speed, but consequential actions must not run without a person when the team wants one. How should the platform split approval between people and the decision loop?

## Decision Drivers

* Consequential actions keep human review
* Plans arrive every tick, so review must be possible at simulation speed
* Stale or uncertain data must never be auto-approved
* The operator can change the level of automation at run time

## Considered Options

* Three modes (Manual, Assisted, Auto) with a per-line mode gate
* Fully automatic execution of every line that passes preflight
* Manual approval of every line

## Decision Outcome

Chosen option: "Three modes with a per-line mode gate", because it keeps a person in the loop for consequential lines, lets small and confident lines flow at simulation speed, and lets the operator switch to Manual at any time.

### Consequences

* Good, because nothing executes in Manual mode without a human, and Assisted mode holds low-confidence, large or incident-affected lines for review.
* Good, because stale simulator data blocks automatic approval in every mode that approves automatically.
* Good, because each automatic approval is recorded as a decision with actor `auto:<mode>`, so the audit trail shows who or what approved a line.
* Bad, because the Assisted thresholds (confidence 0.6, 7000 litres) are fixed defaults that need tuning from evidence (inferred).
* Bad, because the gate adds code paths that tests must cover.

### Confirmation

`server/fuelops/shared/config.py` sets `operating_mode` to `assisted` by default, with `auto_approve_min_confidence` 0.6 and `auto_approve_max_liters` 7000. `server/fuelops/backend/decision/orchestrator.py` applies the gate, and `server/fuelops/shared/models.py` (`Decision`) records the actor. `server/tests/test_e2e.py` covers the stale-data and Assisted-mode cases.

## Pros and Cons of the Options

### Three modes with a per-line gate (chosen)

* Good, because the level of automation is a setting, not a code change.
* Bad, because the operator must understand three modes.

### Fully automatic execution

* Good, because it is the fastest path at simulation speed.
* Bad, because a wrong line is submitted without review, and stale data is a risk.

### Manual approval of every line

* Good, because a person decides every action.
* Bad, because it cannot keep up with a plan every tick (root `architecture.md`, ADR-010).

## More Information

Added on 2026-12-06 from the code, because no existing record covers this decision. The earliest git evidence is 2026-09-29, the first commit that added `orchestrator.py`. Evidence: `server/fuelops/shared/config.py`, `server/fuelops/backend/decision/orchestrator.py`, `server/fuelops/shared/models.py`, `server/tests/test_e2e.py`, `docs/resilience-evidence.md`. The decision is recorded in the root `architecture.md` as ADR-010. The original reasoning was not recorded; points marked (inferred) are reconstructed.

See the [ADR index](README.md) and [arc42 §6](../02-arc42/06-runtime-view.md).
