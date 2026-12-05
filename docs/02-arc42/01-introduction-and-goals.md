# 1. Introduction and goals

FuelOps watches a simulated fuel supply network, predicts shortages, plans shipments and keeps a human in the loop
before any allocation is submitted. It also keeps working when its own parts or the simulator fail.

## Requirements overview

FuelOps was built for the BUP CSE Fest 2026 hackathon finals (root `README.md`). The main capabilities:

| Capability | What the code does | Main location |
|------------|--------------------|---------------|
| Observe | Reads topology, inventory, demand history, supply arrivals, events, allocations and metrics over REST. Server-sent events only trigger a re-read. | `server/fuelops/backend/state/sync.py` |
| Detect | Raises alerts for events, network changes, supply delays, demand and inventory anomalies, and shortages. Correlates them into incidents. | `server/fuelops/backend/alerts/detectors.py` |
| Predict | Forecasts demand per station, fuel and hour. Estimates stockout risk at 4, 12 and 24 hours. | `server/fuelops/intelligence/forecast.py`, `server/fuelops/shared/risk.py` |
| Decide | Plans 24 ticks ahead with a linear program, with a greedy heuristic fallback. | `server/fuelops/intelligence/planner.py`, `server/fuelops/backend/decision/heuristic.py` |
| Act | Applies the mode gate (Manual, Assisted, Auto), runs preflight checks, and submits allocations with idempotency keys. | `server/fuelops/backend/decision/orchestrator.py`, `server/fuelops/backend/decision/actuator.py` |
| Explain | Writes plan explanations, incident summaries and a network briefing. Uses the Claude API when a key is set, otherwise templates. | `server/fuelops/backend/explain/` |
| Operate | Serves a static operator console with five views and a station drawer. Mutating actions need an operator token. | `frontend/` |
| Observe the platform | Exposes a health board, Prometheus metrics, JSON logs and a Grafana dashboard. | `infra/` |

The full list of requirements, with their IDs, status and tests, is in the [RTM](../05-rtm/README.md). The functional
requirements are FR-01 to FR-25 and the non-functional ones are NFR-01 to NFR-16. The key ones are:

- FR-07 and FR-09: plan with the LP, fall back to the heuristic ([RTM](../05-rtm/README.md#functional-requirements)).
- FR-12 and FR-13: hold lines for review, and let operators decide ([RTM](../05-rtm/README.md#functional-requirements)).
- NFR-01 and NFR-03: keep working through simulator and database faults ([RTM](../05-rtm/README.md#non-functional-requirements)).

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Reliability: decisions keep flowing when a dependency fails | The brief asks for it. The heuristic fallback, breakers and cached state cover it (NFR-01, FR-09). |
| 2 | Control: a human stays in the loop for consequential actions | Modes, a review gate and an operator token (FR-12, FR-20). Motivation (inferred) from the root `architecture.md`. |
| 3 | Transparency: every recommendation can be inspected | Each plan line shows why it is at risk, its constraints, impact and confidence (FR-10). |
| 4 | Observability: the platform state is visible at a glance | Health board, metrics and alert rules (NFR-04, NFR-05). |
| 5 | Ease of running: one command starts the full stack | Docker Compose (NFR-09). |

The first goal maps to ISO 25010 reliability, the second to security, the third to functional suitability (inferred), and the fourth to observability (ISO 25010 has no observability characteristic, so this is a project term). Maintainability and the one-command launch are covered in [§10](10-quality-requirements.md).

## Stakeholders

| Role | Expectation | Source |
|------|-------------|--------|
| Hackathon organisers and judges | A working, deployed, observable system. The judging weights are in `plan.json` (`evaluation_criteria`). | `plan.json` |
| Operator (a role in the console) | Reviews plans, approves or rejects lines, watches health and alerts. | `frontend/js/views/plans.js`, `frontend/js/views/health.js` |
| Developer (the project team) | Keeps the code, tests and docs correct. | `CLAUDE.md` |
| Simulator organisers | Supply the unmodified image and the API contract. | `docker-compose.yml`, `plan.json` |

Related: [2. Architecture constraints](02-architecture-constraints.md), [10. Quality requirements](10-quality-requirements.md).

**Evidence:** `README.md`, `plan.json`, `frontend/js/views/plans.js`, `frontend/js/views/health.js`, `CLAUDE.md`
