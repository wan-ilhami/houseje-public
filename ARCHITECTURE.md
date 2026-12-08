# Architecture

High-level, public-safe view of how Houseje is built. No internal addresses, credentials or infrastructure identifiers, only the shape of the system.

## One app, one database

Houseje is one Next.js 16 application with a Postgres database. There is no separate backend service and no mobile app: server actions and route handlers do the server work.

## Pure design engine

The core is a pure engine with no I/O. It turns land and brief into a design:

- layout generation (zoned plan, three options, rule-based doors)
- drawing output (walls, openings, structure grid) and DXF export
- elevations, site boundary from the survey plan, placement around existing buildings
- electrical and plumbing layers
- cost estimate, budget, sun and wind, approvals checklist, PDF report

Because the engine does no I/O, it is covered by fast unit tests and reused by the UI, the report and the handover pack.

## Data model

- **users** and **sessions** — account with hashed credentials, email verification, lockout state; one session row per login so a device can be signed out alone.
- **projects** — land facts, brief, design (JSON), a version for the save lock, archive flag, and the read-only share link with optional expiry and password.
- **project versions** — snapshots for history and restore.
- **share views** and **audit log** — who looked at a shared design, and an activity trail per user.
- **renders** — one image per project view.
- **rate limits and one-time email links** — kept in Postgres.

Migrations are plain SQL, applied once each and recorded by a small migration script.

## Auth and safety

- Email and password sign-in. Session is a signed cookie, httpOnly, 30 days, backed by a session row; logout ends one device, a reset or log out everywhere ends all.
- Every project query is scoped to the signed-in user.
- Cross-site state-changing requests are refused. Security headers and an enforced content security policy are set at the framework level, and the end-to-end journey fails on any policy violation.
- Rate limits live in Postgres. Login, signup and reset are limited per client; AI routes are limited per user and need a verified email. Five wrong sign-ins lock an account for 15 minutes.
- Health endpoints for liveness and database readiness. Logs are JSON lines.

## AI features

AI features (geran reading, layout review, site design, photo renders) run through local command-line tools under the owner's own login, with no API credentials in the app. Prompts are built from fixed server-side constants and structured output is validated against a schema. These features only work on the development machine; nothing AI is deployed yet.

## Local and target infrastructure

- **Local:** a shared local stack runs Postgres and a mail catcher; one command starts everything and migrates.
- **Target:** serverless hosting, managed Postgres and a real mail provider.

```mermaid
flowchart LR
  B[Browser] --> N[Next.js app]
  N -->|server actions| DB[(Postgres)]
  N -->|AI routes, rate limited| C[Local AI CLIs]
  N -->|verify and reset mail| M[Mail provider]
  B -->|read-only share link| N
```

## What this repo publishes

Only this overview and the version table. It intentionally carries no application source or infrastructure configuration.
