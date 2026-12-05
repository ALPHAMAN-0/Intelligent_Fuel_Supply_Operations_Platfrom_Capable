# 1. Introduction and goals

[Back to index](README.md)

## Purpose

FuelOps is a decision-support platform for a simulated fuel supply network. It watches the BUP Fuel Supply
Simulator, an organiser-provided image that is run unchanged. It forecasts stockouts, plans shipments with a
linear program, and keeps a human in the loop for consequential decisions. It also keeps working when its own parts
or the simulator fail. It was built for the BUP CSE Fest 2026 hackathon finals (root `README.md`).

**All data is simulated.** FuelOps talks only to the simulator. It does not touch real fuel infrastructure,
purchases or credentials (root `README.md`, section 1).

## Key features

| Capability | What the code does | Main location |
|------------|--------------------|---------------|
| Observe | Reads topology, inventory, demand history, supply arrivals, events, allocations and metrics over REST. Server-sent events only trigger a re-read. | `server/fuelops/backend/state/sync.py` |
| Detect | Raises alerts for events, network changes, supply delays, demand and inventory anomalies, and shortages. Correlates them into incidents. | `server/fuelops/backend/alerts/detectors.py` |
| Predict | Forecasts demand per station, fuel and hour. Estimates stockout risk at 4, 12 and 24 hours. | `server/fuelops/intelligence/forecast.py`, `server/fuelops/shared/risk.py` |
| Decide | Plans 24 ticks ahead with a linear program. Falls back to a greedy heuristic. | `server/fuelops/intelligence/planner.py`, `server/fuelops/backend/decision/heuristic.py` |
| Act | Applies a mode gate (Manual, Assisted, Auto), runs preflight checks, and submits allocations with idempotency keys. | `server/fuelops/backend/decision/orchestrator.py`, `server/fuelops/backend/decision/actuator.py` |
| Explain | Writes plan explanations, incident summaries and a network briefing. Uses the Claude API if a key is set, otherwise templates. | `server/fuelops/backend/explain/` |
| Operate | Serves a static operator console with five views and a station drawer. Mutating actions need an operator token. | `frontend/` |
| Observe the platform | Exposes a health board, Prometheus metrics, JSON logs and a Grafana dashboard. | `infra/` |

## Top quality goals

1. **Decisions keep flowing when a dependency fails.** The heuristic fallback, circuit breakers and cached state cover this.
2. **A human stays in the loop for consequential actions.** Modes, a review gate and an operator token cover this.
3. **Every recommendation can be inspected.** Each plan line shows why it is at risk, its constraints, its impact and its confidence.
4. **The platform is observable.** A health board, metrics and alert rules show the state at a glance.
5. **It is easy to run.** One Docker Compose command starts the full stack.

## Stakeholders

| Stakeholder | Interest | Source |
|-------------|----------|--------|
| Hackathon organisers and judges | A working, deployed, observable system. The judging weights are in `plan.json` (`evaluation_criteria`). | `plan.json` |
| Operators (a role in the console) | Review plans, approve or reject lines, watch health and alerts. | `frontend/js/views/plans.js`, `frontend/js/views/health.js` |
| Development team (two or three people) | Keep the code, tests and docs correct. | `CLAUDE.md` |
| Simulator organisers | Supply the unmodified image and the API contract. | `docker-compose.yml`, `plan.json` |

Related: [2. Architecture constraints](02-architecture-constraints.md), [10. Quality requirements](10-quality-requirements.md).
