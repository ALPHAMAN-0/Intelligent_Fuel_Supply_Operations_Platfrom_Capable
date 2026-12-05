# 3. Context and scope

The simulator is "the world" and FuelOps is "the brain" (root `architecture.md`, section 1). A fuel operations centre
sees a network of depots, routes and stations. It must spot shortages early, decide how constrained fuel is shipped,
and act without losing service when systems fail. FuelOps supports that work on simulated data. It does not run any
real fuel operation.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Operator | Approve, reject, modify and cancel requests, with the operator token. Read requests. | Plans, alerts, incidents, health and what-if results |
| BUP Fuel Supply Simulator | Tick hints (events) and state responses | Allocation create and cancel requests (the only domain writes) |
| Claude API (optional) | Plan and incident data as prompts | Explanation text |

## Technical context

| Partner | Interface | Direction | Used for |
|---------|-----------|-----------|----------|
| BUP Fuel Supply Simulator | REST under the v1 prefix (reads, allocation create, allocation cancel) | backend calls simulator | State and the only domain writes |
| BUP Fuel Supply Simulator | SSE stream under the v1 prefix | simulator sends hints to backend | Triggers a resync. Events carry no state. |
| BUP Fuel Supply Simulator | Admin endpoints | backend calls simulator | Tests, scripts and the chaos drawer only |
| FuelOps Intelligence | Cycle, evaluate, forecast and health endpoints | backend calls intelligence | Forecast, risk and plan. What-if checks. |
| Claude API | Messages API through the `anthropic` SDK, base URL from `ANTHROPIC_BASE_URL` | backend calls Claude, optional | Explanations and briefings |
| Prometheus | Scrapes the metrics endpoint on backend and intelligence | Prometheus calls services | Metrics and alert rules |
| Operator browser | HTTP, the console event stream (SSE), static console files | two-way | The operator console |

Endpoint details are in the root `architecture.md` (sections 5 and 7) and in `server/fuelops/backend/api/routes.py`.
The diagram is on the C4 page: [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Scope

**In scope:** observation, detection, forecasting, planning, human-reviewed execution against the simulator,
explanations, the operator console, health and metrics, load and crisis evidence.

**Out of scope, by design:**

- Any real fuel infrastructure, purchase or dispatch (root `README.md`).
- Changes to the simulator (root `CLAUDE.md` hard rule 1).
- Reinforcement learning. It was an optional extra and is not built (`plan.json`, OPT-T3).
- Loki, cAdvisor and Kubernetes. They were dropped (`plan.json`, DEC-10).

Related: [5. Building block view](05-building-block-view.md), [6. Runtime view](06-runtime-view.md).

**Evidence:** `architecture.md`, `README.md`, `CLAUDE.md`, `plan.json`, `server/fuelops/backend/api/routes.py`, `server/fuelops/backend/explain/llm.py`
