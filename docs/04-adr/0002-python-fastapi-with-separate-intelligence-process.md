---
status: accepted
date: 2026-09-29
decision-makers: project maintainers
---

# Python FastAPI backend and a separate intelligence process

## Context and Problem Statement

FuelOps needs an operator API, a simulator client, a decision loop and a linear-programming planner. The brief asks that the system keeps working when its intelligence component fails. The build window was 24 hours for two or three people. The planner and forecaster are numerical code, so the team wanted a language with a good numerical ecosystem. Which language, framework and process layout should the platform use?

## Decision Drivers

* A real failure boundary, so that the heuristic fallback can be shown working
* A language with a strong numerical ecosystem for the planner and forecaster
* One dependency set and one image for a short build window
* Shared request and response models between the two services

## Considered Options

* Python 3.11 with FastAPI, backend and intelligence as two processes from one image
* One process for backend and intelligence
* Two projects and two images

## Decision Outcome

Chosen option: "Python 3.11 with FastAPI, backend and intelligence as two processes from one image", because it gives a real failure boundary (the heuristic fallback is a stated requirement) and keeps one dependency set and one Dockerfile.

### Consequences

* Good, because killing the intelligence container shows the fallback working. Compose starts the backend even when intelligence is not healthy.
* Good, because there is one dependency set (`server/requirements.txt`) and one image.
* Bad, because the services talk over HTTP, so the models in `server/fuelops/shared/models.py` must stay in step with both sides.
* Bad, because the backend and intelligence each read their own timeout setting (`INTELLIGENCE_TIMEOUT_S` on the backend side).
* Risk: model drift would show up only at run time. The tests in `server/tests/` cover the shared models in-process.

### Confirmation

`server/pyproject.toml` sets `requires-python = ">=3.11"`. `server/Dockerfile` builds one image on `python:3.11-slim`. `docker-compose.yml` runs the `intelligence` service from that image with a different command.

## Pros and Cons of the Options

### Python 3.11 with FastAPI, two processes (chosen)

* Good, because the failure boundary is real and demonstrable.
* Good, because one image serves both processes.
* Bad, because every cycle that calls intelligence crosses an HTTP boundary.

### One process for backend and intelligence

* Good, because there is one service to run and no HTTP call between the parts.
* Bad, because a slow solve blocks the decision loop, and a crash takes the operator API down too.
* Bad, because there is no real failure boundary to show the fallback.

### Two projects and two images

* Good, because each service can be released on its own.
* Bad, because there are two dependency sets, two Dockerfiles and duplicated models.
* Bad, because the time limit of the build window made this too costly (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `server/pyproject.toml`, `server/Dockerfile`, `server/requirements.txt`, `server/fuelops/backend/main.py`, `server/fuelops/intelligence/main.py`, `server/fuelops/shared/models.py`, `docker-compose.yml`. The earliest git evidence is 2026-09-29 (the `plan.json` decisions DEC-01 and DEC-10, and the first `server/` commits). The original reasoning was not recorded; points marked (inferred) are reconstructed.

The root [architecture.md](../../architecture.md) gives the same choice as its ADR-001, ADR-002 and ADR-009. See the [ADR index](README.md).
