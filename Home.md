# Proptech Marketplace – Product Wiki

## Problem

User research with independent real estate agencies (Design Thinking interviews) showed that **interested buyers are lost between first contact and closing**, because the whole process runs manually over WhatsApp and phone calls. Four pain points came up:

| # | Pain point | What happens today |
|---|---|---|
| 1 | **Slow response and scheduling** | Contact and visit booking depend on an agent replying by hand. When the reply takes hours, the buyer moves on to another agency. |
| 2 | **No structured lead follow-up** | Leads live in chats and in the agent's memory. Nobody knows which leads are waiting for an answer or where each one stands in the funnel. |
| 3 | **No visibility into real interest** | Agencies can't tell which properties generate real interest (contacts, visits, positive feedback) and which only get views. |
| 4 | **No data on buyer behavior** | Pricing and portfolio decisions are made by intuition, without data on what buyers search for, visit, or reject. |

On the client side, the same manual process means waiting for a reply before being able to ask a question or book a visit.

## Product Goal

**Every lead an agency receives is answered, followed up and measured in one place: clients contact and book visits on their own — in the app or through the assistant — agents work each lead through the funnel, and administrators see which properties and actions turn interest into closings.**

**For whom:** independent real estate agencies/agents (admin users) and people searching for housing (end users).

**How success will be measured:**

| Metric | Estimated baseline | 3-month post-launch target |
|---|---|---|
| Average first-response time to a lead | > 24h (manual, WhatsApp) | < 2h |
| % of leads with at least one logged follow-up | ~20% (informal) | > 80% |
| Lead → scheduled visit conversion rate | Unknown (no data) | Measurable + 15% increase |
| % of agencies that check their analytics panel weekly | 0% (doesn't exist) | > 60% |
| "Lost" leads (no contact within 48h) | High, unmeasured | < 10% |

---

## Definition of Done

A story or task is considered **Done** when all of the following are true:

1. **Code is merged into `main`** through a Pull Request reviewed by at least one teammate other than the author.
2. **The project runs by following only the README** — no undocumented "tribal knowledge" steps.
3. **No secrets are committed** — tokens, API keys, agent UUIDs used for local dev — verified before merge (`.gitignore` covers `.env` / `.env.local`).
4. **The flow was tested manually end-to-end**, with evidence kept (screenshot or short recording) — not just "it worked on my machine."
5. **The story's Acceptance Criteria (AC) are explicitly marked** as met or pending — partial completion is declared as partial, never rounded up.
6. **Cross-channel consistency is verified where it applies**: if a story can be triggered from both the web app and the Telegram assistant (e.g. booking a visit), both paths were tested and produce the same backend state (same appointment format, same lead, no duplicates) — this is AC4 of HU-22 and applies by extension to any shared flow.
7. **Documentation (README/wiki) reflects the real state** of the functionality, including known limitations (e.g. "uses a fixed dev agent credential, not real per-agent login yet") instead of omitting them.
8. **It was demoed live** to at least one other team member before being closed on the board.

---

## Epics

| # | Epic | Pillar | Description |
|---|---|---|---|
| E1 | **Frictionless Contact & Scheduling** | Communication | Flows so the client can contact and schedule visits in a few clicks, with confirmations and automatic reminders. |
| E2 | **Lead Inbox & Management (Lightweight CRM)** | Follow-up | Panel for the agency where each lead has a status, history, and next actions within the funnel. |
| E3 | **Follow-up Automation** | Follow-up | Reminders, inactivity alerts, and templates so no lead goes unanswered. |
| E4 | **Post-Visit Feedback Capture** | Follow-up + Analytics | Structured record of what happened at each visit (real interest, objections, reason for not closing). |
| E5 | **Demand & Behavior Analytics** | Analytics | Dashboards with real interest vs. views, search patterns, and comparisons by property/area/price. |
| E6 | **Conversational Assistant** | Communication | Conversational delivery channel (Telegram bot) for property search and visit booking; it consumes the same backend as the app instead of being a separate product. |

---

## Roles

| Role | User type | Main needs |
|---|---|---|
| **Agent / Agency** | Admin | Respond quickly, avoid losing leads, have visibility into the funnel and what sells best. |
| **Team/agency administrator** | Admin (higher-level role) | Aggregated visibility across all agents, reports, and workload reassignment. |
| **Client (buyer/renter)** | End user | Contact and schedule with no friction, get a fast response, give feedback easily. |

---

## Estimation Methodology

We use a **Fibonacci scale** (1, 2, 3, 5, 8, 13, 21...) because it better reflects real uncertainty: the difference between a 3-point story and a 5-point story is easier to judge with relative criteria than with exact hours. Each story was estimated considering three factors:

| Factor | What's evaluated |
|---|---|
| **Technical complexity** | Does it require external integrations (WhatsApp API, calendar, push notifications)? Is there non-trivial business logic (lead deduplication, configurable thresholds)? |
| **Uncertainty / risk** | Does the team already know the solution, or does it need research/prototyping first? |
| **Relative effort** | Compared to an already-estimated reference story. |

**Size → points conversion (base guide):**

| Size | Base points |
|---|---|
| S | 2–3 |
| M | 5 |
| L | 8 |
| XL | 13+ |

---

## Product Backlog by Epic

### E1 — Frictionless Contact & Scheduling

**HU-01 — Direct contact from the property listing**

As a **client**, I want to **contact the agency from the property listing with a single button (WhatsApp, in-app chat, or call)**, so that **I don't have to look for contact details outside the app**.

- **AC1:** The contact button is visible without scrolling on the property listing.
- **AC2:** Clicking it automatically registers a lead in the agency's system with the property, date/time, and channel used.
- **AC3:** If the client already has a prior conversation with that agency, the same thread continues instead of creating a duplicate lead.
- **Priority:** Must-Have | **Size:** M | **Story Points:** 5

---

**HU-02 — In-app visit scheduling**

As a **client**, I want to **see the agent's available time slots and schedule a visit directly in the app**, so that **I don't depend on manual confirmation over WhatsApp**.

- **AC1:** The system shows only genuinely available time slots (based on the agent's calendar).
- **AC2:** On confirmation, an appointment is created with "pending confirmation" status and the agent is notified.
- **AC3:** The client can reschedule or cancel from the same view, and the agent receives the update in real time.
- **Priority:** Must-Have | **Size:** L | **Story Points:** 8

---

**HU-03 — Immediate notification to the agent**

As an **agent**, I want to **receive an immediate push/email notification when a client contacts me or schedules a visit**, so that **I can respond within the critical interest window**.

- **AC1:** The notification arrives within 1 minute of the client's action.
- **AC2:** The notification includes the client's name, the property of interest, and the action taken (contact/scheduling).
- **AC3:** The agent can respond or confirm the appointment directly from the notification (deep link).
- **Priority:** Must-Have | **Size:** S | **Story Points:** 3

---

**HU-04 — Automatic visit reminder**

As a **client**, I want to **receive an automatic reminder for my scheduled visit**, so that **I don't forget it and arrive prepared**.

- **AC1:** A reminder is sent 24h and 2h before the visit (push + email/SMS).
- **AC2:** The reminder includes the address, a map, and the agent's contact details.
- **AC3:** The client can confirm attendance or cancel from the reminder.
- **Priority:** Should-Have | **Size:** S | **Story Points:** 3

---

**HU-05 — Agent availability configuration**

As an **agent**, I want to **define my available hours and block off unavailable days/times**, so that **I avoid double bookings**.

- **AC1:** The agent configures recurring slots (e.g., Mon-Fri 9am-6pm) and one-off exceptions.
- **AC2:** The system automatically blocks off already-booked time slots.
- **AC3:** Availability changes are reflected immediately in the client's view.
- **Priority:** Must-Have | **Size:** M | **Story Points:** 5

---

### E2 — Lead Inbox & Management (Lightweight CRM)

**HU-06 — Lead Kanban board**

As an **agent**, I want to **see all my leads on a Kanban-style board with funnel stages (Interested → Visit Scheduled → Visited → Negotiation → Closed/Lost)**, so that **I have clear visibility of where each client stands**.

- **AC1:** Each lead is shown as a card with name, property of interest, and last interaction.
- **AC2:** The agent can move leads between stages manually (drag & drop), or the system does it automatically at key steps (e.g., when a visit is scheduled).
- **AC3:** The board can be filtered by property, creation date, and status.
- **Priority:** Must-Have | **Size:** L | **Story Points:** 8

---

**HU-07 — Lead interaction history**

As an **agent**, I want to **see the full interaction history with a lead (messages, visits, notes)**, so that **I can pick up the conversation with context without relying on memory**.

- **AC1:** The lead's profile shows a chronological timeline of all interactions.
- **AC2:** The agent can add manual notes at any time.
- **AC3:** The information persists even if the lead changes stages.
- **Priority:** Must-Have | **Size:** M | **Story Points:** 5

---

**HU-08 — Reassigning leads between agents**

As an **agent**, I want to **assign a lead to another agent on my team**, so that **I can distribute workload when managing multiple properties**.

- **AC1:** Only agents with "team administrator" permissions can reassign.
- **AC2:** The newly assigned agent receives an immediate notification with the lead's context.
- **AC3:** A record is kept of who reassigned it and when (basic audit trail).
- **Priority:** Could-Have | **Size:** M | **Story Points:** 5

---

**HU-09 — Marking a lead as lost with a reason**

As an **agent**, I want to **mark a lead as "lost" indicating the reason (price, location, bought elsewhere, no response)**, so that **I can understand client-loss patterns**.

- **AC1:** The reason is selected from a predefined list + an optional free-text field.
- **AC2:** The lost lead automatically moves out of the active board but remains viewable in history.
- **AC3:** The reasons feed into the analytics module (E5).
- **Priority:** Should-Have | **Size:** S | **Story Points:** 3

---

### E3 — Follow-up Automation

**HU-10 — Alert for unanswered leads**

As an **agent**, I want to **receive an alert when a lead has gone unanswered for more than X hours**, so that **I avoid losing the client due to delay**.

- **AC1:** The hour threshold is configurable by the agent/administrator (default 24h).
- **AC2:** The alert is shown on the dashboard and optionally via push notification.
- **AC3:** The lead is visually highlighted (e.g., red color) on the Kanban board while at risk.
- **Priority:** Must-Have | **Size:** M | **Story Points:** 5

---

**HU-11 — Manual follow-up reminder**

As an **agent**, I want to **schedule manual follow-up reminders for a specific lead ("follow up in 3 days")**, so that **I don't have to rely on memory for leads in negotiation**.

- **AC1:** The agent sets a date/time and an optional note when creating the reminder.
- **AC2:** The system notifies the agent at the scheduled time.
- **AC3:** The reminder can be snoozed or marked as completed.
- **Priority:** Should-Have | **Size:** S | **Story Points:** 3

---

**HU-12 — Message templates by funnel stage**

As an **agent**, I want to **use predefined message templates for the different funnel stages (welcome, visit confirmation, post-visit, re-engagement)**, so that **I can respond quickly without typing everything manually**.

- **AC1:** At least 4 base templates exist and are editable by the agent.
- **AC2:** Templates support dynamic variables (client name, property, visit date).
- **AC3:** The agent can send a template with one click from the lead's profile.
- **Priority:** Should-Have | **Size:** M | **Story Points:** 5

---

**HU-13 — Push notifications of visits or assigned leads**

As an **agency administrator**, I want to **see a report of the notifications about the visits and assigned leads of the agents**, so that **I can see what the bot and the admins hand each agent**.

- **AC1:** The report groups the notifications by responsible agent.
- **AC2:** It can be filtered by date range, agent and notification type.
- **Priority:** Could-Have | **Size:** L | **Story Points:** 8
- **Note:** redefined in Sprint 7, as on the board; it was "At-risk leads report by agent". Delivered as the admin monitor `/avisos` over the in-app inbox. The at-risk report by agent (`/riesgo`) was also built and stays in the app.

---

### E4 — Post-Visit Feedback Capture

**HU-14 — Agent post-visit survey**

As an **agent**, I want to **log a short post-visit survey (interest level, objections, likelihood of closing)**, so that **I document each visit in a structured way instead of just remembering it**.

- **AC1:** The form automatically appears as a pending task after the scheduled visit's date/time.
- **AC2:** It includes closed fields (1-5 interest scale, objection reason from a predefined list) and one open field.
- **AC3:** The record is linked to both the lead and the visited property.
- **Priority:** Must-Have | **Size:** M | **Story Points:** 5

---

**HU-15 — Brief client feedback post-visit**

As a **client**, I want to **leave brief feedback after a visit (were you interested? what didn't you like?)**, so that **the agency better understands what I'm looking for without having to call me**.

- **AC1:** A short survey (max 3 questions) is sent via push/email after the visit.
- **AC2:** The client can respond in under 30 seconds (quick options, not a long form).
- **AC3:** The response is visible to the agent on the lead's profile and feeds into analytics.
- **Priority:** Should-Have | **Size:** S | **Story Points:** 3

---

**HU-16 — Agent login to the panel**

As an **agent or team administrator**, I want to **sign in to the panel with my email and password**, so that **I only see and manage my agency's leads, and the actions available to me match my role**.

- **AC1:** The agent signs in at /entrar with email and password. On success they land on the lead board (HU-06). On invalid credentials a generic error is shown, without revealing whether the email or the password was wrong.
- **AC2:** Any panel route visited without a session redirects to /entrar. After signing in, the agent returns to the page they originally requested.
- **AC3:** The session persists across page reloads and renews itself before it expires. If it can't be renewed, or the API answers 401, the agent is sent back to /entrar. A visible "Sign out" option ends the session on that device.
- **AC4:** After signing in, the panel calls GET /me. If it answers 403 (valid account but no agent linked), the panel shows "Your account is not enabled for any agency" and signs the user out. The role returned (AGENT / TEAM_ADMIN) controls which admin-only actions are shown: reassignment in HU-08, and the views in HU-13 and HU-17.
- **AC5:** While the API is waking up (it can take 30 to 60 seconds after idle time), the login screen shows a loading state instead of an error.
- **Priority:** Must-Have | **Size:** M | **Story Points:** 5
- **Note:** replaces the earlier "Real interest vs. views comparison" story (8 pts), which was dropped from the board.

---

### E5 — Demand & Behavior Analytics

**HU-17 — Aggregated funnel dashboard**

As an **agency administrator**, I want to **see a dashboard with the aggregated funnel (interested → visits → closings) for my whole portfolio**, so that **I can identify at which stage most clients are lost**.

- **AC1:** The dashboard shows conversion rates between each funnel stage.
- **AC2:** It can be filtered by date range, property, property type (sale/rental), and agent.
- **AC3:** The report can be exported as PDF/CSV.
- **Priority:** Must-Have | **Size:** L | **Story Points:** 8

---

**HU-18 — Insights assistant for the agency administrator**

As an **agency administrator**, I want to **ask questions in natural language about my agency's performance from the web panel**, so that **I can understand where we are losing clients and decide what to fix without interpreting dashboards on my own**.

- **AC1:** Only active team administrators can use the assistant; any other user is rejected before any AI processing takes place.
- **AC2:** Answers are based only on the agency's real data (funnel, response times, follow-up, listing performance), and each answer shows which data source it came from. When a figure is not available, the assistant says so instead of estimating it.
- **AC3:** The administrator can ask follow-up questions within the same conversation, and the assistant answers in Spanish. The assistant is read-only and never creates or modifies data.
- **Priority:** Should-Have | **Size:** XL | **Story Points:** 13
- **Note:** replaces the earlier "Demand segmentation by attributes" story (same number and estimate). Delivered as a separate read-only service consumed from the agency web panel; it reuses the existing analytics endpoints (HU-17) and the administrator's own login.

---

**HU-19 — Automatic weekly email summary**

As an **agency administrator**, I want to **receive an automatic weekly email summary with key KPIs (new leads, average response time, conversion, top properties)**, so that **I can monitor the business without checking the dashboard every day**.

- **AC1:** The summary is sent every Monday with the previous week's data.
- **AC2:** It includes a comparison against the previous week (↑/↓).
- **AC3:** The administrator can turn this summary on/off from settings.
- **Priority:** Could-Have | **Size:** M | **Story Points:** 5

---

**HU-20 — Search tracking with consent**

As a **client**, I want **my searches and filters used to be tracked transparently (with consent)**, so that **I receive more relevant property recommendations**.

- **AC1:** Explicit consent (opt-in) is requested before tracking search behavior.
- **AC2:** The client's filters and searches feed a simple recommendation engine ("properties similar to what you viewed").
- **AC3:** The client can revoke consent and delete their history from their profile.
- **Priority:** Won't-Have (out of scope) | **Size:** XL | **Story Points:** 13

---

### E6 — Conversational Assistant

> **Scope note:** the assistant is a *delivery channel*, not a separate product. Contact (HU-01), visit booking rules (HU-02) and agent notification (HU-03) keep their own stories; the assistant consumes the same backend. E6 covers only what those stories do not: the conversational interface itself.

**HU-21 — Conversational property search**

As a **client**, I want to **describe what I'm looking for in my own words and receive matching properties**, so that **I can explore the catalog without navigating filters or waiting for an agent to reply**.
- **AC1:** A natural-language query (e.g. "2-bedroom apartments in Laureles under $400M") returns a list of matching properties from the catalog.
- **AC2:** The client can ask follow-up questions about a property from the results and receives accurate details (price, area, rooms, features).
- **AC3:** If no property matches, the assistant states this explicitly and does not invent results.
- **AC4:** The conversation is stored and associated with the client, feeding follow-up (E2) and analytics (E5).
- **Priority:** Medium (Should) | **Size:** L | **Story Points:** 8

**HU-22 — Visit scheduling through the assistant**

As a **client**, I want to **schedule a visit during the conversation with the assistant**, so that **I can go from interest to a booked appointment without switching channels**.
- **AC1:** The assistant offers only genuinely available slots, taken from the same availability source as HU-02/HU-05.
- **AC2:** On confirmation, the appointment is created with "pending confirmation" status and the agent is notified (reusing HU-03).
- **AC3:** If the client's requested time is unavailable, the assistant proposes the nearest alternatives instead of failing.
- **AC4:** The resulting appointment is visible in the agent's panel identically to one booked through the app.
- **Priority:** Medium (Should) | **Size:** M | **Story Points:** 5
- **Depends on:** HU-05 (availability configuration) and the HU-02 booking API.

## Story Points Summary

### By Epic

| Epic | Stories | Total points |
|---|---|---|
| E1 — Contact & Scheduling | HU-01 to HU-05 | 24 |
| E2 — Lead Management | HU-06 to HU-09 | 21 |
| E3 — Follow-up Automation | HU-10 to HU-13 | 21 |
| E4 — Post-Visit Feedback | HU-14 to HU-16 | 13 |
| E5 — Demand Analytics | HU-17 to HU-20 | 39 |
| E6 — Conversational Assistant | HU-21 to HU-22 | 13 |
| **Total backlog** | 22 stories | **131 pts** |