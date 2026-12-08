# Houseje

**Design a house from your own land: a concept design and a clear brief to take to an architect.**

Houseje is a web app for home owners in Malaysia. Enter the land facts from the title document (geran tanah) and the legs of the survey plan, pick a brief (storeys, bedrooms, bathrooms, car porch, wet kitchen, style), and Houseje produces a concept design you can edit, compare, price roughly, print and share.

**Who it is for:** home owners who want to arrive at an architect with a clear brief, not a blank page.

**Concept only.** Houseje never produces construction drawings. Every output says that plans need a registered architect (local authority submission), a licensed electrical contractor and a licensed plumber.

## Screenshots

| | |
|---|---|
| ![Projects](assets/screenshots/10-projects.png) | ![New design](assets/screenshots/02-new-project.png) |
| My projects: rename, compare layouts, archive, duplicate, delete | New design: geran upload or typed lot facts, plot size, brief |
| ![Floor plan](assets/screenshots/03-plan.png) | ![Elevations](assets/screenshots/05-drawings.png) |
| Floor plan with three layout options and the brief panel | Drawings: elevations with levels and dimensions |
| ![3D model](assets/screenshots/06-3d.png) | ![Styles](assets/screenshots/07-style.png) |
| Interactive 3D dollhouse with room list | Nine architectural styles with palettes and finishes |
| ![Compare](assets/screenshots/08-compare.png) | ![Report](assets/screenshots/09-report.png) |
| Three layouts side by side with area and estimate | Printable report with plans and a cost estimate |

## Features

**Start a design**
- Upload a geran tanah (PDF or photo) and read the lot facts, or type them. The file is never stored and the owner name and identity number are never read.
- Plot size from the certified survey plan: width, depth and front, rear and side setbacks.
- Brief: storeys, bedrooms, bathrooms, car porch, separate wet kitchen, guest bedrooms, surau (prayer room), living rooms, en-suites, guest bathroom and more rooms.
- Nine styles: modern minimalist, modern tropical, Malay contemporary, industrial loft, Scandinavian, Japandi, black-and-white colonial, Mediterranean, Kampung contemporary.

**Floor plans**
- Three zoned layout options (A, B, C): verandah, wide corridor, en-suite master, stacked wet rooms, rule-based doors and furniture.
- Drag rooms to move them (10 cm snap, undo and redo, arrow-key nudge, "move a room" selector), zoom to house or lot.
- Ground and upper floor views; layers for dimensions, furniture, electrical, plumbing, structure grid and sun and wind.
- Design warnings, for example no drying yard or a bathroom without a turning circle.
- DXF download for CAD, and a handover pack (PDF plus DXF).

**Site**
- Survey plan legs (typed or read from an upload) shape the real lot boundary.
- Locate the lot on satellite imagery: phone location or typed coordinates, drag and rotate the outline, trace existing buildings.
- The house is placed around existing buildings, or attached to one in extension mode with a structural-engineer warning.
- AI site design: driveway, lawn, trees, fence and drains.

**Drawings and 3D**
- Front, rear and side elevations with levels.
- Interactive 3D model on the survey-shaped lot: dollhouse cut-away, room focus, floor plan view, iso view, day and night, ground and upper floor.
- Water and electricity overlays with inspect points, sun study, walk-through, measure tool, video recording.
- Per-room finishes and furniture.

**Review, cost and approvals**
- Layout review from the view of a Malaysian architect: score, good points, issues with fixes.
- Elemental cost estimate in RM by state, finish tier and editable line rates; budget slider showing the biggest house that fits.
- Room, door and window schedule as CSV.
- Approvals checklist for Malaysia.
- Structure grid (concept only; a civil and structural engineer must design the real structure).

**Compare and report**
- Layout options side by side with built-up area, estimate and warnings.
- Printable report with floor plans and summary on A4 or A3.

**Photo renders**
- Realistic images of the house in the chosen style, generated from a 3D view (limited per day).

**Share and history**
- Read-only share link for family or an architect, with optional expiry and password, and a view log.
- Version history with restore; autosave; activity list; archive and duplicate projects.

**Account and safety**
- Email and password sign-up with email verification, password reset, lockout after repeated wrong passwords.
- Devices list, log out everywhere, JSON data export, delete account.
- Rate limits, enforced content security policy, cross-site request protection, health endpoints.

## Tech stack

Next.js 16, React 19, TypeScript 7, Tailwind CSS 4, Three.js, TanStack Query, Postgres, Playwright for end-to-end tests. AI features run through local command-line tools under the owner's own login.

## How it is built

One Next.js application and one Postgres database. A pure design engine (no I/O) turns land and brief into plans, drawings, services layers and costs, and is shared by the editor, the report and the share page. Server actions do the data work; AI routes call local tools with fixed prompts and validated structured output. See [`ARCHITECTURE.md`](./ARCHITECTURE.md).

## Status

In development and not deployed yet. See [`VERSIONS.md`](./VERSIONS.md). Interested in an early look? Reach out via the contact on this GitHub profile.

## What this repository is

The **public** half of Houseje: overview, architecture, version table and screenshots. The application code is in a private repository. No credentials, internal addresses, personal data or source code here. Screenshots use demo data only.
