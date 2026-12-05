# 7. Deployment view

FuelOps runs in two places: on a developer machine with Docker Compose, and on Render with a Blueprint. The
[C4 deployment diagram](../03-c4-model/05-deployment.md) shows both.

## Local run with Docker Compose

Copy `.env.example` to a local `.env` file, set `OPERATOR_TOKEN`, then run `docker compose up -d --build` (root
`README.md`, section 1). Do not commit `.env`. See the secret warning in [11. Risks](11-risks-and-technical-debt.md) item SEC-01.

| Service | Image or build | Host port | Health check | Notes |
|---------|----------------|-----------|--------------|-------|
| `simulator` | Organiser image, tag 1.0.0 | 8000 | GET on the v1 health route | Clock set by `SIMULATION_SPEED`, `TICK_MINUTES`, `SIMULATOR_START_MODE` |
| `backend` | Built from `server/Dockerfile` | 8080 | GET on the live health route | Waits for a healthy simulator. Waits only for a started intelligence service. |
| `intelligence` | Same image, different command | 8090 | GET on the health route | Stateless per request |
| `prometheus` | Prometheus image, version 2.55.1 | 9090 | none | Scrapes both services. Loads `infra/prometheus/alerts.yml`. |
| `grafana` | Grafana image, version 11.3.0 | 3001 | none | Anonymous read-only viewer. Dashboard provisioned from `infra/grafana`. |
| `tools` | Same image | none | none | Only with the `tools` profile. Runs scenario and benchmark scripts. |
| `locust` | Locust image, version 2.32.4 | 8089 | none | Only with the `loadtest` profile |

Compose reads an optional `.env` file for the services that use the shared image (intelligence, backend and tools).
The backend keeps its SQLite file on the `backend-data` volume.

## Image

`server/Dockerfile` (root build context):

- Base image `python:3.11-slim` (build argument `BASE_IMAGE`).
- Installs `server/requirements.txt`, or `requirements-dev.txt` when `INSTALL_DEV=1`. Offline builds can add a local
  wheelhouse with `PIP_EXTRA`.
- Copies `fuelops`, `models`, `tests` and the `frontend` folder into the image.
- Runs as the non-root user `fuelops` (uid 10001). The data folder inside the image is owned by that user.
- The default command starts the backend on port 8080. The intelligence service overrides the command.

## Hosted: Render Blueprint

`render.yaml` defines three services on the free plan, in the Singapore region:

| Service | Runtime | Health check |
|---------|---------|--------------|
| `fuelops-simulator` | Organiser image | GET on the v1 health route |
| `fuelops-intelligence` | Docker, from `server/Dockerfile` | GET on the health route |
| `fuelops-backend` | Docker, from `server/Dockerfile` | GET on the live health route |

The backend reaches the other two by public URL, set through `SIM_BASE_URL` and `INTELLIGENCE_URL`. Render generates
`OPERATOR_TOKEN`. `ANTHROPIC_API_KEY` is optional and is prompted for once. Render caveats from the file:

- Free services sleep after 15 minutes without requests.
- There is no persistent disk, so the SQLite store is lost on every deploy, restart or sleep.
- The simulator's `/admin` is reachable by anyone who knows its URL.

Rollback on Render is done from the service's Events page, as `render.yaml` describes. Rollback with Compose is in the
root `README.md`, section 13.

## Environment variable names

Names only. Values belong in a local env file (not committed) or in the platform's secret settings. The full list is in
`.env.example`.

| Group | Names |
|-------|-------|
| Operator access | `OPERATOR_TOKEN`, `CHAOS_ENABLED`, `CORS_ORIGINS` |
| Simulator | `SIMULATION_SPEED`, `TICK_MINUTES`, `SIMULATOR_START_MODE`, `SIM_BASE_URL`, `SIM_CONNECT_TIMEOUT_S`, `SIM_READ_TIMEOUT_S`, `SIM_RETRIES` |
| Resilience | `BREAKER_FAILURE_THRESHOLD`, `BREAKER_RESET_TIMEOUT_S`, `POLL_INTERVAL_MS`, `SSE_ENABLED` |
| Storage | `DATABASE_PATH` (a default is set in code, `./data/fuelops.db`) |
| Intelligence | `INTELLIGENCE_URL`, `INTELLIGENCE_TIMEOUT_S`, `MODEL_VERSION` |
| Decisions | `DECISIONS_ENABLED`, `PLANNER_POLICY`, `OPERATING_MODE`, `DECISION_EVERY_N_TICKS`, `PLAN_HORIZON_TICKS`, `PLAN_SAFETY_Z`, `PLAN_TTL_TICKS`, `MIN_SHIPMENT_L`, `AUTO_APPROVE_MIN_CONFIDENCE`, `AUTO_APPROVE_MAX_LITERS`, `HISTORY_WINDOW_TICKS`, `EVALUATE_MAX_CONCURRENCY` |
| Explanations | `ANTHROPIC_API_KEY`, `ANTHROPIC_BASE_URL`, `LLM_MODEL`, `LLM_EFFORT`, `LLM_MAX_TOKENS`, `LLM_TIMEOUT_S`, `LLM_AUTO_EXPLAIN` |
| Observability | `LOG_LEVEL`, `GRAFANA_ADMIN_PASSWORD` |
| Image and deploy | `IMAGE_REPO`, `IMAGE_TAG` |
| Load test | `LOAD_USERS`, `LOAD_SPAWN_RATE`, `LOAD_DURATION`, `LOAD_WRITE_WEIGHT`, `LOAD_SHAPE`, `LOAD_THINK_SCALE` |

## Continuous integration

`.github/workflows/ci.yml` runs on pushes to `main` and on every pull request:

| Job | What it does |
|-----|--------------|
| backend | Installs dev requirements. Runs ruff. Runs pytest with a coverage gate of 80 percent. Runs the TestCase suite. |
| frontend | `npm ci`, ESLint, and Vitest with coverage |
| contract | Starts the simulator image as a service and runs the contract tests against it |
| compose-smoke | Builds the backend image, starts the stack, checks health endpoints, and replays a crisis scenario |
| publish | On `main` only. Pushes the image to GHCR, tagged with the commit SHA and `latest`. |

The publish job had not yet run on GitHub when `plan.json` was last updated (task I5-T4). See
[11. Risks and technical debt](11-risks-and-technical-debt.md).

Related: [8. Crosscutting concepts](08-crosscutting-concepts.md), root `README.md` section 13 (rollback).

**Evidence:** `docker-compose.yml`, `server/Dockerfile`, `render.yaml`, `.env.example`, `.github/workflows/ci.yml`, `server/fuelops/shared/config.py`
