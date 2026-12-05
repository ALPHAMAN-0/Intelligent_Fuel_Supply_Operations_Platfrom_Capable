---
status: accepted
date: 2026-09-29
decision-makers: project maintainers
---

# Rolling-horizon LP planner with a heuristic fallback

## Context and Problem Statement

Shipments take two to four ticks to arrive. Each depot can dispatch only a set amount per tick, and stations have a capacity. Some stations have only one route. The simulator announces disruptions and demand spikes in advance. The judged metric is the service level, so the objective is to minimise unmet litres. A plan made only for the current tick misses these timing effects. The system must still decide when the optimiser is unavailable. How should shipments be planned?

## Decision Drivers

* Pre-positioning stock before a scheduled disruption
* Joint depot and route limits must be respected
* The objective is unmet litres (service level)
* Decisions must continue when the optimiser is down, slow or disabled

## Considered Options

* Rolling-horizon linear program (24 ticks, PuLP with bundled CBC), with a greedy heuristic fallback
* Greedy heuristic only
* Google OR-Tools GLOP
* Reinforcement learning policy

## Decision Outcome

Chosen option: "Rolling-horizon linear program with a heuristic fallback", because it plans the timing effects that a per-tick plan misses, PuLP with CBC installs with pip alone, and the heuristic keeps decisions flowing when the planner is unavailable.

### Consequences

* Good, because every plan line carries projections, binding constraints and alternatives, which the console shows.
* Good, because operators can keep working during an intelligence outage. The fallback is tagged in the plan and raises an alert.
* Good, because the heuristic doubles as the benchmark baseline (`docs/benchmark.md`).
* Bad, because solve time is part of each cycle, so the planner must stay small enough to run every tick.
* Bad, because PuLP is pinned below version 4 (`server/requirements.txt`). Version 4 removes `PULP_CBC_CMD`, which the planner's warnings filter refers to.
* Risk: infeasible or odd plans. The heuristic fallback and unit tests on small cases are the mitigation.
* Risk: a known one-tick error in the world model's event window and arrival timing (root `architecture.md`, section 5.6). The preflight check re-reads the route before any write.

### Confirmation

`server/fuelops/intelligence/planner.py` builds and solves the LP with PuLP. `server/fuelops/backend/decision/heuristic.py` is the fallback, and `server/tests/test_planner.py` and `server/tests/test_e2e.py` exercise both paths.

## Pros and Cons of the Options

### Rolling-horizon LP with heuristic fallback (chosen)

* Good, because it plans shipments jointly over 24 ticks, with lags and caps.
* Good, because the fallback runs in the backend process, so it does not depend on the planner.
* Bad, because a solver dependency and a solve-time budget come with it.

### Greedy heuristic only

* Good, because it is simple, deterministic and has no solver dependency.
* Bad, because it cannot pre-position stock before a scheduled disruption, and cannot respect joint depot and route limits.
* Neutral, because it is kept as the fallback and the benchmark baseline. The benchmark in `docs/benchmark.md` reports a service level of about 100 percent for the planner and about 96 percent for the heuristic in the baseline scenario.

### Google OR-Tools GLOP

* Good, because the original stack note in `plan.json` named it.
* Bad, because it is a heavier dependency. The root `architecture.md` (ADR-011) says PuLP with the bundled CBC solver installs with pip alone, which fits the offline wheelhouse build.

### Reinforcement learning policy

* Good, because it could learn timing effects directly.
* Bad, because training and evaluation take time, and its benefit would have to be proven against the planner.
* Neutral, because it was an optional extra that was not built (`plan.json`, OPT-T3). Out of the build window (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `server/fuelops/intelligence/planner.py`, `server/fuelops/backend/decision/heuristic.py`, `server/fuelops/backend/decision/orchestrator.py`, `server/requirements.txt`, `server/pyproject.toml`. The earliest git evidence is 2026-09-29 (`plan.json` decision DEC-07). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Matches root [architecture.md](../../architecture.md) ADR-003 and ADR-011. See the [ADR index](README.md).
