# 8. Crosscutting concepts

Concepts that apply to more than one building block. Each one says how it works and where the code is.

## Security and operator access

- **Bearer token on mutations.** Approve, reject, modify, explain, compute, cancel, settings, briefing, audit and every
  chaos action need `Authorization: Bearer <OPERATOR_TOKEN>`. The check is `require_operator` in
  `server/fuelops/backend/api/routes.py`. It compares the token in constant time with `hmac.compare_digest`.
- **Fail closed.** With no `OPERATOR_TOKEN` set, these actions return 503. A wrong or missing token returns 401 with a
  `WWW-Authenticate` header. Rejections are counted in a metric.
- **Reads are public.** Every read endpoint works without a token. The console is readable without signing in.
- **Token handling in the browser.** The sign-in page keeps the token in `sessionStorage` for the current tab only
  (`frontend/js/auth.js`). It is sent as a header, never in a URL. The login form uses POST, so the token cannot end up
  in a query string.
- **Chaos proxy.** Chaos routes need the token and can be turned off with `CHAOS_ENABLED`. They return 403 when disabled.
- **Response headers.** Every response sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`,
  `Referrer-Policy: no-referrer` and `Content-Security-Policy: frame-ancestors 'none'`. Static console files are sent with
  `Cache-Control: no-cache`. Source: `server/fuelops/backend/main.py`.
- **Content Security Policy in the console.** Each page sets a strict policy in a `<meta>` tag. The sign-in page allows
  scripts and styles from the same origin only (`frontend/login.html`).
- **CORS.** Origins come from `CORS_ORIGINS`. Allowed headers are `Authorization` and `Content-Type`.
- **Non-root container.** The image runs as user `fuelops`.

## Validation

- **Simulator payloads** are parsed into pydantic models in `server/fuelops/shared/sim_models.py`. An invalid payload is
  rejected, the last good state is kept, and a system alert is raised (`server/fuelops/backend/integration/sim_client.py`).
- **API parameters** are bounded with pydantic `Field` and FastAPI `Query` constraints. Examples: plan list limit 1 to
  300, plan horizon 4 to 96 ticks in settings, quantity greater than zero on a line modification.
- **Settings** are validated at start-up by the same `Settings` model (`server/fuelops/shared/config.py`).
- **What-if requests** are limited by `EVALUATE_MAX_CONCURRENCY` (default 4). Extra requests get 429 with `Retry-After`.

## Error handling

- **Simulator errors** become a `SimError` with a kind and a code. Domain errors (404 and 409) are not retried.
  Transient 503s and transport errors are retried. Both error envelopes the simulator uses are parsed.
- **Allocation rejections** map to a reaction per code (for example, a capacity error defers the remainder to the next
  tick). The table is in root `architecture.md`, section 4.6. The code is in `server/fuelops/backend/decision/preflight.py`
  and `server/fuelops/backend/decision/actuator.py`.
- **Operator actions** return HTTP errors with a message. A `DecisionError` carries the status code.
- **Start-up restore** catches exceptions and logs them, so a bad stored row does not stop the backend from starting.
- **Intelligence failures** that the client reports as unavailable (timeout, unreachable, breaker open) lead to the
  heuristic fallback.

## Logging

- **JSON lines to stdout** from the standard library (`server/fuelops/shared/logging.py`). Each line has `ts`, `level`,
  `service`, `logger`, `event` and any fields passed in.
- **Event names** use `domain.action` form, for example `decision.cycle`, `fallback.activated`, `recovery.completed`,
  `auth.rejected`. The list is in root `architecture.md`, section 10.
- **Level** comes from `LOG_LEVEL`.

## Metrics and health

- **Prometheus metrics** are prefixed `fuelops_` (`server/fuelops/shared/metrics.py`). They cover HTTP requests and
  latency, simulator calls and breakers, intelligence cycles, fallbacks, planner solve time and business values.
- **Latency window** gives p50, p95 and p99 for the health board.
- **Health board.** The health route reports one line per component: backend, database, simulator liveness, simulator
  API usability, event stream, intelligence, decision engine and LLM. It also returns breaker states and sync status.
  Source: `Container.health` in `server/fuelops/backend/container.py`.
- **Alert rules** are in `infra/prometheus/alerts.yml`. Nine rules cover availability, performance and business levels.

## Persistence

- **SQLite in WAL mode** with `CREATE TABLE IF NOT EXISTS` at start-up (`server/fuelops/backend/state/store.py`).
  Tables: `sim_runs`, `demand_observations`, `snapshots`, `sim_metrics`, `alerts`, `incidents`, `plans`, `decisions`
  and `app_audit`. There are no migrations ([ADR-0004](../04-adr/0004-sqlite-file-for-durable-state.md)).
- **Degraded mode.** Each store call catches database errors, marks the store down, and returns an empty result. Plans
  and decisions are kept in memory and written back when the store returns.
- **Run epochs.** Each simulator run has an identifier. Plans, decisions and idempotency keys include it. A simulator
  reset opens a new run, so stale plans are never resubmitted.
- **Bounded memory.** The orchestrator keeps at most 300 plans and 2000 decisions in memory. Older ones are dropped
  from memory, not from the database.

## Concurrency

- **Single-flight decision cycle.** A cycle that is already running blocks the next one.
- **Operator actions hold the cycle lock**, so they cannot interleave with a new plan. Each line is re-checked after
  every await.
- **Coalesced resync.** Many hints in a short time lead to one sync at a time.

## Configuration

- **Environment first.** Settings come from environment variables, then from an optional `.env` file, then from defaults
  in `server/fuelops/shared/config.py`.
- **Documented.** Every variable is listed in `.env.example`.
- **No secrets in code or images.** Keys and tokens are read from the environment only.

## Frontend

- **Safe DOM building.** Views build elements with `frontend/js/dom.js`. The project conventions say the console sets text
  with `textContent` and never uses `innerHTML` (root `CLAUDE.md`, conventions).
- **Live updates.** The console listens on its event stream route (server-sent events) and falls back to polling.
- **Light and dark theme.** `frontend/js/theme.js` follows the OS preference until the operator picks a theme. The choice
  is kept in `localStorage` for that viewer.
- **Simulated-data label.** The sign-in page shows a `SIMULATED DATA` badge. CI checks for it in the smoke test.

## Internationalisation

Not applicable: the console, the logs and the docs are written in English only. No translation layer exists in the code.

Related: [10. Quality requirements](10-quality-requirements.md), [11. Risks and technical debt](11-risks-and-technical-debt.md).

**Evidence:** `server/fuelops/backend/api/routes.py`, `server/fuelops/backend/main.py`, `server/fuelops/backend/state/store.py`, `server/fuelops/shared/logging.py`, `server/fuelops/shared/metrics.py`, `frontend/js/theme.js`, `frontend/js/auth.js`
