# Full-Stack: Data, Access Rules, Edge Cases, Deploy

> Module 5 · Full-Stack. Add data schemas, access rules, and edge cases; stress-test and deploy.

## Deployed link

_The working, shareable link that survives real users._

_____

## Data schema

| Entity | Key fields | Notes |
|---|---|---|
| invites (98 sample rows): id, sender_email, recipient_email, status (pending / accepted / declined / expired), timestamp | _____ | _____ |
| Helper function invite_monthly_counts(): returns 6 months of UTC counts (month, sent, accepted, pending, declined, expired) using the caller's own access rules. | _____ | _____ |

## Access rules

_Who can see / do what? Where are the auth boundaries?_

teams (1 row): id, name
profiles (1 row): id, full_name, email, team_id (optional), job_role (optional), created_at
user_roles (2 rows): user_id, role (admin / editor / viewer)

## Edge cases hardened

| Case | Before | After |
|---|---|---|
| Empty / first-run state | Signed out on Dashboard: Shows a "Sign in to see invite metrics" panel instead of numbers; invite_monthly_counts() is not callable anonymously. | _____ |
| Bad / malicious input | New / teamless account: Even after signing in, profiles.team_id is empty by default, so the Dashboard shows "Waiting for team assignment" until an admin assigns a team or grants admin/editor access. | _____ |
| Failure / offline | Unconfirmed email sign-up: Account creation does not sign the user in; signing in before opening the confirmation link shows a prompt to confirm their email first. | _____ |

## Stress test results

_What you threw at it, and what held / broke._

_____
