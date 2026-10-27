# Sprint 7

**13 – 27 October 2026**

## Sprint Goal

> **No lead goes unattended, for real: at-risk leads stand out on the board and reach their agent, reminders ping on time, and admins see who is falling behind.**

**Where the goal comes from:** it was proposed at the Sprint 6 review (13 October) as the Sprint 6 goal, this time to be delivered as working pieces. Planned scope: HU-10, HU-11, HU-13 and a new HT-08 (the notifier MVP), 21 points.

**This was the last sprint of the project.** Across all seven sprints, 16 of 22 stories and 92 of 131 points are Done on the board: E1, E2 and E6 complete; E3 5/21; E4 8/13; E5 21/39.

**Outcome:** the web app now has a screen for every E3 story, but only HU-10 closed. HU-11 and HU-13 wait on backend endpoints. Instead of an external notifier, the backend built an in-app inbox. The team also added and finished the insights assistant (HU-18, 13 points), and built agent login (HU-16), which is in QA. Points closed on the board: 18 (HU-10, HU-18), plus 13 in three backend technical stories.

---

## The goal versus what we did

| The goal said | What we actually did |
|---|---|
| At-risk leads stand out on the board | **Done (HU-10).** At-risk cards are red on the board, and a banner in the header counts the at-risk leads. The threshold (24 h by default) is saved per browser, not per agency. |
| …and reach their agent | **Changed.** Instead of the Telegram notifier, the CRM now has an in-app inbox (HT-08). Today it covers leads and visits that the bot or an admin hands an agent. At-risk alerts don't reach the inbox yet. |
| Reminders ping on time | **Partial (HU-11).** On the lead, you can create a reminder, snooze it or complete it. The header bell for due reminders runs on a mock until `GET /tasks` exists. |
| Admins see who is falling behind | **Built in the web app (HU-13).** `/riesgo` groups at-risk leads by agent, with date and property filters and CSV/PDF export. It is computed in the browser and capped at 500 leads, because `GET /analytics/at-risk-by-agent` is not built. Admins can now also ask the insights assistant (HU-18). |

---

## Scope

### Planned at sprint planning — 21 points

| # | Item | Issue | Points | Board | Where it stands |
|---|---|---|---|---|---|
| HU-10 | Alert for unanswered leads | [#8](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/8) | 5 | Done | AC1: the threshold can be changed but is saved per browser until there is an agency-settings store. AC2: the alert is on screen; there is no push (the push was optional). AC3: red card on the board. Closed on 20 Oct. |
| HU-11 | Manual follow-up reminder | [#11](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/11) | 3 | In progress | AC1 and AC3 done in the lead's follow-up panel. AC2 is partial: the agency-wide bell needs `GET /tasks` (frontend blocker 9). |
| HU-13 | At-risk leads report by agent | [#16](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/16) | 8 | In progress | AC1 to AC3 are met in the browser. Until `GET /analytics/at-risk-by-agent` exists, the report reads at most 500 leads and counts "days without response" from `created_at` (blockers 10 and 15). **Proposed: move to QA.** |
| HT-08 | Notifier MVP → **in-app inbox** | [homelitics-crm#30](https://github.com/Luisrrodriguezg/homelitics-crm/issues/30) | 5 | Done | Built as an inbox inside the CRM instead of an external notifier (see Decisions). It also closes HU-08 AC2, which was cut in Sprint 5. |

### Added during the sprint

| # | Item | Issue | Points | Board | Where it stands |
|---|---|---|---|---|---|
| HU-18 | Insights assistant for the agency administrator | [#19](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/19) | 13 | Done | A separate read-only service (`apps/insights`, LangGraph + Gemini) with 8 tools over the analytics endpoints. Only an active TEAM_ADMIN gets in, and the check runs before any AI call. Every answer lists its sources. The web panel's floating assistant is merged. **Deployed** on Render at `https://insights-agent.onrender.com` (manual deploys, CORS open to the Amplify site), but its code is **not yet on `main`** (bot repo [PR #53](https://github.com/Gasvi281/ProyectoSistema2026-2/pull/53) is open). |
| HU-16 | Agent login to the panel | [#20](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/20) | 5 | QA | Web app: `/entrar`, a cookie session, role-based UI and a mock mode (homelitics-front PR #6). Backend: invite-only sign-up (HT-09) and real Supabase logins for the demo agency. Test cases 1 to 11 of `docs/PRUEBAS_HU23.md` are still to run. |
| HU-12 | Message templates by funnel stage | [#13](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/13) | 5 | In progress | Templates by stage with variables, kept in this browser only. "Send" is copy plus "Ya lo envié". Real one-click sending belongs to the agency bots (D3, D7). `{client_name}` needs blocker 12. |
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
- **HU-16:** the end-to-end test cases with real accounts are still open (QA on the board, as it should be).

---

## Future work

This was the last sprint, so nothing carries over to a Sprint 8. This is what we would do next, in order.

**Backend (homelitics-crm)**
- `GET /tasks?status=&due_before=&agent_id=` and a `source` field on tasks: completes HU-11 AC2 (blockers 9 and 11).
- `GET /analytics/at-risk-by-agent` with `last_response_at`: removes the 500-lead cap in HU-13 (blockers 10 and 15).
- `client_name` on `GET /leads/{id}` for the templates (blocker 12).
- An agency-settings store for the HU-10 threshold and the HU-12 templates (blocker 8). It is now migration 015, because 012 went to invites.
- Inbox messages for "lead at risk" and "reminder due", so that HU-10 and HU-11 alerts reach the agent.

**Web app (homelitics-front)**
- HU-16 test cases 1 to 11 with real accounts.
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
