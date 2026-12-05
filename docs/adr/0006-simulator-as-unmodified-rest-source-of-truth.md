# ADR-0006: Simulator as an unmodified external system with REST as the source of truth

**Date**: 2026-09-29
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date is the earliest evidence: `plan.json` (dated 2026-09-29) holds the simulator contract and requirement R-ENV-02. Matches root `architecture.md` section 1, constraints C1 to C7.

## Context
The organisers publish the simulator as a Docker image. Judges run that exact image. The simulator injects faults on its
REST endpoints, its event stream has no replay and a 200-event buffer per subscriber, and its demand-history endpoint
returns at most 2000 rows per call. Its behaviour is the input to the whole platform, so any assumption about it
must be checked.

## Decision
We never modify the simulator. We treat its REST API as the source of truth. Each server-sent event is only a hint. It
triggers a fresh REST read, and so does every reconnect. Only the actuator writes allocations, through
the allocation create and cancel calls. The admin endpoints are used only by tests, scripts and the token-gated chaos
drawer, never by the decision loop.

## Alternatives Considered
### Alternative 1: Build state from event payloads
- **Pros**: fewer calls to the simulator.
- **Cons**: events are lost during disconnects and there is no replay.
- **Why not**: root `architecture.md` constraints C2 and C5.

### Alternative 2: Fork the simulator and add hooks
- **Pros**: easier introspection and testing.
- **Cons**: judges would not run the same code, and the team's own rules forbid it (`CLAUDE.md` hard rule 1).
- **Why not**: the rule was set so that the platform works against the published image.

### Alternative 3: Poll only
- **Pros**: simplest model.
- **Cons**: slower reaction to ticks.
- **Why not**: the event stream is used when available. Polling is the fallback when the stream is down (the SSE listener module).

## Consequences
### Positive
- The platform stays correct when faults are injected on the simulator.
- Every write goes through one component, so safety checks sit in one place.

### Negative
- More REST reads per tick. Syncs are coalesced so only one is in flight at a time.

### Risks
- The simulator's actual semantics may differ from the assumptions. `server/tests/test_simulator_contract.py` checks the
  assumptions against the published image when it is run with a simulator URL. Its default target is the in-process
  test double.
