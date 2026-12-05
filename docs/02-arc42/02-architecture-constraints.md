# 2. Architecture constraints

Constraints are fixed. The team could not change them in the build window.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The simulator runs as the organisers' published image, pinned to tag 1.0.0, and is never modified. | `docker-compose.yml`, root `CLAUDE.md` hard rule 1, [ADR-0006](../04-adr/0006-simulator-as-unmodified-rest-source-of-truth.md) |
| Python 3.11 or newer. | `server/pyproject.toml` (`requires-python >=3.11`), `server/Dockerfile` (base image `python:3.11-slim`) |
| FastAPI with pydantic v2 for both services. | `server/requirements.txt` |
| Persistence is one SQLite file in WAL mode, with tables created at startup. There are no migrations. | `server/fuelops/backend/state/store.py`, [ADR-0004](../04-adr/0004-sqlite-file-for-durable-state.md) |
| The planner uses PuLP below version 4, with the bundled CBC solver. | `server/requirements.txt` (`PuLP>=2.8,<4`), [ADR-0003](../04-adr/0003-rolling-horizon-lp-planner-with-heuristic-fallback.md) |
| The console is ES modules with no build step. npm is used only for tests and lint. | `frontend/package.json`, [ADR-0005](../04-adr/0005-static-es-module-console-without-build.md) |
| The stack must launch with Docker Compose, version 2.24 or newer. | root `README.md` (section 1) |
| The free Render plan has no persistent disk, and its services sleep. | `render.yaml` comments |
| The LLM is optional. The decision path never waits for it. | `server/fuelops/backend/explain/llm.py`, root `CLAUDE.md` hard rule 10 |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The build window was 24 hours for a team of two or three. | `plan.json` (`project.build_window`), root `CLAUDE.md` |
| Scope was cut to fit: one image for both services, detectors in the backend, five views, no migration tool. | `plan.json` decision DEC-10 |
| Work is delivered as small vertical slices. `main` must always run with `docker compose up`. | root `CLAUDE.md` hard rule 15 |
| All data is simulated, and the console labels it as such. | `frontend/login.html` (badge), `CLAUDE.md` hard rule 14 |

## Conventions

| Convention | Where it is enforced or stated |
|------------|--------------------------------|
| Only the actuator's allocation create and cancel calls write to the simulator. | root `CLAUDE.md` hard rule 2, `server/fuelops/backend/decision/actuator.py` |
| The simulator's admin endpoints are used only by tests, scripts and the chaos drawer. | root `CLAUDE.md` hard rule 3 |
| Idempotency keys are deterministic: `fo-{run_id}-{plan_id}-{line}-{part}`. | `server/fuelops/backend/decision/actuator.py` |
| No secrets in code. Configuration comes from environment variables. Every variable is listed in `.env.example`. | root `CLAUDE.md` hard rule 13, `.env.example` |
| Metric names start with `fuelops_`. Log events use `domain.action` names. | `server/fuelops/shared/metrics.py`, `server/fuelops/shared/logging.py` |
| Ruff with a 120-character line limit. Backend coverage gate of 80 percent. Frontend coverage gate of 80 percent. | `server/pyproject.toml`, `.github/workflows/ci.yml`, `frontend/package.json` |
| Conventional commit messages (`feat:`, `fix:`, `docs:`, `test:`, `ci:`). | root `CLAUDE.md` |

Related: [1. Introduction](01-introduction-and-goals.md), [4. Solution strategy](04-solution-strategy.md).

**Evidence:** `server/pyproject.toml`, `server/requirements.txt`, `server/Dockerfile`, `frontend/package.json`, `render.yaml`, `.github/workflows/ci.yml`, `CLAUDE.md`
