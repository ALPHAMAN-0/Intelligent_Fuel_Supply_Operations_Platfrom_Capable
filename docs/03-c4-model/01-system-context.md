# C4 Level 1: System Context, FuelOps and its neighbours

This diagram shows FuelOps as one box, the operator who uses it, and the external systems it depends on. It is for
everyone who needs the big picture.

```mermaid
flowchart TB
    op(["<b>Operator</b><br/>[Person]<br/>Watches the fuel network and approves plans"])
    fo["<b>FuelOps</b><br/>[Software System]<br/>Forecasts shortages, plans shipments and submits approved allocations"]
    sim["<b>BUP Fuel Supply Simulator</b><br/>[External System]<br/>Simulated fuel network with a REST API and an event stream"]
    llm["<b>Claude API</b><br/>[External System]<br/>Writes plan and incident explanations when a key is set"]

    op -->|"Monitors and approves plans using<br/>[HTTPS]"| fo
    fo -->|"Reads state and submits allocations using<br/>[REST/HTTP]"| sim
    sim -->|"Sends tick hints using<br/>[SSE]"| fo
    fo -->|"Requests explanations using<br/>[HTTPS, optional]"| llm

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class op c4person
    class fo c4system
    class sim,llm c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Operator | Person | Web browser | Watches the network, reviews plans, approves or rejects lines |
| FuelOps | Software system | Python, JavaScript | Observes, forecasts, plans and executes against the simulator with human review |
| BUP Fuel Supply Simulator | External system | Organiser Docker image, tag 1.0.0 | The simulated world. Never modified. Its REST API is the source of truth. |
| Claude API | External system | Anthropic API through the `anthropic` SDK | Optional. Writes explanations. Never on the decision path. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Operator | FuelOps | Monitors the network and approves, rejects or edits plan lines | HTTPS, server-sent events |
| FuelOps | BUP Fuel Supply Simulator | Reads state and submits or cancels allocations | REST under the v1 prefix |
| BUP Fuel Supply Simulator | FuelOps | Sends tick hints that trigger a re-read | SSE under the v1 prefix |
| FuelOps | Claude API | Requests explanations. Templates are used when there is no key or the call fails. | HTTPS (Messages API) |

## Scope

Inside: observation, detection, forecasting, planning, reviewed execution against the simulator, explanations, the
operator console, health and metrics. Outside: any real fuel infrastructure, purchasing or credentials. All data is
simulated and labelled as such. See [arc42 §3](../02-arc42/03-context-and-scope.md).

**Evidence:** `docker-compose.yml`, `server/fuelops/backend/integration/sim_client.py`, `server/fuelops/backend/integration/sse_listener.py`, `server/fuelops/backend/explain/llm.py`, `frontend/login.html`
