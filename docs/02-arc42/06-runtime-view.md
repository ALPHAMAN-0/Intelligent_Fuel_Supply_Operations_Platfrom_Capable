# 6. Runtime view

Four scenarios show how the parts work together at run time. Participant names match the
[C4 Level 2 and Level 3 pages](../03-c4-model/README.md).

## Scenario A: one tick from observation to submitted shipments

The simulator announces a tick. The backend re-reads the world, asks the intelligence service for a plan, gates each
line, and submits the lines that pass.

```mermaid
sequenceDiagram
  autonumber
  participant S as BUP Fuel Supply Simulator
  participant L as SSE Listener
  participant Y as State Sync
  participant O as Orchestrator
  participant I as FuelOps Intelligence
  participant A as Actuator
  participant D as Detectors
  participant U as Operator Console

  S-->>L: simulation tick hint
  L->>Y: schedule coalesced resync
  Y->>S: GET instance, depots, stations, routes, supply, events, allocations, metrics
  Y->>S: GET demand history with limit
  Y->>O: world state for tick t
  O->>I: POST cycle with state and parameters
  I-->>O: forecasts, risks and plan with projections
  O->>O: mode gate on each plan line
  O->>A: submit lines that pass the gate
  A->>S: GET depot, station and routes again
  A->>S: POST allocation with idempotency key
  O->>D: evaluate alerts and incidents
  O-->>U: plan created on event stream
```

Source: `server/fuelops/backend/state/sync.py`, `server/fuelops/backend/decision/orchestrator.py`,
`server/fuelops/backend/decision/actuator.py`. The mode gate is described in [ADR-0007](../04-adr/0007-human-in-the-loop-operating-modes.md).

## Scenario B: intelligence is down, so the heuristic plan is used

The backend keeps deciding. The plan is tagged as produced by the heuristic policy, and an alert is raised.

```mermaid
sequenceDiagram
  autonumber
  participant O as Orchestrator
  participant C as Intelligence Client
  participant I as FuelOps Intelligence
  participant H as Heuristic Policy
  participant D as Alert Manager
  participant U as Operator Console

  O->>C: cycle request
  C->>I: POST cycle
  Note over C,I: timeout or connection error, or breaker open
  C-->>O: unavailable with reason
  O->>H: build heuristic plan
  H-->>O: plan tagged heuristic
  O->>D: raise intelligence fallback alert
  O-->>U: fallback banner and plan
  Note over O,I: next cycle tries intelligence again once the breaker allows it
```

Source: `server/fuelops/backend/decision/intelligence_client.py`, `server/fuelops/backend/decision/heuristic.py`,
`server/fuelops/backend/decision/orchestrator.py`. The timeout is set by `INTELLIGENCE_TIMEOUT_S` (default 3 seconds).
The breaker opens after 2 failures and waits 10 seconds, with fixed values in code (see [OPS-03 in §11](11-risks-and-technical-debt.md)).

## Scenario C: operator approves a plan

Approvals run under the same lock as the decision cycle, so a new plan cannot change lines in the middle of an approval.
Each line is checked again after every await.

```mermaid
sequenceDiagram
  autonumber
  participant U as Operator Console
  participant API as Operator API
  participant O as Orchestrator
  participant A as Actuator
  participant S as BUP Fuel Supply Simulator

  U->>API: approve plan with optional line numbers and bearer token
  API->>O: approve under cycle lock
  O->>A: submit each approved line
  A->>S: GET depot, station and routes
  A->>S: POST allocation with idempotency key
  S-->>A: 201 or 200, or domain error
  A-->>O: line status updated
  O-->>API: plan with new statuses
  API->>S: resync after the action
  API-->>U: updated plan
```

Source: `server/fuelops/backend/api/routes.py` (approve and resync), `server/fuelops/backend/decision/orchestrator.py`.
A domain error from the simulator maps to a line status. The codes and their reactions are in
[8. Crosscutting concepts](08-crosscutting-concepts.md#error-handling) and root `architecture.md` section 4.6.

## Scenario D: the simulator returns 503

Reads are retried with jitter. When the breaker opens, the last good state is kept and marked degraded. The console
keeps reading from the cache.

```mermaid
sequenceDiagram
  autonumber
  participant Y as State Sync
  participant C as Simulator Client
  participant S as BUP Fuel Supply Simulator
  participant W as World Cache
  participant U as Operator Console

  Y->>C: read instance
  C->>S: GET attempt 1
  S-->>C: 503 fault injected
  C->>C: wait with jitter, then retry
  C->>S: GET attempts 2 and 3
  S-->>C: 503
  C->>C: read breaker opens after the failure threshold
  Y->>W: keep last good state, marked degraded
  U->>W: read state through the API
  W-->>U: cached state with degraded flag
  Note over C,S: after the cooldown the breaker half-opens and one probe is sent
```

Source: `server/fuelops/backend/integration/sim_client.py`, `server/fuelops/backend/integration/breaker.py`,
`server/fuelops/backend/state/cache.py`. The drill results are in [resilience drills](../resilience-drills.md).

Related: [7. Deployment view](07-deployment-view.md), [10. Quality requirements](10-quality-requirements.md).

**Evidence:** `server/fuelops/backend/state/sync.py`, `server/fuelops/backend/integration/sim_client.py`, `server/fuelops/backend/decision/orchestrator.py`, `server/fuelops/backend/api/routes.py`
