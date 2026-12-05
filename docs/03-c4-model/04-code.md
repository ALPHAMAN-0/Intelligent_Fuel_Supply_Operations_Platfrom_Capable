# C4 Level 4: Code, the core domain entities

This level shows the core entities of the decision path only: the plan, its lines and submissions, the decision audit
record, and the alert and incident pair. Fields are shown as the code declares them (`server/fuelops/backend/domain.py`).
Simulator payload models and the what-if models are left out.

```mermaid
classDiagram
    class PlanRecord {
        +int id
        +int run_id
        +int tick
        +str policy
        +Mode mode
        +str status
        +int expires_tick
        +bool stale_inputs
        +str fallback_reason
        +str explanation_source
    }
    class PlanLineRecord {
        +str status
        +str approved_by
        +str decision_reason
        +str needs_review_reason
    }
    class Submission {
        +int part
        +float quantity
        +str idempotency_key
        +int allocation_id
        +str status
        +int http_status
        +str error
    }
    class Decision {
        +int id
        +int run_id
        +int plan_id
        +int line_no
        +str actor
        +str action
        +str reason
        +int tick
    }
    class Alert {
        +str id
        +int run_id
        +str kind
        +Severity severity
        +str title
        +str status
        +int opened_tick
        +int resolved_tick
        +str incident_id
    }
    class Incident {
        +str id
        +str key
        +str title
        +Severity severity
        +str status
        +int opened_tick
        +str summary
        +str summary_source
    }
    class TimelineEntry {
        +int tick
        +str text
    }
    PlanRecord "1" *-- "many" PlanLineRecord : lines
    PlanLineRecord "1" *-- "many" Submission : submissions
    PlanRecord "1" ..> "many" Decision : recorded as plan_id
    Incident "1" *-- "many" TimelineEntry : timeline
    Incident "1" o-- "many" Alert : alert_ids
```

**Notes**

- `PlanLineRecord` extends the shared `PlanLine` model in `server/fuelops/shared/models.py`. That model holds the
  projections, confidence and alternatives shown in the console.
- A `Decision` actor is `operator`, `auto:<mode>` or `system`. Its action is one of approve, reject, modify, expire,
  cancel, auto_approve or submit.
- A `Submission` carries the deterministic idempotency key `fo-{run_id}-{plan_id}-{line}-{part}`.
- The store keeps these records as JSON documents in the tables listed in [arc42 §8](../02-arc42/08-crosscutting-concepts.md#persistence).

**Evidence:** `server/fuelops/backend/domain.py`, `server/fuelops/shared/models.py`, `server/fuelops/backend/state/store.py`
