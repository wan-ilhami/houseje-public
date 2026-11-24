# Architecture

High-level, public-safe view of how Houseje is built. No internal addresses, credentials or infrastructure identifiers, only the shape of the system.

## One app, one database

Houseje is one Next.js 16 application with a Postgres database. There is no separate backend service and no mobile app: server actions and route handlers do the server work.

## Pure design engine

The core is a pure engine with no I/O. It turns land and brief into a design:

- layout generation (zoned plan, three options, rule-based doors)
- drawing output (walls, openings, structure grid) and DXF export
- elevations, site boundary from the survey plan
- electrical and plumbing layers
- cost estimate, budget, sun and wind, approvals checklist, PDF report

Because the engine does no I/O, it is covered by fast unit tests and reused by the UI, the report and the handover pack.

## Data model

- **users** — account with hashed credentials, email verification, lockout state and an optional single sign-on subject.
- **projects** — land facts, brief, design (JSON) and a share identifier for the read-only link.
- **renders** — one image per project view.
- **rate limits and one-time email links** — kept in Postgres.

Migrations are plain SQL, applied once each and recorded by a small migration script.

## Auth and safety

- Shared single sign-on (OIDC with PKCE) when configured, local sign-in otherwise. Session is a signed cookie, httpOnly, 30 days. Back-channel logout invalidates older cookies.
- Every project query is scoped to the signed-in user.
- Cross-site state-changing requests are refused. Security headers and an enforced content security policy are set at the framework level, and the end-to-end journey fails on any policy violation.
- Rate limits live in Postgres. Login, signup and reset are limited per client; AI routes are limited per user and need a verified email. Five wrong sign-ins lock an account for 15 minutes.
- Health endpoints for liveness and database readiness. Logs are JSON lines.

## AI features

AI features (geran reading, layout review, site design, photo renders) run through local command-line tools under the owner's own login, with no API credentials in the app. Prompts are built from fixed server-side constants and structured output is validated against a schema. These features only work on the development machine; nothing AI is deployed yet.

## Local and target infrastructure

- **Local:** Docker Compose runs Postgres and a mail catcher; one command starts everything and migrates.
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
