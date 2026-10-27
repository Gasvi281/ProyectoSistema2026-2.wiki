# Sprint 7

**13 – 27 October 2026**

## Sprint Goal

> **No lead goes unattended, for real: at-risk leads stand out on the board and reach their agent, reminders ping on time, and admins see who is falling behind.**

**Where the goal comes from:** it was proposed at the Sprint 6 review (13 October) as the Sprint 6 goal, this time to be delivered as working pieces. Planned scope: HU-10, HU-11, HU-13 and a new HT-08 (the notifier MVP), 21 points.

**This was the last sprint of the project.** Across all seven sprints, 18 of 22 stories and 105 of 131 points are Done on the board: E1, E2, E4 and E6 complete; E3 13/21; E5 21/39.

**Outcome:** 18 of the 21 planned points are done: HU-10, HT-08 (built as an in-app inbox instead of an external notifier) and HU-13, which was redefined during the sprint as the admin's report of notifications about visits and assigned leads. Only HU-11 is left; it waits on `GET /tasks`. The team also added and finished the insights assistant (HU-18, 13 points) and agent login (HU-16, 5 points). Points closed in the sprint: 44 of 52.

---

## All seven sprints

| Sprint | Focus | Delivered | Story points |
|---|---|---|---|
| [Sprint 1](Sprint-1) | Problem and way of working | Product Goal, 5 success metrics, 20 stories with ACs, Definition of Done | — |
| [Sprint 2](Sprint-2) | A backend that proves the metrics | Data model, synthetic data and API (HT-01 to HT-03); HU-01 contact from the listing; HU-21 conversational search | 13 |
| [Sprint 3](Sprint-3) | The response-time loop | HU-03 agent notified within a minute; the booking stories were built here and closed in Sprint 4 | 3 |
| [Sprint 4](Sprint-4) | Booking in the app and on Telegram | HU-02 booking, HU-04 reminders, HU-05 availability, HU-07 history, HU-14 agent survey | 26 |
| Sprint 5 | Lead management and the funnel | HU-06 board, HU-08 reassignment, HU-09 lost reason, HU-15 client feedback, HU-17 funnel dashboard, HU-22 booking through the assistant | 32 |
| [Sprint 6](Sprint-6) | **Design sprint** | One bot per agency, templates moved to the bots, the notifier, the API gap audit (HT-04 to HT-07, 16 points of technical stories) | 0 (16 HT) |
| Sprint 7 | **Building that design** | HU-10 at-risk alert, HU-13 notifications report, HU-16 login, HU-18 insights assistant; inbox, invites, bot logins (HT-08 to HT-10, 13 HT points) | 31 |
| **Total** | | 18 of 22 stories done, plus 10 technical stories | **105 of 131** |

Story points are counted by the date each story closed on the board; technical-story (HT) points are not part of the 131. Sprint 6 decided where alerts and client messages live, and Sprint 7 built it, with the notifier becoming an in-app inbox.

---

## The goal versus what we did

| The goal said | What we actually did |
|---|---|
| At-risk leads stand out on the board | **Done (HU-10).** At-risk cards are red on the board, and a banner in the header counts the at-risk leads. The threshold (24 h by default) is saved per browser, not per agency. |
| …and reach their agent | **Changed.** Instead of the Telegram notifier, the CRM now has an in-app inbox (HT-08). Today it covers leads and visits that the bot or an admin hands an agent. At-risk alerts don't reach the inbox yet. |
| Reminders ping on time | **Partial (HU-11).** On the lead, you can create a reminder, snooze it or complete it. The header bell for due reminders runs on a mock until `GET /tasks` exists. |
| Admins see who is falling behind | **Done (HU-13).** `/avisos` lists every notice about visits and assigned leads, filterable by agent, type and date (`GET /notifications`). `/riesgo` also groups at-risk leads by agent, with CSV/PDF export, computed in the browser and capped at 500 leads. Admins can also ask the insights assistant (HU-18). |

---

## Scope

### Planned at sprint planning — 21 points

| # | Item | Issue | Points | Board | Where it stands |
|---|---|---|---|---|---|
| HU-10 | Alert for unanswered leads | [#8](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/8) | 5 | Done | AC1: the threshold can be changed but is saved per browser until there is an agency-settings store. AC2: the alert is on screen; there is no push (the push was optional). AC3: red card on the board. Closed on 20 Oct. |
| HU-11 | Manual follow-up reminder | [#11](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/11) | 3 | To do | AC1 and AC3 done in the lead's follow-up panel. AC2 is partial: the agency-wide bell needs `GET /tasks` (frontend blocker 9). |
| HU-13 | Notifications report of visits and assigned leads (redefined) | [#16](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/16) | 8 | Done | Redefined on the board on 27 Oct, from the at-risk report to a report of agents' notifications. Built as the admin monitor `/avisos` over the inbox (HT-08, `GET /notifications`), filterable by agent and date. The at-risk report by agent (`/riesgo`) was built too and stays in the app. |
| HT-08 | Notifier MVP → **in-app inbox** | [homelitics-crm#30](https://github.com/Luisrrodriguezg/homelitics-crm/issues/30) | 5 | Done | Built as an inbox inside the CRM instead of an external notifier (see Decisions). It also closes HU-08 AC2, which was cut in Sprint 5. |

### Added during the sprint

| # | Item | Issue | Points | Board | Where it stands |
|---|---|---|---|---|---|
| HU-18 | Insights assistant for the agency administrator | [#19](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/19) | 13 | Done | A separate read-only service (`apps/insights`, LangGraph + Gemini) with 8 tools over the analytics endpoints. Only an active TEAM_ADMIN gets in, and the check runs before any AI call. Every answer lists its sources. The web panel's floating assistant is merged. **Deployed** on Render at `https://insights-agent.onrender.com` (manual deploys, CORS open to the Amplify site), but its code is **not yet on `main`** (bot repo [PR #53](https://github.com/Gasvi281/ProyectoSistema2026-2/pull/53) is open). |
| HU-16 | Agent login to the panel | [#20](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/20) | 5 | Done | Web app: `/entrar`, a cookie session, role-based UI and a mock mode (homelitics-front PR #6). Backend: invite-only sign-up (HT-09) and real Supabase logins for the demo agency. |
| HU-12 | Message templates by funnel stage | [#13](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/13) | 5 | To do | Templates by stage with variables, kept in this browser only. "Send" is copy plus "Ya lo envié". Real one-click sending belongs to the agency bots (D3, D7). `{client_name}` needs blocker 12. |
| HT-09 | Invite-only sign-up and the actor on every event | [homelitics-crm#31](https://github.com/Luisrrodriguezg/homelitics-crm/issues/31) | 5 | Done | Migrations 012 and 013, PR #26. |
| HT-10 | One AI-agent login per agency, and the demo agency | [homelitics-crm#32](https://github.com/Luisrrodriguezg/homelitics-crm/issues/32) | 3 | Done | `ai-ramirez-plc` exists; Ramírez PLC Realty is the demo tenant (`docs/DEMO_AGENCY.md`). PR #27. |

HT points were estimated at this review.

---

## What shipped, by date

| Date | Repo | What |
|---|---|---|
| 27 Oct | wiki | HU-18 refined, HU-16 replaced by agent login, Product Goal reframed, points aligned with the board |
| 27 Oct | bot | Gemini check script, README rewritten in English (`dev`) |
| 26 Oct | front | Insights panel for TEAM_ADMIN (PR #9), Amplify deploy config (PR #8), notifications centre, admin monitor and toast, tested against the live API (PR #7) |
| 26 Oct | bot | Insights agent: north star, funnel, open leads, agents, response times, lost reasons, listing performance, demand by segment, with Langfuse tracing (`dev`, PR #53) |
| 25 Oct | crm | In-app inbox, migration 014 (PRs #28, #29); one AI login per agency (PR #27) |
| 25 Oct | front | Agent login HU-16 (PR #6); visual system "B + C" on every screen (PR #5) |
| 22 Oct | crm | Invite-only sign-up and the event actor, migrations 012 and 013 (PR #26) |
| 13 – 20 Oct | front | E3 screens: at-risk board and banner, at-risk report by agent, reminders, templates (tasks 2.13 to 2.27) |

---

## Decisions

| # | Decision | Status |
|---|---|---|
| D4 / D6 | Agent notifications live in an **in-app inbox inside the CRM**: polled every 60 s, with no email and no Realtime (DECISIONS §23). An external push channel stays open for later. | Decided, replaces the notifier MVP |
| D8 | Only the bot and admins trigger a notification. Nobody is told about their own action. | Decided |
| D9 | Sign-up is by invite only. Login stays on Supabase Auth; Cognito and Keycloak were dropped (DECISIONS §21). | Decided |
| D10 | One bot login per agency: the API enforces D1, so it no longer depends on the bot's config. | Decided |
| D11 | Ramírez PLC Realty is the demo tenant. | Decided |
| D12 | HU-16 becomes agent login, and HU-18 becomes the insights assistant (same numbers; points aligned with the board). | Decided |
| D7 | Bots may write to clients first. | **Still to discuss** |

---

## Definition of Done: what does not pass yet

- **DoD 1, review by a teammate:** none of the 9 pull requests merged this sprint (4 in homelitics-crm, 5 in homelitics-front; the bot repo merged none) has a review from someone other than its author.
- **HU-18 is marked Done and deployed, but its code is not merged to `main`.** We propose keeping it in QA until PR #53 merges, so the deployed code is the reviewed code.

---

## Future work

This was the last sprint, so nothing carries over to a Sprint 8. This is what we would do next, in order.

**Backend (homelitics-crm)**
- `GET /tasks?status=&due_before=&agent_id=` and a `source` field on tasks: completes HU-11 AC2 (blockers 9 and 11).
- `GET /analytics/at-risk-by-agent` with `last_response_at`: removes the 500-lead cap on `/riesgo` (blockers 10 and 15).
- `client_name` on `GET /leads/{id}` for the templates (blocker 12).
- An agency-settings store for the HU-10 threshold and the HU-12 templates (blocker 8). It is now migration 015, because 012 went to invites.
- Inbox messages for "lead at risk" and "reminder due", so that HU-10 and HU-11 alerts reach the agent.

**Web app (homelitics-front)**
- HU-18: point the Amplify build at `https://insights-agent.onrender.com` and test the panel with a real TEAM_ADMIN.
- A hydration error in the at-risk badge on `/tablero`.

**Bot (ProyectoSistema2026-2)**
- Merge PR #53, so the deployed insights service runs reviewed code from `main`.
- Enforce the booking step order in code (today the model decides it).
- Switch the Telegram bot to `ai-ramirez-plc`, then deactivate the shared `ai-agent`.

**Setup steps:** turn off "Allow new users to sign up" in Supabase Auth.

**Decisions still open:** D7 (may the bot write to a client first), an alert channel outside the app, and masking personal data in Langfuse with a privacy notice under Law 1581 of 2012.

**Product next:** send the post-visit survey to the client (HU-15), a weekly email summary (HU-19), per-agency bot settings with a "Try it" preview, and the bot's response time next to the human one (D5).

**Selling it as a platform:** one deployment already serves 6 agencies, isolated per query, with invite onboarding, enforced roles and one AI login per agency. Integrations that work today: the REST API with OpenAPI and scoped service accounts, Telegram, calendar import and `.ics` feed, the event outbox (11 event types with their actor), CSV/PDF export and Langfuse traces. Before selling: self-service agency sign-up (a manual step today), per-agency settings and an always-on host.

**Backlog cleanup to agree:** issues #32 to #37 in the bot repo are open Spanish duplicates of the closed #42 to #47. Issue #17 (the old HU-16) is still open, although the story was replaced.

---

## Architecture

The architecture after this sprint, with the new login, inbox and insights flows: [Architecture](Architecture).
