# Sprint 3

## Sprint Goal

> **Close the response-time loop — let an agent declare when they are available, let a client book against that availability, and make sure the agent knows within a minute and the client actually shows up — so the product's headline metric stops being a manual WhatsApp exchange and becomes something the system can measure.**

**Why this scope:** the Product Goal's first and most visible commitment is first-response time: from a baseline above 24 hours down to under 2. Sprint 2 made that number *computable*; this sprint attacks the number itself. The four stories are not independent features, they are one chain, and the chain is only worth as much as its weakest link — real availability is useless if the agent is not told a booking happened, and an instant notification is useless if the client forgets the visit two days later. HU-05 is included even though it was not originally grouped with the rest because in-app scheduling cannot be honest without it: AC1 of HU-02 requires showing *genuinely* available slots, and without configured availability the system would either show every hour or invent them. That same availability source becomes the single point of truth the assistant reads in Sprint 4.

---

## Scope

| # | Item | Issue | What it delivered |
|---|---|---|---|
| HU-05 | Agent availability configuration | [#5](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/5) | Recurring weekly availability rules plus one-off exceptions and time off. Already-booked slots are blocked automatically, and changes surface immediately in the client's view. This is the source every other scheduling path reads. |
| HU-02 | In-app visit scheduling | [#3](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/3) | Slot computation over the HU-05 rules, and appointment creation as *request → confirm*: a booking is born pending the owning agent's confirmation rather than silently committing their time. Rescheduling and cancellation run through the same path. |
| HU-03 | Immediate notification to the agent | [#4](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/4) | Notification within a minute of the client's action, carrying the client, the property, and what happened — sent synchronously in the request that triggers it, so there is no queue to fall behind. This is the mechanism by which the sub-2h target is achievable at all. |
| HU-04 | Automatic visit reminder | [#7](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/7) | Scheduled reminders ahead of the visit with the address and the agent's contact details, and the ability to confirm or cancel from the reminder itself — protecting the lead→visit conversion metric from no-shows. |

---

## The decision worth knowing: request → confirm, not instant booking

A client booking a slot does **not** immediately commit the agent's calendar — the appointment is created pending confirmation, and the owning agent confirms it. This was chosen over instant booking because at this stage agents' published availability is still coarse: a rule saying "Mon–Fri 9–6" is an approximation of a real person's week, and letting strangers write directly into it produces appointments that get cancelled anyway.

The consequence carried into Sprint 4 is that the confirmation step is a real state in the machine, not a formality — which is why AC4 of HU-22 (an appointment booked by talking to the assistant must land in the backend in the exact same shape as one booked in the app) is a meaningful test rather than a trivial one.

---

## Where this leaves the funnel

At the end of this sprint the system can carry a lead from first contact (HU-01, Sprint 2) to a confirmed appointment, and can measure how long the agent took to respond. What it still cannot do — and what Sprint 4 picks up — is record what *happened* at the visit, show the agent the lead's history, or offer any of this through a channel a client already uses.
