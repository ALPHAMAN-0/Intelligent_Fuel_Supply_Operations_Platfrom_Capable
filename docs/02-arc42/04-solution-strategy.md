# 4. Solution strategy

The strategy follows the loop the brief asks for: Observe, Detect, Predict, Decide, Simulate, Act, Monitor, Recover
(root `README.md`, section 2).

## Key choices

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Language and framework | Python 3.11, FastAPI, pydantic v2 for both services | The optimiser and forecaster are numerical code. The simulator's ecosystem is Python (root `architecture.md`, ADR-001). [ADR-0002](../04-adr/0002-python-fastapi-with-separate-intelligence-process.md) |
| Process layout | Backend and intelligence are two processes from one image | A real failure boundary, so the heuristic fallback can be shown working (root `architecture.md`, ADR-002). [ADR-0002](../04-adr/0002-python-fastapi-with-separate-intelligence-process.md) |
| Decision method | Rolling-horizon LP, 24 ticks, re-planned every tick, with a heuristic fallback | Shipment lags, dispatch caps and scheduled disruptions need joint planning. The objective is unmet litres. [ADR-0003](../04-adr/0003-rolling-horizon-lp-planner-with-heuristic-fallback.md) |
| Forecast | Structural model: rate per station, fuel and hour, times the demand multiplier. No gradient-boosted model. | Demand structure is known and observable (root `architecture.md`, ADR-008). See [model selection](../model-selection.md). |
| Optimiser library | PuLP with the bundled CBC solver | Installs with pip and works offline (root `architecture.md`, ADR-011). [ADR-0003](../04-adr/0003-rolling-horizon-lp-planner-with-heuristic-fallback.md) |
| Storage | One SQLite file in WAL mode | One container fewer and no network dependency (root `architecture.md`, ADR-012). [ADR-0004](../04-adr/0004-sqlite-file-for-durable-state.md) |
| Console | Static ES modules served by the backend | One origin, no build, strict CSP (root `architecture.md`, ADR-013). [ADR-0005](../04-adr/0005-static-es-module-console-without-build.md) |
| Simulator integration | REST is the truth, SSE is a hint, one writer | The simulator's event stream has no replay (root `architecture.md`, constraints C2 and C5). [ADR-0006](../04-adr/0006-simulator-as-unmodified-rest-source-of-truth.md) |
| Human oversight | One plan per cycle, with Manual, Assisted and Auto modes | Operators cannot review one recommendation per tick at simulation speed (root `architecture.md`, ADR-010). [ADR-0007](../04-adr/0007-human-in-the-loop-operating-modes.md) |
| Explanations | Claude API, with deterministic templates when there is no key, a timeout or an error | The model explains numbers the system computed. It never decides (root `architecture.md`, ADR-005). |

## How the strategy shapes the structure

- The decision loop runs inside the backend and is single-flight. A slow cycle never stacks on another.
- Detectors run in the backend, so alerts still work when intelligence is down (root `architecture.md`, ADR-009).
- Reads are served from the cache and the SQLite mirror. The console never triggers simulator calls.
- All writes go through one actuator. It re-reads the world and runs preflight checks before every POST.

## How the quality goals are met

Each quality goal in [1. Introduction](01-introduction-and-goals.md) maps to a mechanism and a test. The mapping is in
[10. Quality requirements](10-quality-requirements.md). The requirement-by-requirement trace is in the
[RTM](../05-rtm/README.md).

Related: [5. Building block view](05-building-block-view.md), [9. Architecture decisions](09-architecture-decisions.md).

**Evidence:** `architecture.md`, `server/fuelops/backend/decision/orchestrator.py`, `server/fuelops/backend/decision/actuator.py`, `server/fuelops/shared/config.py`
