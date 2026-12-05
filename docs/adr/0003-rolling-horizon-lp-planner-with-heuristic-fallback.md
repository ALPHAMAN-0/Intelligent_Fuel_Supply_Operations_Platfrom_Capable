# ADR-0003: Rolling-horizon LP planner with a heuristic fallback

**Date**: 2026-09-29
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is the earliest evidence: `plan.json` decision DEC-07 is dated 2026-09-29. Matches root `architecture.md` ADR-003 and ADR-011.

## Context
Shipments take two to four ticks to arrive. Each depot can dispatch only a set amount per tick. Stations have a
capacity. Some stations have only one route. Disruptions and demand spikes are announced in advance by the
simulator. The judged metric is the service level, so the objective is to minimise unmet litres. A plan made only for
the current tick misses the timing effects. The system must still decide when the optimiser is unavailable.

## Decision
We plan 24 ticks ahead with a linear program. It is built and solved with PuLP and the CBC solver that PuLP bundles.
The backend executes only the shipments for the current tick and re-plans on every tick. When the intelligence
service is down, slow, or the policy is set to `heuristic`, the backend uses a greedy order-up-to heuristic that runs
in the backend process.

## Alternatives Considered
### Alternative 1: Greedy heuristic only
- **Pros**: simple, deterministic, no solver dependency.
- **Cons**: cannot pre-position stock before a scheduled disruption, and cannot respect joint depot and route limits.
- **Why not**: the heuristic is kept as the fallback and the benchmark baseline. The benchmark in
  [docs/benchmark.md](../benchmark.md) reports 100 percent service level for the planner and about 96 percent for the
  heuristic in the baseline scenario. (inferred) the team wanted a stronger default.

### Alternative 2: Google OR-Tools GLOP
- **Pros**: the original stack note in `plan.json` named OR-Tools GLOP.
- **Cons**: a heavier dependency. The root `architecture.md` ADR-011 says PuLP with the bundled CBC solver installs with pip alone, which fits the offline wheelhouse build.
- **Why not**: the team chose PuLP with the bundled CBC solver (root `architecture.md` ADR-011).

### Alternative 3: Reinforcement learning policy
- **Pros**: could learn timing effects directly.
- **Cons**: training and evaluation time. Its benefit would have to be proven against the planner.
- **Why not**: (inferred) out of the build window. `plan.json` lists it as an optional extra (OPT-T3) that was not started.

## Consequences
### Positive
- Every plan line carries projections, binding constraints and alternatives, which the console shows.
- Operators can keep working during an intelligence outage. The fallback is tagged in the plan and raises an alert.

### Negative
- Solve time is part of each cycle. The planner must stay small enough to run every tick.
- PuLP is pinned below version 4 (`server/requirements.txt`). Root `architecture.md` ADR-011 says version 4 removes
  `PULP_CBC_CMD`.

### Risks
- Infeasible or odd plans. The heuristic fallback and unit tests on small cases are the mitigation.
- A known one-tick error in the world model's event window and arrival timing is recorded in root `architecture.md`
  section 5.6. The planner may expect a route back one tick early. The preflight check re-reads the route before any
  write.
