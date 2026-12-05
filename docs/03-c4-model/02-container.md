# C4 Level 2: Container, the runnable parts of FuelOps

This diagram zooms into FuelOps. It shows the containers of the Docker Compose stack, the simulator, the Claude API
and the operator. It is for technical people who run or change the system.

```mermaid
flowchart TB
    op(["<b>Operator</b><br/>[Person]<br/>Uses the console in a browser"])
    sim["<b>BUP Fuel Supply Simulator</b><br/>[External System: organiser image]<br/>Simulated fuel network"]
    llm["<b>Claude API</b><br/>[External System]<br/>Optional explanations"]
    subgraph boundary ["FuelOps [Software System]"]
        con["<b>Operator Console</b><br/>[Container: static ES modules, HTML, CSS]<br/>Five views, a station drawer and a sign-in page"]
        be["<b>FuelOps Backend</b><br/>[Container: Python 3.11, FastAPI]<br/>Syncs the simulator, decides, executes and serves the API"]
        intel["<b>FuelOps Intelligence</b><br/>[Container: Python 3.11, FastAPI, PuLP]<br/>Forecasts, scores risk, plans with a linear program"]
        db[("<b>State Store</b><br/>[Container: SQLite file in WAL mode]<br/>Demand history, plans, decisions, alerts, audit log")]
        prom["<b>Prometheus</b><br/>[Container: Prometheus 2.55.1]<br/>Scrapes metrics and evaluates alert rules"]
        graf["<b>Grafana</b><br/>[Container: Grafana 11.3.0]<br/>Shows the FuelOps dashboard"]
    end

    op -->|"Uses<br/>[HTTP]"| con
    op -->|"Views dashboards using<br/>[HTTP]"| graf
    con -->|"Calls the API and receives updates using<br/>[JSON/HTTP, SSE]"| be
    be -->|"Requests cycle, forecast and evaluate using<br/>[JSON/HTTP]"| intel
    be -->|"Reads and writes using<br/>[SQLite]"| db
    be -->|"Reads state and submits allocations using<br/>[REST, SSE]"| sim
    be -.->|"Requests explanations using<br/>[HTTPS]"| llm
    prom -->|"Scrapes /metrics using<br/>[HTTP]"| be
    prom -->|"Scrapes /metrics using<br/>[HTTP]"| intel
    graf -->|"Queries using<br/>[PromQL]"| prom

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class op c4person
    class con,be,intel,db,prom,graf c4container
    class sim,llm c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Operator Console | Container (web app) | Static ES modules and CSS, no build step | Shows the network, plans and alerts. Sends mutations with the operator token. |
| FuelOps Backend | Container (server) | Python 3.11, FastAPI, pydantic v2, httpx | Syncs the simulator, runs the decision cycle, submits allocations, serves the API and the console files |
| FuelOps Intelligence | Container (server) | Python 3.11, FastAPI, PuLP with CBC | Forecasts demand, estimates stockout risk, plans 24 ticks ahead and evaluates what-if plans |
| State Store | Container (data store) | SQLite file in WAL mode, on the `backend-data` volume | Keeps mirrored history, snapshots, plans, decisions, alerts, incidents and the audit log |
| Prometheus | Container (monitoring) | Prometheus 2.55.1 | Scrapes both services and evaluates the alert rules in `infra/prometheus/alerts.yml` |
| Grafana | Container (monitoring) | Grafana 11.3.0 | Shows the dashboard provisioned from `infra/grafana` |
| BUP Fuel Supply Simulator | External system | Organiser image, tag 1.0.0 | The simulated world. Its REST API and event stream are used. |
| Claude API | External system | Anthropic API | Optional. Explanations only. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Operator | Operator Console | Uses the console | HTTP |
| Operator Console | FuelOps Backend | Reads the API, receives updates, sends mutations with the bearer token | JSON over HTTP, server-sent events |
| FuelOps Backend | FuelOps Intelligence | Requests a cycle, a forecast or an evaluation. The backend falls back to its heuristic if this call fails. | JSON over HTTP, `INTELLIGENCE_URL` |
| FuelOps Backend | State Store | Writes and reads state. Degraded mode keeps the backend running if the file fails. | SQLite (`DATABASE_PATH`) |
| FuelOps Backend | BUP Fuel Supply Simulator | Reads the world and, through one actuator, writes allocations | REST and SSE, `SIM_BASE_URL` |
| FuelOps Backend | Claude API | Requests explanations under a timeout, with a cache. Optional. | HTTPS |
| Prometheus | FuelOps Backend and FuelOps Intelligence | Scrapes `/metrics` | HTTP |
| Grafana | Prometheus | Queries the stored metrics | PromQL |

**Evidence:** `docker-compose.yml`, `server/fuelops/backend/main.py`, `server/fuelops/intelligence/main.py`, `server/fuelops/backend/state/store.py`, `infra/prometheus/prometheus.yml`, `infra/grafana/provisioning/datasources/prometheus.yml`
