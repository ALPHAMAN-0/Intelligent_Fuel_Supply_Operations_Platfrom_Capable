# 12. Glossary

Terms as this repository uses them, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. One numbered file per significant decision. See the [ADR index](../04-adr/README.md). |
| Actuator | The only component that calls the simulator's allocation create and cancel endpoints. It re-reads the world and runs preflight before each write. Source: `server/fuelops/backend/decision/actuator.py`. |
| Allocation | A shipment created in the simulator from a depot to a station over a route. It has an id and a status. |
| arc42 | The 12-section template for software architecture documentation. This folder follows it. |
| Assisted mode | The default operating mode. Only confident, small, incident-free lines are approved automatically. The rest wait for a human. |
| Auto mode | Every line that passes preflight is approved automatically. |
| Binding constraint | A limit that stops the planner from shipping more, for example a dispatch cap or a route limit. Shown on each plan line. |
| Breaker | A circuit breaker. It opens after repeated failures, waits for a cooldown, then sends one probe (CLOSED, OPEN, HALF_OPEN). Source: `server/fuelops/backend/integration/breaker.py`. |
| C4 model | The four-level (plus deployment) model of diagrams used in [03-c4-model](../03-c4-model/README.md). |
| Chaos drawer | The console panel, token-gated, that injects events and faults into the simulator. |
| Demand multiplier | A per-station factor on demand. It is read from the simulator's station data. |
| Depot | A fuel source with stock and a dispatch capacity per tick. |
| Heuristic | The greedy fallback allocation policy. It is also the benchmark baseline. |
| Idempotency key | A deterministic key sent with each allocation, in the form `fo-{run_id}-{plan_id}-{line}-{part}`. A retry reuses it. |
| Incident | A group of related alerts (by entity, region or event) with a timeline and an optional summary. |
| Intelligence service | The FuelOps process that forecasts, scores risk and plans. Also called FuelOps Intelligence in the C4 pages. |
| LP | Linear program. The planner minimises unmet litres subject to flow and capacity limits. |
| Manual mode | Nothing executes without a human approval. |
| Mode gate | The check that decides whether a plan line is approved automatically or waits for review. |
| MADR | Markdown Architectural Decision Records, the format of the ADRs in this folder. |
| Noise floor | The forecast error expected from random jitter alone. Forecast error is compared with it. |
| Plan | One set of proposed shipments for one tick. Each plan has lines and an expiry tick. |
| Plan line | One proposed shipment. It has a status, projections, confidence and alternatives. |
| Policy | The decision method in use: `planner` (LP) or `heuristic`. |
| Preflight | Checks that replay the simulator's validation order before a write. Source: `server/fuelops/backend/decision/preflight.py`. |
| P(stockout) | The estimated chance of running out within 4, 12 or 24 hours. |
| RTM | Requirements traceability matrix. See [05-rtm](../05-rtm/README.md). |
| Run epoch | One simulator run, identified by `run_id`. A reset starts a new epoch. |
| Service level | Served litres divided by the sum of served and unmet litres. The judged metric. |
| Spec prior | The starting demand levels taken from the simulator guide, before data is learned. |
| SSE | Server-sent events. The simulator's stream sends hints. The console's event stream sends updates. |
| Stale data | A simulator response marked with `X-Simulator-Stale: true`. Automatic approval is blocked while it lasts. |
| Station | A fuel retail point with inventory and capacity per fuel type. |
| Supply arrival | A scheduled delivery of fuel into a depot, with a planned tick and quantity. |
| Tick | One simulated time step. The default is 15 simulated minutes (`TICK_MINUTES`). |
| Time to stockout | Estimated hours until a station's projected inventory reaches zero. |
| What-if | An evaluation of a fixed plan without changing state. It gives risk before and after. |

Related: [5. Building block view](05-building-block-view.md), [root CLAUDE.md](../../CLAUDE.md).

**Evidence:** `server/fuelops/backend/decision/actuator.py`, `server/fuelops/backend/integration/breaker.py`, `server/fuelops/backend/decision/preflight.py`, `server/fuelops/shared/config.py`
