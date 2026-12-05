# 2. Architecture constraints

[Back to index](README.md)

## Technical constraints

| Constraint | Source |
|------------|--------|
| The simulator runs as the organisers' published image, pinned to tag 1.0.0, and is never modified. | `docker-compose.yml`, `CLAUDE.md` hard rule 1 |
| Python 3.11 or newer. | `server/pyproject.toml` (`requires-python`), `server/Dockerfile` (base image `python:3.11-slim`) |
| FastAPI with pydantic v2 for both services. | `server/requirements.txt` |
| Persistence is one SQLite file in WAL mode, with tables created at startup. There are no migrations. | `server/fuelops/backend/state/store.py`, [ADR-0004](../adr/0004-sqlite-file-for-durable-state.md) |
| The planner uses PuLP below version 4 with the bundled CBC solver. | `server/requirements.txt`, [ADR-0003](../adr/0003-rolling-horizon-lp-planner-with-heuristic-fallback.md) |
| The console is ES modules with no build step. Npm is used only for tests and lint. | `frontend/package.json`, [ADR-0005](../adr/0005-static-es-module-console-without-build.md) |
| The stack must launch with Docker Compose, version 2.24 or newer. | root `README.md`, section 1 |
| The free Render plan has no persistent disk, and its services sleep. | `render.yaml` comments |
| The LLM is optional. The decision path never waits for it. | `server/fuelops/backend/explain/llm.py`, root `CLAUDE.md` hard rule 10 |

## Organisational constraints

| Constraint | Source |
|------------|--------|
| The build window was 24 hours for two or three people. | `plan.json` (`project.build_window`), `CLAUDE.md` |
| Scope was cut to fit (one image for both services, detectors in the backend, five views, no migration tool). | `plan.json` decision DEC-10 |
| Work is delivered as small vertical slices. `main` must always run with `docker compose up`. | `CLAUDE.md` hard rule 15 |

## Conventions

| Convention | Where it is enforced or stated |
|------------|--------------------------------|
| Only the simulator's allocation create and cancel calls write to the simulator, and only from the actuator. | `CLAUDE.md` hard rule 2, `server/fuelops/backend/decision/actuator.py` |
| The simulator's admin endpoints are used only by tests, scripts and the chaos drawer. | `CLAUDE.md` hard rule 3 |
| Idempotency keys are deterministic: `fo-{run_id}-{plan_id}-{line}-{part}`. | `server/fuelops/backend/decision/actuator.py` |
| No secrets in code. Configuration comes from environment variables. Every variable is listed in `.env.example`. | `CLAUDE.md` hard rule 13 |
| Metric names start with `fuelops_`. Log events use `domain.action` names. | `CLAUDE.md`, `server/fuelops/shared/metrics.py` |
| Ruff with a 120-character line limit. Backend coverage gate of 80 percent. Frontend coverage gate of 80 percent. | `server/pyproject.toml`, `.github/workflows/ci.yml` |
| Conventional commit messages (`feat:`, `fix:`, `docs:`, `test:`, `ci:`). | `CLAUDE.md` |

Related: [1. Introduction](01-introduction-and-goals.md), [4. Solution strategy](04-solution-strategy.md).
