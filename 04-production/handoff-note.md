# Engineering Handoff Note

> Module 4 · Production Specs. Open the black box, make the build legible to an engineer.

## What this is

_One paragraph an engineer can read in 60 seconds._

A clickable prototype that tests one hypothesis: adding interpretation to every key metric (change vs last period, target, status and likely cause) turns bounces into confident decisions without slowing quick checks. It has six screens — Dashboard (Today vs With interpretation), Metric detail, Decisions, Changes, Why this test, and Run a test (a timed 15-second study with a scorecard and kill switch). Metrics are stored in a hosted PostgreSQL database and read by every screen; sign-in exists; review statuses and tester results save per account. The metric values are sample figures, not a live analytics feed, and the hypothesis has not been validated with real users yet.

## Architecture (plain language)

- **Frontend:** TanStack Start (React 19, TanStack Router, server-rendered), TypeScript strict, Tailwind CSS v4, shadcn components, TanStack Query. Code is grouped by PRD screen in src/features/<screen>/: dashboard, metric-detail, decisions, changes, research-brief, test-runner, plus shared metrics and auth. Each display component is named after its screen. Data and rules live in *.data.ts files with no markup; display lives in .tsx files. Route files in src/routes/ hold only URL config, page metadata and loaders. Dashboard state (version, role, selected metric, preview state) lives in the URL, so views are shareable.
- **Backend / data:** Lovable Cloud: managed PostgreSQL with row-level security, plus sign-in with Google or a Lovable account. No separate Supabase account is used. File storage is available but unused (no buckets). metrics — 5 rows of sample dashboard data (Bounce rate 60%, Clicks to top metric 6, Export to spreadsheet 74%, Time to answer 22s, Weekly active viewers 1,240). Readable by everyone, writable by no one through the app. decision_reviews — one review status per metric per person. Each account reads and changes only its own rows. Empty until someone signs in and sets one. test_results — one row per tester run. Each account reads, adds and deletes only its own rows. Empty until a test is run. Metrics are read on the server (src/lib/metrics.functions.ts) and mapped in one place (toMetric in src/features/metrics/metrics.data.ts). The two private tables are read and written from the browser under the row-level rules. Schema history: drizzle/migrations/.
- **Key flows:** Read the dashboard: route loader → server reads metrics → Dashboard ranks by status (and by role if chosen) → card → side panel → full Metric detail page.
Loading, empty and failure: a failed read shows "Connection lost" with a refresh; an empty table shows "No activity yet"; refresh shows a skeleton while re-reading.
Decide: Decisions lists off-track and at-risk metrics; a signed-in person sets To review / In progress / Resolved, saved to their account.
Run a test: sign in → three timed tasks → export question → result saved → scorecard gives the verdict after five testers (proven / not yet / pivot).

## What's solid vs. what's duct tape

| Area | State | Notes |
|---|---|---|
| Feature-grouped structure with data separated from display; file names say what each file does. Every screen reads metrics from the database; no metric list remains in app code. Row-level security: signed-out visitors cannot read or write reviews or results; accounts are isolated from each other. Scoring, ranking, change and row-mapping rules are covered by 21 automated tests. Loading, empty, error and not-found states exist on every data screen. | solid | _____ |
| Metric values are seeded sample rows. Only 60%, 6 clicks and 74% come from user research; targets, trends, causes, next steps and owners are invented. Nothing writes to metrics: no analytics pipeline, no admin screen. Status is stored per row, not calculated. The seven extra charts on the Today view, the research quotes and the brief content are still in code. Saving while signed in has not been exercised end to end; only signed-out behaviour and the access rules were checked. Reviews and results are personal, not shared, because "the team" was never defined. A study must be recorded from one account. The Dashboard's "preview a state" switcher is a prototype aid and should be removed for production. Roles in the dropdown only reorder metrics; they are not permissions. | rough | _____ |

## Risks & assumptions for the team

The study design is confounded: Today shows twelve bare charts, the new version shows five ranked metrics, and tasks use different metrics in a fixed order. A pass cannot yet be attributed to interpretation alone.
No real tester results exist; the hypothesis is unvalidated.
"Likely cause" is a hypothesis to investigate, not a finding. Presenting it as fact would damage trust.
Any Google or Lovable account can sign in. Restricting access to a real team is an open decision.
Assumes a source of real metric values and targets will be identified; the owner of that data is unknown.
The server runs on Cloudflare Workers, so Node-only packages will fail after publishing even if they work locally.
One database serves both preview and the published app; there is no separate test environment.

## How to run it

```
In Lovable: open the project; the preview runs automatically. Publish to share a public link.
Locally: bun install, then bun run dev (http://localhost:8080(opens in a new tab)). Needs SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY and their VITE_-prefixed twins in .env; Lovable Cloud supplies these.
Tests: bun run test. Production build: bun run build.
Schema changes go through Lovable's migration tool, not hand-edited migration files.
```
