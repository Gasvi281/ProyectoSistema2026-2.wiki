# Sprint 6

**29 September – 13 October 2026**

## Sprint Goal

> **Ensure no lead goes unattended: automatically alert agents when a lead is at risk, give them fast follow-up tools (reminders and message templates), and give administrators visibility of at-risk leads per agent.**

**Why this scope:** the funnel dashboard built in the previous sprint (HU-17) showed where clients are lost: on the seeded data, only 32.6% of leads ever reach a scheduled visit, so two in three are lost before the first visit. The goal targets the three Product Goal metrics the previous sprint did not move directly: first-response time, the share of leads with a logged follow-up, and leads lost within 48 hours. Epic E3 (Follow-up Automation) maps onto the goal one-to-one: HU-10 is the alert, HU-11 and HU-12 are the follow-up tools, HU-13 is the admin view.

**Outcome:** the sprint became a design sprint. Four design stories (16 points), added during the sprint, are done. None of the 21 planned E3 points closed, and all four E3 stories carry over to Sprint 7.

---

## The goal versus what we did

| The goal said | What we actually did |
|---|---|
| Alert agents automatically when a lead is at risk | **Designed, not built.** We designed the notifier that will send the alerts (HT-06). The at-risk list and the hourly sweep from Sprint 2 still have no screen and reach no one. |
| Give agents fast follow-up tools: reminders and templates | **Designed, half in the API.** Templates moved to the agency bots and 12 are drafted (HT-04, HT-05). Reminders already work in the API, but have no screens. |
| Give admins the at-risk leads per agent | **Specified only.** We listed the report endpoint it needs (HT-07). Nothing is built yet. |

The reason: building E3 meant deciding first where alerts and client messages live. That question took the sprint, and its answers changed the plan (see Decisions).

---

## Scope

### Planned at sprint planning — Epic E3, 21 points

| # | Item | Issue | Points | Where it stands |
|---|---|---|---|---|
| HU-10 | Alert for unanswered leads | [#8](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/8) | 5 | **Partial, carries over.** AC1: `GET /leads/at-risk?hours=` takes any window per request, but the default is a fixed 72h and there is no per-agency setting. AC2: the at-risk list and the hourly sweep exist; no screen in the web app, no push. AC3 (red card on the board): not started. |
| HU-11 | Manual follow-up reminder | [#11](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/11) | 3 | **Partial, carries over.** AC1 (date and note) and AC3 (snooze or complete) already work in the API (`/leads/{id}/tasks`), with no screens. AC2 (notify at the due time) needs the notifier. |
| HU-12 | Message templates by funnel stage | [#13](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/13) | 5 | **Designed, carries over.** Moved to the agency bots by decision D3; 12 templates drafted (HT-05). AC3 (one-click send) waits on D7. |
| HU-13 | At-risk leads report by agent | [#16](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/16) | 8 | **Not started, carries over.** The endpoint it needs is specified (HT-07). |

Points as on the board; the backlog on [Home](Home) lists HU-13 at 5.

### Added during the sprint — design stories, 16 points

| # | Item | Issue | Points | What it delivered |
|---|---|---|---|---|
| HT-04 | Agency bot design | [homelitics-crm#22](https://github.com/Luisrrodriguezg/homelitics-crm/issues/22) | 5 | One bot per agency, configured only by its admin (D1, D2). 24 bot parameters in 7 groups with defaults, 5 fixed guardrails, config stored in the CRM (migration 012, not built), and an admin "Try it" preview chat. |
| HT-05 | HU-12 templates move to the agency bots | [homelitics-crm#23](https://github.com/Luisrrodriguezg/homelitics-crm/issues/23) | 3 | Client messaging and templates belong to the bots (D3). 12 templates drafted in Spanish with their variables; the 3 proactive ones flagged as waiting on D7. |
| HT-06 | Notifier design | [homelitics-crm#24](https://github.com/Luisrrodriguezg/homelitics-crm/issues/24) | 5 | Notifications leave the CRM for a separate notifier that reads it (D4). A cursor feed of events woken by a pg_cron tick; 4 tools and 5 channels compared with a recommendation; 10 notifications catalogued. |
| HT-07 | Background jobs and API gap audit | [homelitics-crm#25](https://github.com/Luisrrodriguezg/homelitics-crm/issues/25) | 3 | Both pg_cron jobs audited, 7 improvements proposed, every missing endpoint listed with who needs it, and the agency re-shape specified for later. |

All four were delivered as the [proposal](https://github.com/Luisrrodriguezg/homelitics-crm/blob/main/docs/PROPOSAL_agency_bots_notifications.md), merged in [PR #21](https://github.com/Luisrrodriguezg/homelitics-crm/pull/21) on 8 October, and as the shared proposal doc the team comments on.

---

## Decisions

| # | Decision | Status |
|---|---|---|
| D1 | One bot per agency, not per agent | Agreed |
| D2 | Only the agency admin sees and edits its bot's config | Agreed |
| D3 | Client messaging and the HU-12 templates belong to the bots | Agreed |
| D4 | Notifications leave the CRM for a separate notifier | Agreed |
| D5 | Add "time to first bot response" next to the human metric (the existing metric is not redefined) | Agreed |
| D6 | Notifier tool and channels | To discuss |
| D7 | Bots may write to clients first (reverses API decision §19, where the bot only replies) | To discuss |

---

## The previous sprint's open items

- **HU-17, PDF export:** done in the web app. The funnel screen exports CSV and PDF; the PDF has not yet been download-tested with real agent names.
- **HU-15, client feedback after a visit:** partly built. The survey screen (`/citas/{id}/encuesta`) and the API storage exist, but nothing sends the survey to the client (AC1); that waits on D6 and D7. The board marks the story Done.
- **HU-08 AC2, notify the reassigned agent:** still cut by decision. The notifier design covers it with a reassignment event, with no migration needed.

---

## Carry-over to Sprint 7

**Can start now, no decision needed**
- HU-10 AC3: a red card for at-risk leads on the board (web app).
- HU-10 AC2, dashboard part: an at-risk list (web app).
- HU-11 AC1 and AC3: reminder screens on the lead, over the API that exists (web app).
- HU-13: an at-risk-by-agent endpoint with CSV (backend) and its table (web app), following the HU-17 pattern.

**Waits on a team decision**
- HU-10 push alert and HU-11 reminder at its due time: D6.
- HU-12 templates in the bot, plus migration 012: D7 and owners.
- HU-15 sending the survey to the client: D6 and D7.
- HU-08 AC2 notice to the reassigned agent: D6.

## Decisions needed before Sprint 7 planning

1. **D6:** which tool runs the notifier, and on which channels. The proposal recommends a Python service in the bot repo, a Telegram staff bot and email.
2. **D7:** may the bot write to a client first? This unlocks visit reminders, the post-visit survey and the re-engagement templates.
3. **Owners:** who builds the notifier, migration 012, the admin config screens and the missing endpoints.

The other open questions (handoff channel, privacy notice under Ley 1581/2012, BotFather tokens, language and tone) are in §6 of the proposal.
