---
status: accepted
date: 2026-09-29
decision-makers: project maintainers
---

# Static ES-module operator console without a build step

## Context and Problem Statement

The operator console needs live updates, a few charts and a sign-in page. The backend already serves the API on one origin. The team wanted a strict content security policy and no extra container. The build window was short, and the console must load quickly and fail in a clear way. How should the console be built and served?

## Decision Drivers

* One origin, so no CORS for the console
* A strict Content Security Policy
* No extra container and no build step in production
* Live updates from the server event stream

## Considered Options

* Plain ES modules and CSS under `frontend/`, served as static files by the backend
* React, Vite and nginx in their own container
* Server-rendered HTML pages

## Decision Outcome

Chosen option: "Plain ES modules and CSS served by the backend", because it keeps one origin, allows a strict CSP, needs no build step and no third container, and suits the live views.

### Consequences

* Good, because there is one origin, so no CORS for the console, and a strict CSP is possible.
* Good, because there is no build step in production. A file change is live after a reload, because the static files are sent with `Cache-Control: no-cache`.
* Bad, because there is no component library. Views are written by hand with the DOM helper `frontend/js/dom.js`, which sets text with `textContent`.
* Bad, because tests need jsdom and Vitest, and the coverage gate is 80 percent in CI.
* Risk: the `plan.json` stack note and the root architecture table still describe React. This is documentation drift (see [TD-05 in arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`frontend/package.json` has no build script, and `frontend/index.html` and `frontend/login.html` load ES modules directly. npm is used only for `npm run lint` and `npm run test:coverage`. `server/fuelops/backend/main.py` sets the static file headers.

## Pros and Cons of the Options

### Plain ES modules served by the backend (chosen)

* Good, because it has no bundler, container or CORS to manage.
* Bad, because every view is hand-written.

### React, Vite and nginx in their own container

* Good, because it has a component model, typed code and a large ecosystem.
* Bad, because it needs a build step, a third container and CORS between console and API.
* Neutral, because the root `architecture.md` (ADR-013) chose the static approach for one origin and no build.

### Server-rendered HTML pages

* Good, because there is no client code.
* Bad, because the live views need repeated updates from the server event stream, and full page reloads would not fit that design (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `frontend/js/dom.js`, `frontend/package.json`, `frontend/login.html`, `frontend/index.html`, `server/fuelops/backend/main.py`. The earliest git evidence is 2026-09-29, the first commit that added the frontend. The earlier stack decision in `plan.json` (DEC-01, React, Vite and TypeScript) is superseded by this record. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Matches root [architecture.md](../../architecture.md) ADR-013. See the [ADR index](README.md).
