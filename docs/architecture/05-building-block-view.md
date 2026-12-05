# 5. Building block view

[Back to index](README.md)

## Level 1: system blocks

```mermaid
flowchart LR
  FE["Operator console frontend"]
  BE["Backend service"]
  INT["Intelligence service"]
  SH["Shared models and risk"]
  SF["Simulator test double"]
  SIM["BUP simulator external"]

  FE -->|"HTTP and SSE"| BE
  BE -->|"imports"| SH
  INT -->|"imports"| SH
  BE -->|"POST cycle and evaluate"| INT
  BE -->|"REST and SSE"| SIM
  SF -.->|"tests only stands in for"| SIM
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Backend | Sync, detection, decisions, execution, operator API, console hosting | `server/fuelops/backend` |
| Intelligence | Forecast, risk scoring, LP plan, what-if evaluation | `server/fuelops/intelligence` |
| Shared | Models, world-state projections, risk maths, config, logs, metrics | `server/fuelops/shared` |
| Simulator test double | In-process stand-in for the simulator, used only by tests | `server/fuelops/simfake` |
| Console | Static operator console and login page | `frontend` |
| Simulator | Organiser image. Not part of this repository. | docker image in `docker-compose.yml` |

## Level 2: backend

```mermaid
flowchart LR
  SSE["SSE listener"] --> SYNC["State sync"]
  CLI["Simulator client"] --> SYNC
  SYNC --> CACHE["World cache"]
  SYNC --> STORE["SQLite store"]
  CACHE --> DET["Detectors"]
  DET --> MGR["Alert manager"]
  MGR --> STORE
  CACHE --> ORCH["Orchestrator"]
  ORCH --> IC["Intelligence client"]
  ORCH --> HEU["Heuristic fallback"]
  ORCH --> ACT["Actuator"]
  ACT --> PRE["Preflight"]
  ACT --> CLI
  ORCH --> LLM["Explainer"]
  ORCH --> STORE
  API["Operator API"] --> CACHE
  API --> ORCH
  API --> MGR
  API --> STORE
  API --> BCAST["Broadcaster for SSE to console"]
```

| Block | Responsibility | Key files | Source path |
|-------|----------------|-----------|-------------|
| Integration | Simulator client with timeouts, retries, breakers and payload validation. SSE listener with reconnect and polling fallback. | sim_client.py, sse_listener.py, breaker.py, sim_errors.py | `server/fuelops/backend/integration` |
| State | Coalesced resync on each hint, world cache, run epochs, SQLite store | sync.py, cache.py, store.py | `server/fuelops/backend/state` |
| Alerts | Detectors as pure functions. Alert lifecycle and incident correlation. | detectors.py, manager.py | `server/fuelops/backend/alerts` |
| Decision | Cycle, mode gate, plan lifecycle, operator actions. The actuator is the only writer. | orchestrator.py, actuator.py, preflight.py, heuristic.py, intelligence_client.py | `server/fuelops/backend/decision` |
| Explain | Claude calls with a timeout and cache. Deterministic templates. | llm.py, templates.py | `server/fuelops/backend/explain` |
| API | Operator REST routes and the server-sent event broadcaster | routes.py, broadcast.py | `server/fuelops/backend/api` |
| Wiring | Application factory, dependency container, backend domain types | main.py, container.py, domain.py | `server/fuelops/backend` |

## Level 2: intelligence and shared code

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Structural forecaster | Learns hour-of-day rates from mirrored history. Starts from a prior file. Estimates jitter. | `server/fuelops/intelligence/forecast.py` |
| Planner | Rolling-horizon LP with PuLP. Returns plan lines with projections and binding constraints. | `server/fuelops/intelligence/planner.py` |
| Intelligence app | Health, model info, forecast, cycle, evaluate and metrics endpoints | `server/fuelops/intelligence/main.py` |
| Risk and what-if | Stockout probability, projections, and the evaluate function | `server/fuelops/shared/risk.py` |
| World model | Projections, in-transit arrivals, route and station windows, supply estimates | `server/fuelops/shared/world.py` |
| Models | Request and response models shared by both services | `server/fuelops/shared/models.py` |
| Simulator models | Pydantic models for the simulator's payloads | `server/fuelops/shared/sim_models.py` |
| Config | Settings from environment variables and an optional `.env` file | `server/fuelops/shared/config.py` |
| Logging and metrics | JSON logs to stdout. Prometheus metrics with the `fuelops_` prefix. | `server/fuelops/shared/logging.py`, `server/fuelops/shared/metrics.py` |
| Spec and stats | Fuel type list and prior constants. History statistics. | `server/fuelops/shared/spec.py`, `server/fuelops/shared/stats.py` |

## Level 2: console

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Shell and routing | Page setup, polling and event stream, banners | `frontend/js/app.js` |
| API client | Reads and token-protected mutations | `frontend/js/api.js`, `frontend/js/auth.js` |
| Views | Overview, plans, alerts, supply, health, station drawer | `frontend/js/views` |
| Helpers | Safe DOM builder, charts, formatting, theme, icons | `frontend/js/dom.js`, `frontend/js/charts.js`, `frontend/js/format.js`, `frontend/js/theme.js`, `frontend/js/icons.js` |
| Login | Operator token entry for the session | `frontend/login.html`, `frontend/js/login.js` |

Related: [6. Runtime view](06-runtime-view.md), [8. Crosscutting concepts](08-crosscutting-concepts.md).
