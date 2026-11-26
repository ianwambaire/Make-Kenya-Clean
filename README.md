[Visit Make Kenya Clean](https://make-kenya-clean.pages.dev/)

# Make Kenya Clean

Community-powered water and sanitation intelligence for Kenya.

Make Kenya Clean helps citizens report water leaks, blocked drains, sewage overflows, unsafe water, flooding, and waste problems. It brings reports onto a shared map and gives community champions, response organizations, and administrators a coordinated path from verification to resolution.

Originally built for a hackathon, the project is evolving into an UrbanPulse-ready platform combining citizen reports, operational intelligence, and sensor alerts. It is an actively developed prototype.

## Features

- **Public reporting:** Report an issue without an account, attach an optional photo, and select a location using GPS or a map. Reverse geocoding suggests a place name that you can edit.
- **Tracking:** Follow progress with a tracking code, copy it after submission, and recover the most recent code on the same browser.
- **Community map:** Filter reports by issue, status, risk, and date. Explore hotspots and a priority response queue.
- **Maji Risk Index:** A system-calculated score from 0 to 100, based on issue type, citizen-selected urgency, sensitive surroundings, and photo evidence. Levels range from Low to Critical.
- **Response coordination:** Verify reports, assign organizations, record actions, review private resolution evidence, and collect community confirmation or disputes.
- **Urban intelligence:** Admin metrics, charts, organization performance, hotspot analysis, and privacy-safe CSV exports.
- **Sensor alerts:** Separate simulated examples from live readings, with authenticated ESP32 ingestion and admin-controlled conversion of eligible alerts into reports when the sensor backend is configured.

Smart report suggestions use optional, local keyword rules. Descriptions are not sent to an external AI service.

## How It Works

```text
Reported -> Verified -> Assigned -> In Progress
-> Resolution Submitted -> Resolved -> Community Confirmed
```

Citizens submit and track reports. Maji Champions verify them. Admins assign response organizations and review resolutions. Organizations record their work and submit evidence. Community feedback is reviewed before it changes a report's status; an approved dispute can return a case to In Progress.

Priority levels guide attention; they do not guarantee a response time.

## Access and Privacy

Public reporting, tracking, and mapping require no account. Staff access is role-based:

| Role | Main Responsibilities |
| --- | --- |
| Maji Champion | Verify reports |
| Organization | Manage assigned cases and submit resolution evidence |
| Admin | Coordinate responses, review evidence, manage staff access and organizations, and view intelligence |

Reporter contact details and private resolution evidence are excluded from public report views. Supabase Row Level Security and restricted backend operations enforce access. Only the latest tracking code is remembered locally, without contact details.

Physical devices use their own tokens. Privileged Supabase credentials belong only in server-side functions, never in browser code or firmware.

## Tech Stack

React 19, React Router, Vite 8, Supabase (PostgreSQL, Auth, Storage, and Edge Functions), Leaflet, OpenStreetMap, Nominatim, Recharts, Lucide, ESLint, and Playwright.

## Run Locally

You need Node.js compatible with Vite 8, npm, and a configured Supabase project.

```bash
git clone https://github.com/ianwambaire/Make-Kenya-Clean.git
cd Make-Kenya-Clean
npm ci
```

Create a local `.env` file:

```dotenv
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

Use the public anon key, never a service-role key. The `.env` file is ignored by Git.

The frontend expects the database objects in `supabase/migrations/`, storage buckets, and the relevant Edge Functions. Review the migrations and configure your own Supabase project before testing backend workflows. Reconcile migration history before applying changes to an existing database.

```bash
npm run dev
```

Open the local URL printed by Vite. Browser geolocation requires HTTPS or a trusted localhost context; map selection is available if location access fails.

## Checks

```bash
npm run lint
npm run build
npx playwright install chromium
npm run test:e2e
```

The full E2E suite includes backend-dependent tests and optional authenticated tests. To run the usability tests with mocked Supabase and geocoding responses:

```bash
npx playwright test tests/e2e/round-one.spec.js
```

## Repository Guide

- `src/components/` and `src/pages/`: shared interface components and application pages.
- `src/services/`, `src/constants/`, and `src/utils/`: API requests, categories, risk explanations, and helpers.
- `supabase/migrations/` and `supabase/functions/`: database policies, workflows, and Edge Functions.
- `tests/e2e/`: Playwright coverage.
- `supabase/seed/`: optional Nairobi demo data and cleanup scripts. Read the [demo data instructions](supabase/seed/README.md) before running them.
