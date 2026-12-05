# C4 Level 3: Component, the parts inside each container

This page zooms into three containers: the backend, the intelligence service and the operator console. The backend
is the one with the most structure, so it has the largest diagram.

## FuelOps Backend

The backend keeps the world state in step with the simulator, detects alerts, runs the decision cycle and is the only
component that writes to the simulator. The actuator is the only writer of allocations.

```mermaid
flowchart TB
    sim["<b>BUP Fuel Supply Simulator</b><br/>[External System]"]
    int["<b>FuelOps Intelligence</b><br/>[Container: FastAPI]"]
    llm["<b>Claude API</b><br/>[External System]"]
    con["<b>Operator Console</b><br/>[Container: static ES modules]"]
    db[("<b>State Store</b><br/>[Container: SQLite]")]

    subgraph beBoundary ["FuelOps Backend [Container: Python 3.11, FastAPI]"]
        sse["<b>SSE Listener</b><br/>[Component: httpx stream]<br/>Turns simulator hints into resync requests, polls when the stream is down"]
        simc["<b>Simulator Client</b><br/>[Component: httpx]<br/>Timeouts, retries with jitter, breakers, payload validation"]
        sync["<b>State Sync</b><br/>[Component: Python]<br/>Coalesces resyncs and rebuilds the world state"]
        cache["<b>World Cache</b><br/>[Component: Python]<br/>Last good state, marked degraded when the simulator fails"]
        det["<b>Detectors</b><br/>[Component: Python]<br/>Pure functions that raise alerts from the state"]
        mgr["<b>Alert Manager</b><br/>[Component: Python]<br/>Alert lifecycle and incident correlation"]
        orch["<b>Orchestrator</b><br/>[Component: Python]<br/>Runs the decision cycle and applies the mode gate"]
        ic["<b>Intelligence Client</b><br/>[Component: httpx]<br/>Calls the intelligence service and opens its breaker"]
        heu["<b>Heuristic Policy</b><br/>[Component: Python]<br/>Greedy plan used when intelligence is unavailable"]
        pre["<b>Preflight</b><br/>[Component: Python]<br/>Replays the simulator's validation before each write"]
        act["<b>Actuator</b><br/>[Component: Python]<br/>The only component that writes allocations"]
        exp["<b>Explainer</b><br/>[Component: Python]<br/>Claude calls under a timeout and cache, or templates"]
        st["<b>Store Adapter</b><br/>[Component: sqlite3]<br/>Reads and writes the state store, with degraded mode"]
        api["<b>Operator API</b><br/>[Component: FastAPI routes]<br/>REST routes and bearer token checks"]
        bc["<b>Event Broadcaster</b><br/>[Component: server-sent events]<br/>Pushes updates to the console"]
    end

    sse -->|"Receives tick hints using<br/>[SSE]"| sim
    sse -->|"Triggers a resync"| sync
    sync -->|"Reads state using<br/>[REST]"| simc
    simc -->|"Calls<br/>[REST/HTTP]"| sim
    sync -->|"Updates"| cache
    sync -->|"Mirrors history and snapshots through"| st
    cache -->|"Feeds"| det
    det -->|"Raises alerts to"| mgr
    mgr -->|"Persists through"| st
    cache -->|"Feeds"| orch
    orch -->|"Requests a plan from"| ic
    ic -->|"Calls<br/>[JSON/HTTP]"| int
    orch -->|"Falls back to"| heu
    orch -->|"Submits approved lines to"| act
    act -->|"Checks each line with"| pre
    act -->|"Writes allocations through"| simc
    orch -->|"Explains plans through"| exp
    exp -.->|"Requests text using<br/>[HTTPS]"| llm
    orch -->|"Persists plans and decisions through"| st
    st -->|"Reads and writes<br/>[SQLite]"| db
    api -->|"Approves, rejects and edits through"| orch
    api -->|"Reads alerts from"| mgr
    api -->|"Reads state from"| cache
    api -->|"Publishes updates through"| bc
    con -->|"Calls the API and receives events from"| api
    bc -->|"Sends events to"| con

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class int,con,db c4container
    class sse,simc,sync,cache,det,mgr,orch,ic,heu,pre,act,exp,st,api,bc c4component
    class sim,llm c4external
    style beBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| SSE Listener | Component | httpx stream | Turns simulator hints into resyncs. Polls when the stream is down. | `server/fuelops/backend/integration/sse_listener.py` |
| Simulator Client | Component | httpx | Timeouts, retries with full-jitter backoff on 503 and transport errors, breakers, validation | `server/fuelops/backend/integration/sim_client.py`, `server/fuelops/backend/integration/breaker.py` |
| State Sync | Component | Python | Coalesces resyncs and rebuilds the world state | `server/fuelops/backend/state/sync.py` |
| World Cache | Component | Python | Last good state. Marked degraded when the simulator fails. | `server/fuelops/backend/state/cache.py` |
| Detectors | Component | Python | Pure functions that raise alerts for events, supply, demand, inventory and shortages | `server/fuelops/backend/alerts/detectors.py` |
| Alert Manager | Component | Python | Alert lifecycle and incidents with a timeline | `server/fuelops/backend/alerts/manager.py` |
| Orchestrator | Component | Python | Decision cycle, mode gate, plan lifecycle and operator actions | `server/fuelops/backend/decision/orchestrator.py` |
| Intelligence Client | Component | httpx | Calls the intelligence service. Its breaker opens after 2 failures (fixed in code). | `server/fuelops/backend/decision/intelligence_client.py` |
| Heuristic Policy | Component | Python | Greedy fallback plan, also the benchmark baseline | `server/fuelops/backend/decision/heuristic.py` |
| Preflight | Component | Python | Replays validation before a write | `server/fuelops/backend/decision/preflight.py` |
| Actuator | Component | Python | The only writer of allocations. Deterministic idempotency keys. | `server/fuelops/backend/decision/actuator.py` |
| Explainer | Component | Python, `anthropic` SDK | Claude explanations under a timeout and cache, or templates | `server/fuelops/backend/explain/llm.py`, `server/fuelops/backend/explain/templates.py` |
| Store Adapter | Component | `sqlite3` | Reads and writes the state store. Degraded mode keeps decisions in memory. | `server/fuelops/backend/state/store.py` |
| Operator API | Component | FastAPI routes | REST routes, bearer token checks, what-if concurrency limit | `server/fuelops/backend/api/routes.py` |
| Event Broadcaster | Component | server-sent events | Pushes updates to the console | `server/fuelops/backend/api/broadcast.py` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| SSE Listener | BUP Fuel Supply Simulator | Receives tick hints | SSE |
| Simulator Client | BUP Fuel Supply Simulator | Reads state and writes allocations | REST |
| Intelligence Client | FuelOps Intelligence | Requests cycles and evaluations. Timeout `INTELLIGENCE_TIMEOUT_S`. | JSON over HTTP |
| Explainer | Claude API | Requests explanations. Optional. | HTTPS |
| Store Adapter | State Store | Reads and writes rows | SQLite |

## FuelOps Intelligence

The intelligence service is stateless per request. It is started from the same image as the backend, as a separate
process, so that a slow solve cannot block the decision loop.

```mermaid
flowchart TB
    be["<b>FuelOps Backend</b><br/>[Container: FastAPI]"]

    subgraph intBoundary ["FuelOps Intelligence [Container: Python 3.11, FastAPI]"]
        iapi["<b>Intelligence API</b><br/>[Component: FastAPI]<br/>Cycle, evaluate, forecast, health and metrics endpoints"]
        fc["<b>Structural Forecaster</b><br/>[Component: Python]<br/>Hour-of-day rates per station and fuel, with a jitter estimate"]
        pl["<b>Planner</b><br/>[Component: PuLP with CBC]<br/>Rolling 24-tick linear program that minimises unmet litres"]
        rk["<b>Risk and What-if</b><br/>[Component: Python, shared code]<br/>Stockout probability and before and after evaluation"]
    end

    be -->|"Requests cycle, forecast and evaluate using<br/>[JSON/HTTP]"| iapi
    iapi -->|"Forecasts using"| fc
    iapi -->|"Plans using"| pl
    iapi -->|"Scores and evaluates using"| rk
    pl -->|"Uses projections from"| rk
    fc -->|"Supplies demand rates to"| rk

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class be c4container
    class iapi,fc,pl,rk c4component
    style intBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Intelligence API | Component | FastAPI | Health, model info, forecast, cycle, evaluate and metrics endpoints | `server/fuelops/intelligence/main.py` |
| Structural Forecaster | Component | Python | Learns hour-of-day rates from the mirrored history, starts from a prior file | `server/fuelops/intelligence/forecast.py`, `server/models/forecast-v1.json` |
| Planner | Component | PuLP with CBC | Rolling-horizon linear program. Returns plan lines with projections and binding constraints. | `server/fuelops/intelligence/planner.py` |
| Risk and What-if | Component | Python, shared | Stockout probability, projections and the evaluate function | `server/fuelops/shared/risk.py` |

## Operator Console

The console is static. It has no build step and sets all text with `textContent` through one DOM helper.

```mermaid
flowchart TB
    be["<b>FuelOps Backend</b><br/>[Container: FastAPI]"]

    subgraph conBoundary ["Operator Console [Container: static ES modules]"]
        shell["<b>Console Shell</b><br/>[Component: ES module]<br/>Page setup, polling, event stream and banners"]
        apic["<b>API Client</b><br/>[Component: ES module]<br/>Reads, and mutations with the operator token"]
        views["<b>Views</b><br/>[Component: ES modules]<br/>Overview, plans, alerts, supply, health and station drawer"]
        help["<b>UI Helpers</b><br/>[Component: ES modules]<br/>Safe DOM builder, charts, formatting, theme and icons"]
        login["<b>Sign-in Page</b><br/>[Component: ES module]<br/>Holds the operator token for this tab only"]
    end

    shell -->|"Renders with"| views
    views -->|"Build elements with"| help
    views -->|"Reads and mutates through"| apic
    shell -->|"Reads through"| apic
    login -->|"Checks the token through"| apic
    apic -->|"Calls<br/>[JSON/HTTP, bearer token]"| be

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class be c4container
    class shell,apic,views,help,login c4component
    style conBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Console Shell | Component | ES module | Page setup, polling, event stream, banners | `frontend/js/app.js`, `frontend/js/console-page.js` |
| API Client | Component | ES module | Reads and token-protected mutations | `frontend/js/api.js`, `frontend/js/auth.js` |
| Views | Component | ES modules | Overview, plans, alerts, supply, health and station drawer | `frontend/js/views/` |
| UI Helpers | Component | ES modules | Safe DOM builder, charts, formatting, theme, icons | `frontend/js/dom.js`, `frontend/js/charts.js`, `frontend/js/format.js`, `frontend/js/theme.js`, `frontend/js/icons.js` |
| Sign-in Page | Component | ES module | Operator token entry for the session | `frontend/login.html`, `frontend/js/login-page.js`, `frontend/js/login.js` |

**Evidence:** `server/fuelops/backend/api/routes.py`, `server/fuelops/backend/container.py`, `server/fuelops/backend/api/broadcast.py`, `frontend/js/app.js`, `frontend/js/api.js`
