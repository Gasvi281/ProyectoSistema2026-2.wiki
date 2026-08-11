
# Product Goal & Backlog — Real Estate Marketplace (Proptech)

## 🎯 Product Goal

> **Reduce the loss of potential clients due to slow responses and lack of structured follow-up, giving real estate agencies real-time visibility into the interest-to-close funnel and actionable data on buyer behavior, while giving end users a frictionless contact-and-scheduling experience.**
>
> **For whom:** independent real estate agencies/agents (admin users) and people searching for housing (end users).
>
> **How success will be measured (North Star + supporting metrics):**
> | Metric | Estimated baseline | 3-month post-launch target |
> |---|---|---|
> | Average first-response time to a lead | > 24h (manual, WhatsApp) | < 2h |
> | % of leads with at least one logged follow-up | ~20% (informal) | > 80% |
> | Lead → scheduled visit conversion rate | Unknown (no data) | Measurable + 15% increase |
> | % of agencies that check their analytics panel weekly | 0% (doesn't exist) | > 60% |
> | "Lost" leads (no contact within 48h) | High, unmeasured | < 10% |

This Product Goal connects the three pillars: **without smooth communication there's no data to capture; without structured follow-up, behavioral data stays incomplete; and without analytics, the agency can't close the improvement loop.**

---

## 🧩 Epics

| # | Epic | Pillar | Description |
|---|---|---|---|
| E1 | **Frictionless Contact & Scheduling** | Communication | Flows so the client can contact and schedule visits in a few clicks, with confirmations and automatic reminders. |
| E2 | **Lead Inbox & Management (Lightweight CRM)** | Follow-up | Panel for the agency where each lead has a status, history, and next actions within the funnel. |
| E3 | **Follow-up Automation** | Follow-up | Reminders, inactivity alerts, and templates so no lead goes unanswered. |
| E4 | **Post-Visit Feedback Capture** | Follow-up + Analytics | Structured record of what happened at each visit (real interest, objections, reason for not closing). |
| E5 | **Demand & Behavior Analytics** | Analytics | Dashboards with real interest vs. views, search patterns, and comparisons by property/area/price. |

---

## 🔢 Estimation Methodology (Story Points)

We use a **Fibonacci scale** (1, 2, 3, 5, 8, 13, 21...) because it better reflects real uncertainty: the difference between a 3-point story and a 5-point story is easier to judge with relative criteria than with exact hours. Each story was estimated considering three factors, not just "how much code it takes":

| Factor | What's evaluated |
|---|---|
| **Technical complexity** | Does it require external integrations (WhatsApp API, calendar, push notifications)? Is there non-trivial business logic (lead deduplication, configurable thresholds)? |
| **Uncertainty / risk** | Does the team already know the solution, or does it need research/prototyping first (e.g., recommendation engine)? |
| **Relative effort** | Compared to an already-estimated reference story (we use HU-03 = 3 pts as a small, well-understood "anchor" story). |

**Size → points conversion used as a base guide** (then adjusted story by story based on the 3 factors):

| Size | Base points | Adjustment example |
|---|---|---|
| S | 2–3 | HU-09 (2 pts): simple logic, no external integration |
| M | 5 | Most stories with moderate business logic |
| L | 8 | Stories with external integration + multiple states (e.g., scheduling, Kanban) |
| XL | 13+ | Stories with data/ML components or scope not yet refined (candidates to split in the next refinement) |

## 📋 Product Backlog by Epic

### E1 — Frictionless Contact & Scheduling

**HU-01 — Direct contact from the property listing**
As a **client**, I want to **contact the agency from the property listing with a single button (WhatsApp, in-app chat, or call)**, so that **I don't have to look for contact details outside the app**.
- AC1: The contact button is visible without scrolling on the property listing.
- AC2: Clicking it automatically registers a lead in the agency's system with the property, date/time, and channel used.
- AC3: If the client already has a prior conversation with that agency, the same thread continues instead of creating a duplicate lead.
- Priority: **High (Must)** · Size: **M** · **Story Points: 5**

**HU-02 — In-app visit scheduling**
As a **client**, I want to **see the agent's available time slots and schedule a visit directly in the app**, so that **I don't depend on manual confirmation over WhatsApp**.
- AC1: The system shows only genuinely available time slots (based on the agent's calendar).
- AC2: On confirmation, an appointment is created with "pending confirmation" status and the agent is notified.
- AC3: The client can reschedule or cancel from the same view, and the agent receives the update in real time.
- Priority: **High (Must)** · Size: **L** · **Story Points: 8**

**HU-03 — Immediate notification to the agent**
As an **agent**, I want to **receive an immediate push/email notification when a client contacts me or schedules a visit**, so that **I can respond within the critical interest window**.
- AC1: The notification arrives within 1 minute of the client's action.
- AC2: The notification includes the client's name, the property of interest, and the action taken (contact/scheduling).
- AC3: The agent can respond or confirm the appointment directly from the notification (deep link).
- Priority: **High (Must)** · Size: **S** · **Story Points: 3**

**HU-04 — Automatic visit reminder**
As a **client**, I want to **receive an automatic reminder for my scheduled visit**, so that **I don't forget it and arrive prepared**.
- AC1: A reminder is sent 24h and 2h before the visit (push + email/SMS).
- AC2: The reminder includes the address, a map, and the agent's contact details.
- AC3: The client can confirm attendance or cancel from the reminder.
- Priority: **Medium (Should)** · Size: **S** · **Story Points: 3**

**HU-05 — Agent availability configuration**
As an **agent**, I want to **define my available hours and block off unavailable days/times**, so that **I avoid double bookings**.
- AC1: The agent configures recurring slots (e.g., Mon-Fri 9am-6pm) and one-off exceptions.
- AC2: The system automatically blocks off already-booked time slots.
- AC3: Availability changes are reflected immediately in the client's view.
- Priority: **High (Must)** · Size: **M** · **Story Points: 5**

---

### E2 — Lead Inbox & Management (Lightweight CRM)

**HU-06 — Lead Kanban board**
As an **agent**, I want to **see all my leads on a Kanban-style board with funnel stages (Interested → Visit Scheduled → Visited → Negotiation → Closed/Lost)**, so that **I have clear visibility of where each client stands**.
- AC1: Each lead is shown as a card with name, property of interest, and last interaction.
- AC2: The agent can move leads between stages manually (drag & drop), or the system does it automatically at key steps (e.g., when a visit is scheduled).
- AC3: The board can be filtered by property, creation date, and status.
- Priority: **High (Must)** · Size: **L** · **Story Points: 8**

**HU-07 — Lead interaction history**
As an **agent**, I want to **see the full interaction history with a lead (messages, visits, notes)**, so that **I can pick up the conversation with context without relying on memory**.
- AC1: The lead's profile shows a chronological timeline of all interactions.
- AC2: The agent can add manual notes at any time.
- AC3: The information persists even if the lead changes stages.
- Priority: **High (Must)** · Size: **M** · **Story Points: 5**

**HU-08 — Reassigning leads between agents**
As an **agent**, I want to **assign a lead to another agent on my team**, so that **I can distribute workload when managing multiple properties**.
- AC1: Only agents with "team administrator" permissions can reassign.
- AC2: The newly assigned agent receives an immediate notification with the lead's context.
- AC3: A record is kept of who reassigned it and when (basic audit trail).
- Priority: **Low (Could)** · Size: **M** · **Story Points: 5**

**HU-09 — Marking a lead as lost with a reason**
As an **agent**, I want to **mark a lead as "lost" indicating the reason (price, location, bought elsewhere, no response)**, so that **I can understand client-loss patterns**.
- AC1: The reason is selected from a predefined list + an optional free-text field.
- AC2: The lost lead automatically moves out of the active board but remains viewable in history.
- AC3: The reasons feed into the analytics module (E5).
- Priority: **Medium (Should)** · Size: **S** · **Story Points: 2**

---

### E3 — Follow-up Automation

**HU-10 — Alert for unanswered leads**
As an **agent**, I want to **receive an alert when a lead has gone unanswered for more than X hours**, so that **I avoid losing the client due to delay**.
- AC1: The hour threshold is configurable by the agent/administrator (default 24h).
- AC2: The alert is shown on the dashboard and optionally via push notification.
- AC3: The lead is visually highlighted (e.g., red color) on the Kanban board while at risk.
- Priority: **High (Must)** · Size: **M** · **Story Points: 5**

**HU-11 — Manual follow-up reminder**
As an **agent**, I want to **schedule manual follow-up reminders for a specific lead ("follow up in 3 days")**, so that **I don't have to rely on memory for leads in negotiation**.
- AC1: The agent sets a date/time and an optional note when creating the reminder.
- AC2: The system notifies the agent at the scheduled time.
- AC3: The reminder can be snoozed or marked as completed.
- Priority: **Medium (Should)** · Size: **S** · **Story Points: 3**

**HU-12 — Message templates by funnel stage**
As an **agent**, I want to **use predefined message templates for the different funnel stages (welcome, visit confirmation, post-visit, re-engagement)**, so that **I can respond quickly without typing everything manually**.
- AC1: At least 4 base templates exist and are editable by the agent.
- AC2: Templates support dynamic variables (client name, property, visit date).
- AC3: The agent can send a template with one click from the lead's profile.
- Priority: **Medium (Should)** · Size: **M** · **Story Points: 5**

**HU-13 — At-risk leads report by agent**
As an **agency administrator**, I want to **see a report of at-risk leads (no follow-up) by agent**, so that **I can coach the team or redistribute workload**.
- AC1: The report groups at-risk leads by responsible agent.
- AC2: It can be filtered by date range and property.
- AC3: The report is exportable (CSV/PDF).
- Priority: **Low (Could)** · Size: **M** · **Story Points: 5**

---

### E4 — Post-Visit Feedback Capture

**HU-14 — Agent post-visit survey**
As an **agent**, I want to **log a short post-visit survey (interest level, objections, likelihood of closing)**, so that **I document each visit in a structured way instead of just remembering it**.
- AC1: The form automatically appears as a pending task after the scheduled visit's date/time.
- AC2: It includes closed fields (1-5 interest scale, objection reason from a predefined list) and one open field.
- AC3: The record is linked to both the lead and the visited property.
- Priority: **High (Must)** · Size: **M** · **Story Points: 5**

**HU-15 — Brief client feedback post-visit**
As a **client**, I want to **leave brief feedback after a visit (were you interested? what didn't you like?)**, so that **the agency better understands what I'm looking for without having to call me**.
- AC1: A short survey (max 3 questions) is sent via push/email after the visit.
- AC2: The client can respond in under 30 seconds (quick options, not a long form).
- AC3: The response is visible to the agent on the lead's profile and feeds into analytics.
- Priority: **Medium (Should)** · Size: **S** · **Story Points: 3**

**HU-16 — Real interest vs. views comparison**
As an **agent**, I want to **see a comparison of real interest (visits + positive feedback) vs. just online views for a property**, so that **I know if a property "gets clicks but doesn't close"**.
- AC1: Each property's profile shows views, contacts, scheduled visits, and % positive feedback.
- AC2: Data is updated at least once a day.
- AC3: Properties within the same portfolio can be compared.
- Priority: **Medium (Should)** · Size: **L** · **Story Points: 8**

---

### E5 — Demand & Behavior Analytics

**HU-17 — Aggregated funnel dashboard**
As an **agency administrator**, I want to **see a dashboard with the aggregated funnel (interested → visits → closings) for my whole portfolio**, so that **I can identify at which stage most clients are lost**.
- AC1: The dashboard shows conversion rates between each funnel stage.
- AC2: It can be filtered by date range, property, property type (sale/rental), and agent.
- AC3: The report can be exported as PDF/CSV.
- Priority: **High (Must)** · Size: **L** · **Story Points: 8**

**HU-18 — Demand segmentation by attributes**
As an **agency administrator**, I want to **see which property characteristics generate the most interest (area, price range, # of bedrooms)**, so that **I can adjust my portfolio and pricing strategy**.
- AC1: The system segments interest (contacts + visits) by property attributes.
- AC2: A ranking of areas/price ranges with the highest demand relative to inventory is shown.
- AC3: Insights are updated at least weekly.
- Priority: **Medium (Should)** · Size: **XL** · **Story Points: 13**

**HU-19 — Automatic weekly email summary**
As an **agency administrator**, I want to **receive an automatic weekly email summary with key KPIs (new leads, average response time, conversion, top properties)**, so that **I can monitor the business without checking the dashboard every day**.
- AC1: The summary is sent every Monday with the previous week's data.
- AC2: It includes a comparison against the previous week (↑/↓).
- AC3: The administrator can turn this summary on/off from settings.
- Priority: **Low (Could)** · Size: **M** · **Story Points: 5**

**HU-20 — Search tracking with consent**
As a **client**, I want **my searches and filters used to be tracked transparently (with consent)**, so that **I receive more relevant property recommendations**.
- AC1: Explicit consent (opt-in) is requested before tracking search behavior.
- AC2: The client's filters and searches feed a simple recommendation engine ("properties similar to what you viewed").
- AC3: The client can revoke consent and delete their history from their profile.
- Priority: **Low (Won't - this sprint)** · Size: **XL** · **Story Points: 13**

---

## 👥 Roles Considered

| Role | User type | Main needs |
|---|---|---|
| **Agent / Agency** | Admin | Respond quickly, avoid losing leads, have visibility into the funnel and what sells best. |
| **Team/agency administrator** | Admin (higher-level role) | Aggregated visibility across all agents, reports, and workload reassignment. |
| **Client (buyer/renter)** | End user | Contact and schedule with no friction, get a fast response, give feedback easily. |

---

## 🚀 Suggested MVP (First Increment / Sprint 0-1)

Selection criteria: **stories that most quickly reduce client loss due to lack of response/follow-up**, with the lowest possible technical complexity, prioritizing the *contact → scheduling → basic follow-up* cycle, which is where the most value is currently being lost (per the research).

| Story | Epic | Why it's in the MVP |
|---|---|---|
| HU-01 | E1 | Without easy contact there's no lead to manage; it's the entry point. |
| HU-03 | E1 | Immediate notification to the agent directly addresses pain point #1 (delays). |
| HU-02 | E1 | In-app scheduling removes the friction of coordinating over WhatsApp. |
| HU-05 | E1 | Technical prerequisite for HU-02 (no availability, no schedule). |
| HU-06 | E2 | The lead board is the core of "structured follow-up" — addresses pain point #2. |
| HU-07 | E2 | Interaction history is essential for follow-up to actually be useful. |
| HU-10 | E3 | Inactivity alerts are the most direct feature against "losing clients due to delay". |
| HU-14 | E4 | Minimal post-visit feedback capture: first real structured data point (vs. views only). |
| HU-17 | E5 | A simple aggregated funnel already delivers the first analytics value insight, validating pillar 3's hypothesis. |

**Outside the MVP (next increment):** HU-04, HU-08, HU-09, HU-11, HU-12, HU-13, HU-15, HU-16, HU-18, HU-19, HU-20.

### MVP Story Points

| Story | Points |
|---|---|
| HU-01 | 5 |
| HU-03 | 3 |
| HU-02 | 8 |
| HU-05 | 5 |
| HU-06 | 8 |
| HU-07 | 5 |
| HU-10 | 5 |
| HU-14 | 5 |
| HU-17 | 8 |
| **MVP Total** | **52 pts** |

### Story Points by Epic (full backlog)

| Epic | Stories | Total points |
|---|---|---|
| E1 — Contact & Scheduling | HU-01 to HU-05 | 24 |
| E2 — Lead Management | HU-06 to HU-09 | 20 |
| E3 — Follow-up Automation | HU-10 to HU-13 | 18 |
| E4 — Post-Visit Feedback | HU-14 to HU-16 | 16 |
| E5 — Demand Analytics | HU-17 to HU-20 | 39 |
| **Total backlog** | 20 stories | **117 pts** |

> Note: if your team works in 2-week sprints and estimates an initial velocity of ~15-20 pts/sprint (typical for a small team with no prior track record), the MVP (52 pts) would take roughly **3 sprints**, and the full backlog (117 pts) about **6-7 sprints**. Adjust velocity after the first real sprint — this number is only a planning starting point, not a commitment.

### Value Hypothesis to Validate with this MVP
> *"If we give the agency a frictionless contact/scheduling channel + visibility into at-risk leads, first-response time will drop and the lead→visit conversion rate will measurably increase within the first 4-6 weeks post-launch."*

This validates pillars 1 and 2 with minimal investment, and leaves HU-17 as a lightweight "proof of concept" for pillar 3 (analytics), without yet building the heavier insights engine (HU-18, HU-20) until there's confirmed data volume and real agency interest in consuming it.

---

### Facilitation Notes (as PO)
- I recommend a **technical discovery Sprint 0** (not included above) to validate critical integrations: WhatsApp Business API, push notification provider, and calendar (Google Calendar / Outlook) before committing HU-02, HU-03, and HU-04 to the Sprint Backlog.
- The XL stories (HU-18, HU-20) should be refined and split into smaller stories before entering any sprint — they remain in the backlog as an "epic within the epic" until that refinement happens.
- I suggest validating HU-17 with real data from at least 2-3 pilot agencies before investing in HU-18, to avoid building advanced analytics on an unconfirmed hypothesis.
