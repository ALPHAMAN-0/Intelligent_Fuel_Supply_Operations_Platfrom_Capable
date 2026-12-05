# 11. Risks and technical debt

[Back to index](README.md)

Each item states what the code or files show, and a suggested mitigation. Items are ordered roughly by impact on a
reviewer or an operator.

## Documentation and configuration drift

| ID | Item | Evidence | Suggested mitigation |
|----|------|----------|----------------------|
| TD-01 | Root `architecture.md` gives values that differ from the code. Intelligence timeout is stated as 1.5 s (section 4.5). The code default is 3.0. LLM timeout is stated as 8 s (section 4.7). The code default is 30 s. | `server/fuelops/shared/config.py` | Correct the numbers in `architecture.md` in the same change that touches the config. |
| TD-02 | Root `architecture.md` section 6 lists tables `forecasts`, `allocations`, `plan_lines` and `app_audit_log`. The store creates `sim_runs`, `demand_observations`, `snapshots`, `sim_metrics`, `alerts`, `incidents`, `plans`, `decisions` and `app_audit`. | `server/fuelops/backend/state/store.py` (schema constant) | Align the table list with the schema, or note what is planned. |
| TD-03 | `architecture.md` section 3 lists files such as intelligence/risk.py and intelligence/evaluate.py. Risk and evaluation code is in `server/fuelops/shared/risk.py`. | file tree in `server/fuelops/` | Update the file layout. |
| TD-04 | `architecture.md` section 10 lists five alert rules with names that differ from the nine rules in the Prometheus file. | `infra/prometheus/alerts.yml` | Replace the list with the nine rules. |
| TD-05 | `plan.json` stack note names React, Vite, Postgres, pandas and OR-Tools GLOP. The code uses static ES modules, SQLite, PuLP and CBC. | `plan.json` (`project.stack`) | Mark the stack note as superseded by [ADR-0004](../adr/0004-sqlite-file-for-durable-state.md) and [ADR-0005](../adr/0005-static-es-module-console-without-build.md). |
| TD-06 | Code comments cite ADR-013 for PuLP. The root architecture numbers that choice as ADR-011. | `server/fuelops/intelligence/planner.py` (module docstring) | Align the comment with the architecture numbering. |
| TD-07 | Root `README.md` (section 15) says the forecast parameter file refers to scripts/train_forecast.py for a learned prior, and that this script is not in the repository. | root `README.md` section 15; the script it names is not in the file list | Add the script, or remove the reference. |

## Build and packaging

| ID | Item | Evidence | Suggested mitigation |
|----|------|----------|----------------------|
| TD-08 | Two dependency lists disagree. `server/pyproject.toml` lists ortools, sqlalchemy, asyncpg, aiosqlite, structlog, numpy and pydantic-settings. `server/requirements.txt`, used by the Dockerfile, does not. | both files | Choose one source of truth. Remove unused packages. |
| TD-09 | The publish job has not yet run on GitHub. | `plan.json` task I5-T4 ("Not yet executed on GitHub Actions") | Run it once on a branch and record the result. |
| TD-10 | The repository tree includes a wheelhouse folder of binary wheels and generated load-test result files. | `server/wheelhouse`, `loadtest/results` | Decide whether these belong in version control. Record the decision in an ADR. |

## Security and secrets handling

| ID | Item | Evidence | Suggested mitigation |
|----|------|----------|----------------------|
| SEC-01 | `.gitignore` has no rule for the env file (.env). It only re-includes `.env.example`. The root README and `architecture.md` say the env file is ignored. The SQLite database folder under the server is not ignored either. | `.gitignore` | Add rules for the env file and the database file before the next commit. Confirm with a secret scan. |
| SEC-02 | Compose uses the placeholder `change-me-in-dotenv` as the default Grafana admin password when `GRAFANA_ADMIN_PASSWORD` is empty. Grafana also allows anonymous viewers. | `docker-compose.yml` | Require the variable to be set, or document the default clearly. |
| SEC-03 | A single shared operator token is used. Every mutation is recorded as the actor `operator`, so there is no per-person audit trail. | `server/fuelops/backend/api/routes.py` (`require_operator`) | Accept as a demo limit, or add named tokens. |
| SEC-04 | On the free Render plan the simulator's `/admin` is reachable by anyone with its URL. | `render.yaml` comments | Make the simulator a private service on a paid plan, as the file suggests. |

## Operations and resilience

| ID | Item | Evidence | Suggested mitigation |
|----|------|----------|----------------------|
| OPS-01 | The database is lost on every redeploy, restart or sleep on the free Render plan. | `render.yaml` comments | Add a persistent disk or a managed database. |
| OPS-02 | The backend is one process with one SQLite writer. Scaling out is not supported. | `server/fuelops/backend/state/store.py` | Accept for the demo. Move to a network database before scaling. |
| OPS-03 | The intelligence breaker uses fixed values (threshold 2, reset 10 s) in code, not in settings. | `server/fuelops/backend/decision/intelligence_client.py` | Expose the values through `Settings`. |
| OPS-04 | Known one-tick error in the world model. The planner may expect a disrupted route or closed station back one tick early. Pending shipments are credited one tick late. | root `architecture.md` section 5.6 | Apply the fix described there and re-baseline the planner tests. The preflight check re-reads the route before every write, so no failed allocation results. |
| OPS-05 | Claude explanations are unit-tested with a fake client only. The real API was not exercised with a key. | `plan.json` task I4-T2 notes | Run a manual smoke test in a private environment with a key set in the environment. |

## Gaps against the requirements

The gap list is kept in the [traceability matrix](../requirements/traceability-matrix.md) (section 5, Gaps). It is not repeated here.

Related: [10. Quality requirements](10-quality-requirements.md), [12. Glossary](12-glossary.md).
