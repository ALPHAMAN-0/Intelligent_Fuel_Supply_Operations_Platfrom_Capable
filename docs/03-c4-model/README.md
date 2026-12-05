# C4 model: the architecture at four zoom levels

The C4 model (https://c4model.com) shows the architecture as maps at different zoom levels. These pages are the
single source for the diagrams. [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System Context](01-system-context.md) | FuelOps as one box, its operator and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The runnable parts (console, backend, intelligence, store, monitoring) and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the backend, the intelligence service and the console | Developers |
| 4 | [Code](04-code.md) | The core domain entities of the backend and the shared models | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run: Docker Compose on a developer machine, and the Render Blueprint | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line
   responsibility.
2. Every arrow has a label: a verb phrase and the protocol, for example `Reads state and submits allocations using [REST, SSE]`.
3. Every diagram has a heading that says its level and scope.
4. No diagram has more than about 20 elements. Larger areas are split (the backend has its own level 3 page).
5. Names are the same in every level, in arc42, in the ADRs and in the [RTM](../05-rtm/README.md). The names are listed
   in [arc42 §3](../02-arc42/03-context-and-scope.md) and used exactly as written.
6. Only what exists. Each element and arrow is backed by code or configuration. The test double in
   `server/fuelops/simfake/` is used only by tests, so it is not drawn.

**Evidence:** `docker-compose.yml`, `server/fuelops/backend/main.py`, `server/fuelops/intelligence/main.py`, `frontend/index.html`
