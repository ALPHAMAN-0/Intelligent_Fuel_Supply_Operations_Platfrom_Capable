# 5. Building block view

The system's building blocks are shown as C4 diagrams. This page lists each block with its responsibility and source
path. The diagrams are in [C4 Level 2](../03-c4-model/02-container.md) and [C4 Level 3](../03-c4-model/03-component.md).

## Level 1: whitebox of the whole system

The system has four blocks, plus the simulator, which is external. The test double used by tests is not a deployed block.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Operator Console | Static operator console and sign-in page | `frontend` |
| FuelOps Backend | Sync, detection, decisions, execution, operator API, console hosting | `server/fuelops/backend` |
| FuelOps Intelligence | Forecast, risk scoring, LP plan, what-if evaluation | `server/fuelops/intelligence` |
| Shared code | Models, world-state projections, risk maths, config, logs, metrics | `server/fuelops/shared` |
| BUP Fuel Supply Simulator | Organiser image. Not part of this repository. | `docker-compose.yml` (image reference) |

## Level 2: backend

The backend is the largest block. [C4 Level 3](../03-c4-model/03-component.md#fuelops-backend) shows how its
components connect.

| Block | Responsibility | Key files | Source path |
|-------|----------------|-----------|-------------|
| Integration | Simulator client with timeouts, retries, breakers and payload validation. SSE listener with reconnect and polling fallback. | `sim_client.py`, `sse_listener.py`, `breaker.py`, `sim_errors.py` | `server/fuelops/backend/integration` |
| State | Coalesced resync on each hint, world cache, run epochs, SQLite store | `sync.py`, `cache.py`, `store.py` | `server/fuelops/backend/state` |
| Alerts | Detectors as pure functions. Alert lifecycle and incident correlation. | `detectors.py`, `manager.py` | `server/fuelops/backend/alerts` |
| Decision | Cycle, mode gate, plan lifecycle, operator actions. The actuator is the only writer. | `orchestrator.py`, `actuator.py`, `preflight.py`, `heuristic.py`, `intelligence_client.py` | `server/fuelops/backend/decision` |
| Explain | Claude calls with a timeout and cache. Deterministic templates. | `llm.py`, `templates.py` | `server/fuelops/backend/explain` |
| API | Operator REST routes and the server-sent event broadcaster | `routes.py`, `broadcast.py` | `server/fuelops/backend/api` |
| Wiring | Application factory, dependency container, backend domain types | `main.py`, `container.py`, `domain.py` | `server/fuelops/backend` |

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
| Helpers | Safe DOM builder, charts, formatting, theme (light and dark), icons | `frontend/js/dom.js`, `frontend/js/charts.js`, `frontend/js/format.js`, `frontend/js/theme.js`, `frontend/js/icons.js` |
| Login | Operator token entry for the session | `frontend/login.html`, `frontend/js/login.js` |

## Important interfaces between blocks

- Backend to intelligence: JSON over HTTP, cycle and evaluate requests, timeout `INTELLIGENCE_TIMEOUT_S`.
- Backend to simulator: REST for reads and allocations, SSE for hints.
- Console to backend: JSON over HTTP, server-sent events, bearer token on mutations.
- Shared models: `server/fuelops/shared/models.py` is imported by both services. A change to it changes both sides.

**Evidence:** `server/fuelops/backend`, `server/fuelops/intelligence`, `server/fuelops/shared`, `frontend/js`, `docker-compose.yml`
