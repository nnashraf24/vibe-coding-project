# Living PRD

> Module 4 · Production Specs. Refactor for readability; extract a living PRD that stays true as the build evolves.

## Problem

_What user problem does this solve? Tie to the validated hypothesis._

Users can find numbers but struggle to identify the insight and decision. The supplied research context describes a 60% bounce rate (sessions under 15 seconds with no interaction), six clicks to the most-requested metric, and 74% of users exporting to spreadsheets to analyze. These are user-provided research baselines, not independently verified measurements or live readings from this app. Their sample size, collection dates, and methodology remain unknown.

## Users & jobs

- **Primary user:** A marketing manager opening the dashboard for one actionable answer. Growth analysts, product leads, and PMMs are also intended users; the primary-user choice is a proposed focus, not a validated segment ranking.
- **Job to be done:** Primary job: When checking performance, quickly determine whether the relevant metric is on track, understand a plausible explanation, and choose a next action without reconstructing the analysis in a spreadsheet.  Secondary job: Find a specific number in under 15 seconds without additional interpretation getting in the way.  The role selector supports Marketing manager, Growth analyst, Product lead, PMM, and All roles. Current ownership mappings are illustrative. They reorder metrics; they do not authenticate users, hide information, or grant permissions. No company size or industry restriction is established by the brief.

## Scope

- **In:** Scope (in / out)
In — functioning prototype interactions using static data

Dashboard (/): Today/With interpretation comparison, role prioritization, status summary, metric cards and side panel, simulated loading/empty/error states.
Metric detail (/metric/$id): six-month trend, target, suggested investigation, next step, example owner, and source disclosure; unknown IDs have a not-found state.
Decisions (/decisions): off-track and at-risk metrics with next steps, owners, and To review/In progress/Resolved controls.
Changes (/changes): month-on-month classifications, attention-first ordering, and links to metric detail. This is not a chronological audit log.
Research brief (/brief): supplied evidence, quotes, hypothesis, success criteria, and kill switch.
Test runner (/test): timed quick checks and decision task, export/analyst-intent question, and aggregate scorecard.
- **Out (explicitly):** Out — not implemented and not authorized by this document alone

Live analytics ingestion, scheduled refreshes, warehouse connections, and production telemetry.
Sign-in, multi-company isolation, permission enforcement, and real employee assignment.
Persistent shared decision tracking, audit history, notifications, and task-tool integrations.
Automated causal inference or verified root-cause recommendations.
Actual data export, arbitrary date ranges, custom chart creation, or dashboard editing.
A customer-facing PRD page or navigation link. This document remains separate from the app.
Production work should be scoped and approved separately; the requirements below identify gaps without claiming they are already delivered.

## Requirements

| # | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| 1 | R1 — Interpret each key metric | Priority P0 | The five interpreted metrics expose value, comparison, target, text-and-color status, takeaway, likely explanation, and next step through the card and its detail view. Causes are presented as investigations rather than established facts. Current: implemented with example context; disclosure consistency needs review. |
| 2 | R2 — Prioritize without hiding context | Priority P0 | All roles ranks off-track, at-risk, then on-track. Selecting a role puts owned metrics before others, with status ordering within each group. All five metrics remain visible. Current: implemented. |
| 3 | R3 — Preserve role and view selection | Priority P1 | All roles and the four named roles are available. Role/view selection survives reload through URL state and is retained when switching views or retrying. Selection is never described as access control. Current: implemented. |
| 4 | R4 — Provide metric evidence and detail | Priority P0 | Each core metric opens a detail view with a six-month trend, target, source disclosure, investigation, owner, and next step. Unknown IDs show a not-found response. Example targets, trends, causes, and owners must not appear verified. Current: implemented prototype; provenance is static. |
| 5 | R5 — Support a focused action queue | Priority P1 | Only off-track/at-risk metrics enter Decisions. Each supports To review, In progress, and Resolved, with counts updating immediately. Changes persist during client-side navigation but not a full reload; this limitation is documented. Current: implemented in memory only. |
| 6 | R6 — Explain changes accurately | Priority P1 | Changes uses the final two trend points and target direction to classify Fell behind target, Got worse, Reached target, Improved, or No change, in that attention-first order. Every item links to its metric. Current: implemented against illustrative arrays. |
| 7 | R7 — Distinguish unavailable data from healthy data | Priority P0 | Dashboard loading displays shaped skeletons; empty shows “No activity yet” and tracking guidance; error shows “Connection lost” and a Refresh dashboard action. Empty/error states do not present sample values as real readings. Current: simulated URL states and a 900 ms retry, not live fetch handling. |
| 8 | R8 — Measure the hypothesis | Priority P0 | Each completed tester contributes decision accuracy/time, both quick-check accuracy/time values, and export/analyst intent. After five testers, score thresholds follow the Problem section. Current: implemented; the aggregate quick-time gate does not use recorded quick-answer correctness. |
| 9 | R9 — Establish a credible comparison | Priority P0 | Before claiming interpretation caused improvement, compare equivalent metrics/content, counterbalance task order, and agree how accuracy and timing are scored. Archive actual tester results and methodology separately from scripted checks. Current: unresolved study-design gap; no validated outcome recorded. |
| 10 | R10 — Make the prototype usable across devices | Priority P1 | Core navigation, role selection, detail opening, and review controls are keyboard usable; status is not conveyed by color alone; supported phone and desktop layouts avoid clipped actions. Current: intended acceptance criteria; this document change does not re-test the UI. |
| 11 | R11 — Replace static data safely when production is approved | Priority P2 | Define source, freshness, period, units, calculation, and owner for each metric; approve targets and status thresholds; test real loading/empty/error paths; persist authorized changes with correct access controls. Current: not implemented. |

## Data & events

_What gets stored, what gets tracked._

Data & events
Current data and storage

Metric definitions are static entries in src/lib/metrics.ts: ID, name, definition, formatted value, research flag, example owner, whether lower is better, comparison text/tone, last period, target text/value, explicit status, takeaway, cause, next step, trend points, and test answer options. Status is supplied per metric, not calculated by a general at-risk threshold algorithm. Target comparison logic separately classifies changes.

Data or behavior	Actual status
60%, six clicks, 74%, and three quotes	Supplied research context embedded in code. Not independently verified or connected to an analytics source.
Time to answer: 22s; weekly active viewers: 1,240	Illustrative metrics, not observed company performance.
Seven additional Today charts	Illustrative values and trends used for the baseline screen.
Targets, comparisons, July–December trends, statuses, causes, actions, owners	Hand-authored prototype content, not live calculations, validated explanations, or approved company assignments.
Role/view/selected metric/state	Dashboard URL search state: role, version, metric, state. Invalid role/state values fall back to default behavior.
Decision review statuses	Browser memory for the current visit; default To review. No shared persistence or history.
Tester results	Browser localStorage at dashboard-nobody-reads:test-results; can be cleared in the test runner. Storage failure falls back to visit-only results. No central collection or cross-device sharing.
Loading, missing data, connection failure, retry	Simulated presentation states. No live analytics fetch or real connection recovery.
A tester result records decisionMetric, statusCorrect, actionCorrect, decisionSeconds, quickTodaySeconds, quickTodayCorrect, quickInterpretedSeconds, quickInterpretedCorrect, and wouldExport. The clock stops when the tester presses “I have my answer,” before answer choices are submitted. Exporting and asking an analyst both produce wouldExport: true; they are not separate stored categories. No participant identity or timestamp is recorded in this object.

Proposed production events — not implemented

Event	Trigger and minimum properties	Measurement limitation
dashboard_viewed	Once per view; session ID, version, selected role, timestamp	Requires an agreed session definition and privacy/retention policy.
role_selected	Role selection; prior/new role, version	Measures prioritization use, not permissions.
metric_opened	Open side panel/full page; metric ID, entry point, version, role	Opening a metric does not demonstrate a correct decision.
decision_status_changed	Review change; metric ID, previous/new status, timestamp	Production should record confirmed saves, not clicks that fail.
dashboard_data_state	Real fetch-state transition; state, duration, safe error category	Should distinguish slow service, failure, and genuinely absent activity.
test_completed	Completed study; study/tester pseudonymous IDs, assigned task metrics/order, accuracy, times, export/analyst intent	Requires agreed consent, retention, storage, and comparable study design.
Do not infer confident decisions from time to first click. Actual export measurement requires a real export capability or instrumentation in the existing product; this prototype has neither. No external event destination is selected or connected by this PRD.

Implementation references

Screens: src/routes/index.tsx, decisions.tsx, changes.tsx, metric.$id.tsx, brief.tsx, test.tsx.
Shared metric presentation: src/components/metric-board.tsx.
Metrics and ranking: src/lib/metrics.ts; action/change classification: src/lib/decisions.ts.
Review state: src/hooks/use-review-statuses.ts; scoring: src/lib/hypothesis-test.ts.
Existing rule tests: src/test/dashboard-roles.test.ts, decisions.test.ts, hypothesis-test.test.ts.

## Open questions

Open questions
What are the source, dates, sample sizes, and collection methods behind the three research baselines and quotes?
Who owns product approval, technical delivery, and this living specification? Is marketing manager the right primary segment?
How should the comparison isolate interpretation from fewer charts, ranking, role prioritization, task difficulty, and learning effects?
Should every quick check meet the time threshold, or is median time sufficient? Must quick-check answers be correct to pass? Should the timer include answer submission?
How will real five-person results be stored, reviewed, and referenced before marking the hypothesis validated? What follow-up sample is required?
Which live source supplies each metric, how fresh must it be, and who approves units, periods, targets, and at-risk thresholds?
Who authors and verifies likely causes and next steps? What evidence should users see when an explanation is uncertain?
Are role ownership mappings correct, and is future role selection personalization only or linked to actual access permissions?
Should decision statuses persist across people and devices? Does Resolved mean work completed, metric recovered, or review closed?
What constitutes no activity versus tracking not configured, and what recovery action is appropriate for each real failure?
Which privacy, retention, and access rules apply to production telemetry and usability-study records?
Changes to these answers should update the relevant requirement and acceptance criteria, not silently turn illustrative content into production truth.
