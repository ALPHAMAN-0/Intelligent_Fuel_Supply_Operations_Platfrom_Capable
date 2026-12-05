# 3. Context and scope

[Back to index](README.md)

## Business context

The simulator is "the world" and FuelOps is "the brain" (root `architecture.md`, section 1). A fuel operations
centre sees a network of depots, routes and stations. It must spot shortages early, decide how constrained fuel is
shipped, and act without losing service when systems fail. FuelOps supports that work on simulated data. It does
not run any real fuel operation.

## Context diagram

```mermaid
flowchart LR
  OP["Operator browser"]
  BE["FuelOps backend on port 8080"]
  INT["FuelOps intelligence on port 8090"]
  SIM["BUP Fuel Supply Simulator on port 8000"]
  DB[("SQLite file on backend-data volume")]
  CL["Claude API optional"]
  PR["Prometheus on port 9090"]
  GF["Grafana on port 3001"]

  OP -->|"HTTP and SSE"| BE
  OP -->|"dashboards"| GF
  BE -->|"REST v1 reads and allocations"| SIM
  SIM -->|"SSE v1 stream hints"| BE
  BE -->|"cycle and evaluate calls"| INT
  BE --- DB
  BE -.->|"explanations when a key is set"| CL
  PR -.->|"scrape metrics"| BE
  PR -.->|"scrape metrics"| INT
  GF -->|"queries"| PR
```

## Technical context

| Partner | Interface | Direction | Used for |
|---------|-----------|-----------|----------|
| Simulator | REST under the v1 prefix (reads, allocation create, allocation cancel) | backend calls simulator | State and the only domain writes |
| Simulator | SSE stream under the v1 prefix | simulator sends hints to backend | Triggers a resync. Events carry no state. |
| Simulator | Admin endpoints | backend calls simulator | Tests, scripts and the chaos drawer only |
| Intelligence service | Cycle, evaluate, forecast and health endpoints | backend calls intelligence | Forecast, risk and plan. What-if checks. |
| Claude API | Messages API through the `anthropic` SDK | backend calls Claude, optional | Explanations and briefings |
| Prometheus | Scrapes the metrics endpoint on backend and intelligence | Prometheus calls services | Metrics and alert rules |
| Operator browser | HTTP, the console event stream (SSE), static console files | two-way | The operator console |

Endpoint details are in the root `architecture.md` (sections 5 and 7) and in `server/fuelops/backend/api/routes.py`.

## Scope

**In scope:** observation, detection, forecasting, planning, human-reviewed execution against the simulator, explanations,
the operator console, health and metrics, load and crisis evidence.

**Out of scope, by design:**

- Any real fuel infrastructure, purchase or dispatch (root `README.md`).
- Changes to the simulator (root `CLAUDE.md` hard rule 1).
- Reinforcement learning. It was an optional extra and is not built (`plan.json`, OPT-T3).
- Loki, cAdvisor and Kubernetes. They were dropped (`plan.json`, DEC-10).

Related: [5. Building block view](05-building-block-view.md), [6. Runtime view](06-runtime-view.md).
