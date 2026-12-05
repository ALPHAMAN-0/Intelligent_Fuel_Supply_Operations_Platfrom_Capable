---
status: accepted
date: 2026-09-29
decision-makers: project maintainers
---

# Simulator as an unmodified external system with REST as the source of truth

## Context and Problem Statement

The organisers publish the simulator as a Docker image, and judges run that exact image. The simulator injects faults on its REST endpoints. Its event stream has no replay and a 200-event buffer per subscriber, and its demand-history endpoint returns at most 2000 rows per call. The simulator's behaviour is the input to the whole platform. How should FuelOps read the simulator's state and write to it?

## Decision Drivers

* Judges must run the same unmodified image
* Events are lost during disconnects, so they cannot carry the state
* Every write must pass one set of safety checks
* The platform must stay correct when faults are injected

## Considered Options

* REST is the source of truth, server-sent events are hints, and one actuator is the only writer
* Build state from event payloads
* Fork the simulator and add hooks
* Poll only

## Decision Outcome

Chosen option: "REST is the source of truth, events are hints, one actuator writes", because it keeps the platform correct when events are lost or faults are injected, and it keeps the simulator unmodified.

### Consequences

* Good, because the platform stays correct when faults are injected on the simulator.
* Good, because every write goes through one component (`server/fuelops/backend/decision/actuator.py`), so safety checks sit in one place.
* Bad, because there are more REST reads per tick. Syncs are coalesced so that only one is in flight at a time.
* Risk: the simulator's actual semantics may differ from the assumptions. `server/tests/test_simulator_contract.py` checks them against the published image when it is run with a simulator URL. Its default target is the in-process test double.

### Confirmation

`server/fuelops/backend/state/sync.py` re-reads the world after each hint. `server/fuelops/backend/decision/actuator.py` is the only module that calls the allocation create and cancel endpoints. `docker-compose.yml` pins the simulator image, and no build of the simulator exists in this repository.

## Pros and Cons of the Options

### REST is the source of truth, one writer (chosen)

* Good, because state is re-read after every hint and every reconnect.
* Bad, because it costs more calls to the simulator.

### Build state from event payloads

* Good, because it needs fewer calls to the simulator.
* Bad, because events are lost during disconnects and there is no replay. See the root `architecture.md` constraints C2 and C5.

### Fork the simulator and add hooks

* Good, because it would be easier to introspect and test.
* Bad, because judges would not run the same code, and the team's own rules forbid it (root `CLAUDE.md`, hard rule 1).

### Poll only

* Good, because it is the simplest model.
* Bad, because it reacts more slowly to ticks. The event stream is used when available, and polling is the fallback when the stream is down (`server/fuelops/backend/integration/sse_listener.py`).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `server/fuelops/backend/integration/sim_client.py`, `server/fuelops/backend/integration/sse_listener.py`, `server/fuelops/backend/decision/actuator.py`, `server/tests/test_simulator_contract.py`, `docker-compose.yml`, `plan.json` (R-ENV-02). The earliest git evidence is 2026-09-29 (`plan.json` holds the simulator contract). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Matches root [architecture.md](../../architecture.md) section 1, constraints C1 to C7. See the [ADR index](README.md).
