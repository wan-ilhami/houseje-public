# Houseje

**Design a house from your own land: a concept design and a clear brief to take to an architect.**

Houseje is a web app for home owners in Malaysia. Enter the land facts from the title document (geran tanah) and the legs of the survey plan, pick a brief (storeys, bedrooms, bathrooms, car porch, wet kitchen, style), and Houseje produces a concept design.

## What's inside

- **Three floor-plan options** — zoned layouts with a verandah, a wide corridor, an en-suite master bedroom and stacked wet rooms. Rooms are draggable, so you can adjust a layout and compare options side by side.
- **Layers** — electrical, plumbing and structure grid layers over each plan, plus elevations.
- **3D massing model** — the house in the chosen style, on the site boundary taken from the survey plan.
- **Site design** — driveway, lawn, trees, fence and drains proposed around the house.
- **Layout review** — an automated review of the plan from the view of a Malaysian architect, with a score, good points and issues with fixes.
- **Cost estimate** — an elemental estimate in RM. A quantity surveyor must price the real project.
- **Approvals checklist** — the Malaysian steps a project needs before building.
- **Handover pack** — a printable report, a PDF and a DXF file for the architect.
- **Read-only share link** — show a design to family or an architect without an account.
- **Photo renders** — images of the house in the chosen style, generated from a 3D view.

## Concept only

Houseje never produces construction drawings. Every output says that plans need a registered architect (local authority submission), a licensed electrical contractor and a licensed plumber. Structure output is a sketch grid; a civil and structural engineer must design the real structure.

## Privacy

Reading a geran from a PDF or photo never stores the file and never extracts the owner's name or identity number. If the reader is unavailable, the user types the fields.

## Try it

Houseje is in development and not deployed yet. See [`VERSIONS.md`](./VERSIONS.md). Interested in an early look? Reach out via the contact on this GitHub profile.

## Architecture

See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for how the system is put together: one Next.js app, a pure design engine, Postgres, and local AI command-line tools.

## What this repository is

This is the **public** half of Houseje: the architecture overview and version table. The application code lives in a private repository. This repo contains:

- No credentials, internal addresses, personal data or source code.
- Only architecture docs and a version table.

_Screenshots are not published yet._
