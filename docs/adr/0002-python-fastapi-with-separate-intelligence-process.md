# ADR-0002: Python FastAPI backend and a separate intelligence process

**Date**: 2026-09-29
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is the earliest evidence: `plan.json` decision DEC-01 (stack) and DEC-10 (one project and image) are dated 2026-09-29. Matches root `architecture.md` ADR-001, ADR-002 and ADR-009.

## Context
The platform needs an operator API, a simulator client, a decision loop and a linear-programming planner. The brief
asks that the system keeps working when its intelligence component fails. The build window was 24 hours for two or
three people. The planner and forecaster are numerical code, so the team wanted a language with a good numerical
ecosystem. The code in `server/fuelops/backend/` and `server/fuelops/intelligence/` shares models from
`server/fuelops/shared/`.

## Decision
We use Python 3.11 with FastAPI and pydantic v2 for both services. They live in one Python project (`server/`) and one
Docker image (`server/Dockerfile`). The backend runs as `fuelops.backend.main:app` and the intelligence service runs as
`fuelops.intelligence.main:app`, each as its own process on its own port.

## Alternatives Considered
### Alternative 1: One process for backend and intelligence
- **Pros**: one service to run, no HTTP call between the parts.
- **Cons**: a slow solve blocks the decision loop. A crash takes the operator API down too. There is no real
  failure boundary to demonstrate the fallback.
- **Why not**: the fallback to the heuristic policy is a stated requirement (brief section 11). Root `architecture.md`
  ADR-002 says the separate process exists for that reason.

### Alternative 2: Two projects and two images
- **Pros**: each service can be released on its own.
- **Cons**: two dependency sets, two Dockerfiles, duplicated models.
- **Why not**: root `architecture.md` ADR-009 (one dependency set and one Dockerfile for a build window of 24 hours). (inferred) the time limit was the main reason.

## Consequences
### Positive
- Killing the intelligence container shows the fallback working (compose starts the backend even when intelligence
  is not healthy).
- One dependency set (`server/requirements.txt`) and one image.

### Negative
- The services talk over HTTP, so request and response models in `server/fuelops/shared/models.py` must stay in step
  with both sides.
- The backend and intelligence each read their own timeout setting (`INTELLIGENCE_TIMEOUT_S` on the backend side).

### Risks
- Model drift between the two sides would show up only at run time. Tests in `server/tests/` cover the shared models
  in-process.
