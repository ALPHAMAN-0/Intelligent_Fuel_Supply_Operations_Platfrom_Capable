# C4 deployment view: where the containers run

This supplementary diagram shows the two places the stack runs: a developer machine with Docker Compose, and the Render
Blueprint in the Singapore region. The GitHub Container Registry holds the image that both use. The simulator image is
the organiser's, and it is pulled, not built.

```mermaid
flowchart TB
    subgraph devMachine ["Developer machine [Deployment node: Docker Compose 2.24 or newer]"]
        conI["<b>Operator Console</b><br/>[Container: static files served by the backend]"]
        beI["<b>FuelOps Backend</b><br/>[Container: Python 3.11, port 8080]"]
        inI["<b>FuelOps Intelligence</b><br/>[Container: Python 3.11, port 8090]"]
        dbI[("<b>State Store</b><br/>[Container: SQLite on the backend-data volume]")]
        simI["<b>BUP Fuel Supply Simulator</b><br/>[Container: organiser image, port 8000]"]
        promI["<b>Prometheus</b><br/>[Container: port 9090]"]
        grafI["<b>Grafana</b><br/>[Container: port 3001]"]
    end

    subgraph renderNode ["Render [Deployment node: hosted Blueprint, Singapore region, free plan]"]
        rsim["<b>fuelops-simulator</b><br/>[Container: organiser image]"]
        rint["<b>fuelops-intelligence</b><br/>[Container: Docker image from server/Dockerfile]"]
        rbe["<b>fuelops-backend</b><br/>[Container: Docker image from server/Dockerfile]<br/>Serves the console"]
    end

    ghcr["<b>GitHub Container Registry</b><br/>[Deployment node: image registry]<br/>Holds fuelops-server images tagged with the commit SHA"]

    conI -.->|"Served by"| beI
    beI -->|"Reads state and submits allocations using<br/>[REST, SSE]"| simI
    beI -->|"Requests cycles using<br/>[HTTP]"| inI
    beI -->|"Writes using<br/>[SQLite]"| dbI
    promI -->|"Scrapes"| beI
    promI -->|"Scrapes"| inI
    grafI -->|"Queries"| promI
    rbe -->|"Reads state and submits allocations using<br/>[REST, HTTPS]"| rsim
    rbe -->|"Requests cycles using<br/>[HTTPS]"| rint
    ghcr -.->|"Image pulled by"| beI
    ghcr -.->|"Image pulled by"| rbe

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class conI,beI,inI,dbI,simI,promI,grafI,rsim,rint,rbe c4container
    class ghcr c4external
    style devMachine fill:none,stroke:#444444
    style renderNode fill:none,stroke:#444444
```

## Notes

- Compose: `docker-compose.yml`. The `tools` and `locust` services run only with their profiles and are not drawn.
- Render: `render.yaml` defines the three services. The backend reaches the other two by public URL, set through
  `SIM_BASE_URL` and `INTELLIGENCE_URL`.
- The State Store on Render has no persistent disk, so it is lost on every deploy, restart or sleep. See
  [ADR-0004](../04-adr/0004-sqlite-file-for-durable-state.md).
- Prometheus and Grafana run only in Compose. They are not part of the Render Blueprint.

**Evidence:** `docker-compose.yml`, `render.yaml`, `server/Dockerfile`, `.github/workflows/ci.yml`
