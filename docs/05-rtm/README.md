# Requirements traceability matrix

These requirements are traced against the repository at commit `520e6ee`, checked on 2026-12-06. The brief is not in the
repository as text. Its requirements are listed as requirement IDs in `plan.json` (for example `R-CAP-01`), and those IDs
are used in the Source column. Other requirements come from the root `README.md`, from `architecture.md`, and from task
notes in `plan.json`. A requirement marked `Inferred from code` has no written source. No test was run for this matrix.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) ·
`Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works)
· `Removed` (dropped, kept for history).

**Scope.** Requirements marked `could` or not selected in `plan.json` are listed as gaps (when selected) or left out
(when not selected). Reinforcement learning (`R-INT-X5`) is not selected and is left out.

**Design links** point to the [arc42 sections](../02-arc42/README.md) and the [decision records](../04-adr/README.md).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Observe the simulated network through REST reads. Server-sent events are hints that trigger a re-read. | `plan.json` R-CAP-01, R-DATA-01 | [§4](../02-arc42/04-solution-strategy.md), [§6](../02-arc42/06-runtime-view.md), [ADR-0006](../04-adr/0006-simulator-as-unmodified-rest-source-of-truth.md) | `server/fuelops/backend/state/sync.py`, `server/fuelops/backend/integration/sse_listener.py`, `server/fuelops/backend/integration/sim_client.py` | `server/tests/test_integration_layer.py`, `server/tests/test_simulator_contract.py` | Implemented |
| FR-02 | Detect scheduled and active events, network changes, supply delays and shortfalls, demand and inventory anomalies, and shortages. | `plan.json` R-CAP-02, R-INT-D1, R-INT-D2, R-INT-D4 | [§5](../02-arc42/05-building-block-view.md) | `server/fuelops/backend/alerts/detectors.py`, `server/fuelops/backend/alerts/manager.py` | `server/tests/test_backend_units.py`, `server/tests/test_e2e.py` | Implemented |
| FR-03 | Group related alerts into incidents, each with a timeline. | `plan.json` task I3-T4 | [§5](../02-arc42/05-building-block-view.md) | `server/fuelops/backend/alerts/manager.py` | `server/tests/test_backend_units.py` | Implemented |
| FR-04 | Forecast demand per station, fuel and hour of day, with an uncertainty band. | `plan.json` R-INT-01, R-INT-P1, R-PLAT-02 | [§4](../02-arc42/04-solution-strategy.md), [model selection](../model-selection.md) | `server/fuelops/intelligence/forecast.py`, `server/models/forecast-v1.json` | `server/tests/test_forecast.py` | Implemented |
| FR-05 | Estimate stockout risk: time to stockout, and the chance of stockout within 4, 12 and 24 hours. | `plan.json` R-INT-P2, R-INT-P3, R-CAP-02, R-APP-06 | [§5](../02-arc42/05-building-block-view.md) | `server/fuelops/shared/risk.py` | `server/tests/test_risk.py` | Implemented |
| FR-06 | Estimate supply arrival times, and flag delays and shortfalls against first-seen values. | `plan.json` R-INT-P4, R-APP-07 | [§5](../02-arc42/05-building-block-view.md) | `server/fuelops/shared/world.py`, `server/fuelops/backend/alerts/detectors.py` | `server/tests/test_risk.py`, `server/tests/test_backend_units.py` | Implemented |
| FR-07 | Plan shipments with a rolling-horizon linear program that minimises unmet litres. | `plan.json` R-CAP-03, R-INT-X1 | [§4](../02-arc42/04-solution-strategy.md), [ADR-0003](../04-adr/0003-rolling-horizon-lp-planner-with-heuristic-fallback.md) | `server/fuelops/intelligence/planner.py`, `server/fuelops/backend/decision/orchestrator.py` | `server/tests/test_planner.py`, `server/tests/test_e2e.py` | Implemented |
| FR-08 | Report the binding constraints and supply bottlenecks behind each plan line. | `plan.json` R-INT-D3, R-DS-01 | [§5](../02-arc42/05-building-block-view.md) | `server/fuelops/intelligence/planner.py` | `server/tests/test_planner.py` | Partial |
| FR-09 | Fall back to a greedy heuristic when intelligence is down, slow, or disabled by policy. | `plan.json` R-INT-X2, R-RES-01, R-INT-X4 | [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-rolling-horizon-lp-planner-with-heuristic-fallback.md) | `server/fuelops/backend/decision/heuristic.py`, `server/fuelops/backend/decision/orchestrator.py`, `server/fuelops/backend/decision/intelligence_client.py` | `server/tests/test_e2e.py`, `server/tests/test_backend_units.py` | Implemented |
| FR-10 | Explain each plan line: why it is at risk, the signals, binding constraints, impact before and after, confidence and alternatives. | `plan.json` R-DS-01, R-CAP-05, R-INT-G4 | [§8](../02-arc42/08-crosscutting-concepts.md), [§6](../02-arc42/06-runtime-view.md) | `server/fuelops/backend/explain/templates.py`, `server/fuelops/intelligence/planner.py`, `server/fuelops/shared/models.py` | `server/tests/test_backend_units.py`, `server/tests/test_planner.py` | Implemented |
| FR-11 | Explain plans, incidents and the network state with Claude. Use templates when there is no key or the call fails. | `plan.json` R-INT-G1, R-INT-G2, R-INT-G5 | [§8](../02-arc42/08-crosscutting-concepts.md) | `server/fuelops/backend/explain/llm.py`, `server/fuelops/backend/explain/templates.py` | `server/tests/test_backend_units.py`, `server/tests/test_api.py` | Implemented |
| FR-12 | Hold plan lines for human review in Manual, Assisted and Auto modes. Stale data blocks automatic approval. Low confidence waits for review. | `plan.json` R-DS-02, R-RES-03; guardrail G-07 | [§6](../02-arc42/06-runtime-view.md), [§10](../02-arc42/10-quality-requirements.md), [ADR-0007](../04-adr/0007-human-in-the-loop-operating-modes.md) | `server/fuelops/backend/decision/orchestrator.py`, `server/fuelops/backend/api/routes.py` | `server/tests/test_e2e.py` | Implemented |
| FR-13 | Let operators approve, reject, modify or cancel lines and allocations. Record each decision in an audit trail. | `plan.json` R-DS-02, R-PLAT-03, R-APP-12 | [§6](../02-arc42/06-runtime-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `server/fuelops/backend/decision/orchestrator.py`, `server/fuelops/backend/api/routes.py`, `server/fuelops/backend/state/store.py` | `server/tests/test_api.py`, `server/tests/test_e2e.py`, `server/tests/test_hardening.py` | Implemented |
| FR-14 | Evaluate an edited plan as a what-if, showing risk before and after. | `plan.json` R-APP-10, R-DS-01 | [§6](../02-arc42/06-runtime-view.md) | `server/fuelops/shared/risk.py`, `server/fuelops/intelligence/main.py`, `server/fuelops/backend/api/routes.py` | `server/tests/test_planner.py`, `server/tests/test_api.py` | Implemented |
| FR-15 | Submit approved lines to the simulator through one actuator, with preflight checks and deterministic idempotency keys. | `plan.json` R-CAP-03, R-SEC-03, R-ENV-02 | [§6](../02-arc42/06-runtime-view.md), [ADR-0006](../04-adr/0006-simulator-as-unmodified-rest-source-of-truth.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `server/fuelops/backend/decision/actuator.py`, `server/fuelops/backend/decision/preflight.py` | `server/tests/test_backend_units.py`, `server/tests/test_simulator_contract.py`, `server/tests/test_hardening.py` | Implemented |
| FR-16 | Track each allocation through pending, in transit, arrived, failed and cancelled, and map it back to its plan line. | `plan.json` R-APP-07, task I2-T8 | [§6](../02-arc42/06-runtime-view.md) | `server/fuelops/backend/decision/actuator.py`, `server/fuelops/backend/state/store.py` | `server/tests/test_e2e.py` | Implemented |
| FR-17 | Provide the operator console: overview, plans, alerts and incidents, supply and shipments, health, and a station drawer. | `plan.json` R-APP-01 to R-APP-13, R-PLAT-04 | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-static-es-module-console-without-build.md) | `frontend/index.html`, `frontend/js/app.js`, `frontend/js/views/overview.js`, `frontend/js/views/plans.js`, `frontend/js/views/alerts.js`, `frontend/js/views/supply.js`, `frontend/js/views/health.js`, `frontend/js/views/station.js` | `frontend/tests/views.test.js`, `frontend/tests/app.test.js` | Implemented |
| FR-18 | Run crisis scenarios and show how each one is detected, evaluated, answered, explained and recovered. | `plan.json` R-CRISIS-01, R-CAP-04 | [§6](../02-arc42/06-runtime-view.md), [resilience evidence](../resilience-evidence.md) | `scenarios/shipment-delay.yaml`, `scenarios/demand-spike.yaml`, `scenarios/depot-constraint.yaml`, `scenarios/route-disruption.yaml`, `scenarios/combined-crisis.yaml`, `scripts/run_scenario.py` | `server/tests/test_e2e.py` | Implemented |
| FR-19 | Benchmark the no-action, heuristic and planner policies on deterministic replays. | `plan.json` R-INT-01, task I2-T7 | [benchmark](../benchmark.md) | `scripts/benchmark.py` | None (no automated test) | Implemented |
| FR-20 | Operator sign-in. Mutating actions need a bearer token. Reads stay public. | `plan.json` R-SEC-06 | [§8](../02-arc42/08-crosscutting-concepts.md) | `server/fuelops/backend/api/routes.py`, `frontend/js/auth.js`, `frontend/login.html` | `server/tests/test_auth.py`, `server/tests/test_api.py` | Implemented |
| FR-21 | Inject simulator events, faults and database outages from the console, for demonstrations. | `plan.json` task I3-T6, R-LOOP-02 | [§8](../02-arc42/08-crosscutting-concepts.md) | `server/fuelops/backend/api/routes.py`, `frontend/js/views/health.js` | `server/tests/test_api.py`, `server/tests/test_hardening.py` | Implemented |
| FR-22 | Label all shown data as simulated. | `plan.json` guardrail G-05 | [§8](../02-arc42/08-crosscutting-concepts.md) | `frontend/login.html` | `.github/workflows/ci.yml` (smoke check of the login page only) | Unverified |
| FR-23 | Predict transport delay from event history. | `plan.json` R-INT-P5 (could, selected), task OPT-T1 (not started) | None | None | None (no automated test) | Not implemented |
| FR-24 | Answer operator investigation questions, grounded in the current state. | `plan.json` R-INT-G3 (could, selected), task OPT-T2 (not started) | None | None | None (no automated test) | Not implemented |
| FR-25 | Let the operator switch the console between light and dark theme. The theme follows the OS preference until a choice is made, and the choice is kept for that viewer. | Inferred from code (commit `1d1d991`) | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#frontend) | `frontend/js/theme.js`, `frontend/js/app.js` | `frontend/tests/theme.test.js` | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Keep working when the simulator API fails. Use retries with jitter, read and write breakers, and cached state marked degraded. | `plan.json` R-RES-04, R-RES-05, R-CAP-06 | [§6](../02-arc42/06-runtime-view.md), [§10](../02-arc42/10-quality-requirements.md) (QS-02) | `server/fuelops/backend/integration/sim_client.py`, `server/fuelops/backend/integration/breaker.py`, `server/fuelops/backend/state/cache.py` | `server/tests/test_integration_layer.py` | Implemented |
| NFR-02 | Reject invalid simulator responses, keep the last good state and raise a system alert. | `plan.json` R-RES-02, R-SEC-02 | [§8](../02-arc42/08-crosscutting-concepts.md) | `server/fuelops/shared/sim_models.py`, `server/fuelops/backend/integration/sim_client.py` | `server/tests/test_integration_layer.py` | Implemented |
| NFR-03 | Keep plans and decisions across restarts. Keep running when the database is down, then write the buffered records back. | `plan.json` R-RES-04, R-DS-02 | [§7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-sqlite-file-for-durable-state.md) | `server/fuelops/backend/state/store.py`, `server/fuelops/backend/container.py` | `server/tests/test_backend_units.py`, `server/tests/test_hardening.py` | Implemented |
| NFR-04 | Show the health of each component on one board: simulator, API breaker, event stream, intelligence, decision engine, LLM, database, and latency. | `plan.json` R-HEALTH-01 | [§8](../02-arc42/08-crosscutting-concepts.md) | `server/fuelops/backend/container.py`, `server/fuelops/backend/api/routes.py`, `frontend/js/views/health.js` | `server/tests/test_api.py` | Implemented |
| NFR-05 | Export application, integration and intelligence metrics, structured logs and alert rules. | `plan.json` R-OBS-01, R-OBS-03, R-OBS-04 | [§8](../02-arc42/08-crosscutting-concepts.md) | `server/fuelops/shared/metrics.py`, `server/fuelops/shared/logging.py`, `infra/prometheus/alerts.yml`, `infra/grafana/dashboards/fuelops.json` | `server/tests/test_api.py` | Implemented |
| NFR-06 | Report CPU and memory for each service, and resource use during load tests. | `plan.json` R-OBS-02 | [§8](../02-arc42/08-crosscutting-concepts.md) | `server/fuelops/shared/metrics.py`, `loadtest/results/docker-stats.csv` | None (no automated test) | Partial |
| NFR-07 | Load-test a meaningful application path. Report latency percentiles, throughput, errors and concurrency, and explain the limits. | `plan.json` R-LOAD-01, R-LOAD-02, R-LOAD-03, R-CAP-07 | [§10](../02-arc42/10-quality-requirements.md) (QS-08) | `loadtest/locustfile.py`, `loadtest/sample_resources.py`, `docs/load-test-report.md` | None (no automated test) | Implemented |
| NFR-08 | The planner solves fast enough to run once per tick. | Inferred from code (planner solve-time metric and test) | [§10](../02-arc42/10-quality-requirements.md) (QS-07) | `server/fuelops/intelligence/planner.py`, `server/fuelops/shared/metrics.py` | `server/tests/test_planner.py` | Implemented |
| NFR-09 | Launch the full stack with one command, from a documented configuration. | `plan.json` R-DEVOPS-01, R-SEC-04 | [§7](../02-arc42/07-deployment-view.md) | `docker-compose.yml`, `server/Dockerfile`, `.env.example` | `.github/workflows/ci.yml` (compose smoke job) | Implemented |
| NFR-10 | Run a delivery pipeline with lint, tests, coverage gates, simulator contract tests, a compose smoke test and an image publish. | `plan.json` R-DEVOPS-02, R-DEVOPS-03 | [§7](../02-arc42/07-deployment-view.md) | `.github/workflows/ci.yml`, `server/Dockerfile` | `server/tests/test_simulator_contract.py`, `TestCase/test_01_domain.py` | Partial |
| NFR-11 | No secrets in code. Configuration comes from environment variables. The operator token is never bundled into the console. | `plan.json` R-SEC-01, R-SEC-05 | [§8](../02-arc42/08-crosscutting-concepts.md) | `server/fuelops/shared/config.py`, `.env.example`, `frontend/js/auth.js` | `server/tests/test_auth.py` | Partial |
| NFR-12 | Harden HTTP responses: deny framing, `nosniff`, no referrer, strict CSP on console pages, and a CORS allow-list. | `architecture.md` section 12 | [§8](../02-arc42/08-crosscutting-concepts.md) | `server/fuelops/backend/main.py`, `frontend/login.html` | `server/tests/test_hardening.py` | Implemented |
| NFR-13 | Never modify the simulator. The only domain writes are allocations and cancellations, made by the actuator. | `plan.json` R-ENV-02, guardrails G-01 and G-03 | [§3](../02-arc42/03-context-and-scope.md), [ADR-0006](../04-adr/0006-simulator-as-unmodified-rest-source-of-truth.md) | `docker-compose.yml`, `server/fuelops/backend/decision/actuator.py` | `server/tests/test_simulator_contract.py` | Implemented |
| NFR-14 | Handle surprise events from the simulator generically, from its event list and state changes. | `plan.json` R-ENV-01 | [§5](../02-arc42/05-building-block-view.md) | `server/fuelops/backend/alerts/detectors.py`, `server/fuelops/shared/world.py` | `server/tests/test_backend_units.py` | Implemented |
| NFR-15 | Document configuration, data sources, synthetic data and assumptions. | `plan.json` R-DATA-02, R-SEC-04, guardrail G-06 | [§2](../02-arc42/02-architecture-constraints.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `README.md`, `docs/model-selection.md`, `.env.example` | None (no automated test) | Implemented |
| NFR-16 | Host the stack on Render as three services from one Blueprint, with health checks on each. | `README.md` ("Hosted on Render"), `render.yaml` | [§7](../02-arc42/07-deployment-view.md), [C4 deployment](../03-c4-model/05-deployment.md) | `render.yaml`, `server/Dockerfile` | None (no automated test) | Unverified |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 25 |
| Non-functional requirements (NFR) | 16 |
| Total requirements | 41 |
| FR with an automated test | 22 |
| NFR with an automated test | 12 |
| Requirements with an automated test | 34 of 41 |
| Implemented / Partial / Not implemented / Unverified / Removed | 33 / 4 / 2 / 2 / 0 |

"With an automated test" counts a row whose Verification column names a file. That includes the CI workflow
`.github/workflows/ci.yml` (FR-22, NFR-09), which runs checks but holds no unit tests. Counting only files under
`server/tests`, `frontend/tests` or `TestCase` gives 32 of 41. The contract tests run against the in-process simulator
double by default, and against the published image only when a simulator URL is given.

## Gaps

- **No automated test:** FR-19 (the benchmark needs a running stack and resets the simulator), FR-22 (only the CI smoke
  check on the login page), NFR-06, NFR-07 (a manual load run that writes files under `loadtest/results`), NFR-09 (only
  the CI smoke job), NFR-15, NFR-16.
- **Stated but not implemented:** FR-23 (transport delay prediction, `plan.json` OPT-T1, not started) and FR-24
  (operator investigation questions, `plan.json` OPT-T2, not started).
- **Partial:** FR-08 (the planner reports binding constraints, but no separate bottleneck detector exists). NFR-06
  (process metrics come from the default Prometheus collectors; container-level figures come from `docker stats` in
  the load test only). NFR-10 (the publish job has not run on GitHub, `plan.json` I5-T4). NFR-11 (`.gitignore` has no
  rule for the local env file, see [SEC-01](../02-arc42/11-risks-and-technical-debt.md)).
- **Unverified:** FR-22 (the sign-in page shows the label, but the console pages were not checked). NFR-16 (the Render
  deployment cannot be seen from the repository; `render.yaml` is the only evidence).
- **Claimed but not verified in this repository:** FR-11 (the Claude path is unit-tested with a fake client and has not
  been run with a real API key, `plan.json` I4-T2 notes).

Related: [docs index](../README.md), [arc42](../02-arc42/README.md), [ADR index](../04-adr/README.md).
