# ADR-0005: Static ES-module operator console without a build step

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown. The earlier stack decision in `plan.json` (DEC-01, dated 2026-09-29) chose React, Vite and TypeScript for the frontend. This record supersedes that part. Matches root `architecture.md` ADR-013.

## Context
The operator console needs live updates, a few charts and a sign-in page. The backend already serves the API on one
origin. The team wanted a strict content security policy and no extra container. The build window was short. The
console is also judged as a working product, so it must load quickly and fail in a clear way.

## Decision
The console is plain ES modules and CSS under `frontend/`, served by the backend as static files. There is no bundler
in production. Pages set a strict Content Security Policy in a `<meta>` tag. Npm is used only for development: Vitest
tests and ESLint (`frontend/package.json`). Views build their DOM with `frontend/js/dom.js`, which uses `textContent`.

## Alternatives Considered
### Alternative 1: React, Vite and nginx in their own container
- **Pros**: a component model, typed code, a large ecosystem.
- **Cons**: a build step, a third container, and CORS between console and API.
- **Why not**: root `architecture.md` ADR-013 chose the static approach for one origin and no build. The `plan.json` stack note still lists React, so it is out of date.

### Alternative 2: Server-rendered HTML pages
- **Pros**: no client code.
- **Cons**: the live views need repeated updates from the server event stream.
- **Why not**: (inferred) the console is driven by `/api/stream` events. Full page reloads would not fit that design.

## Consequences
### Positive
- One origin, so no CORS for the console and a strict CSP is possible.
- No build step in production. A file change is live after a reload (cache headers are set to revalidate).

### Negative
- No component library. Views are written by hand with the DOM helper.
- Tests need jsdom and Vitest. The coverage gate is 80 percent in CI.

### Risks
- The `plan.json` stack note and the root architecture table still describe React. This is documentation drift, see
  [11-risks-and-technical-debt](../architecture/11-risks-and-technical-debt.md).
