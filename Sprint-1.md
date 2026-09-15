# Sprint 1

## Sprint Goal

> **Converge on a single problem worth solving, and agree on how we will work — so that every later sprint has one shared definition of the product, of who is responsible for what, and of what "finished" means.**

**Why this scope:** nothing is built in this sprint, and that is deliberate. The failure mode for a semester-long project is not writing too little code — it is four people writing code against four different mental models of the product. So the output here is agreement, not software: a Product Goal narrow enough to say no with, a backlog whose stories are worded so they can be argued about, roles that make it clear who decides what, and a Definition of Done strict enough that "it worked on my machine" is not a passing grade. The five success metrics matter most: choosing baselines and targets *before* building forces the team to design a system that can actually measure itself, which is why the data model in Sprint 2 has an explicit acceptance criterion about computing them.

---

## Scope

This sprint's deliverables live in the wiki rather than in issues — they are the [Product Goal & Backlog](https://github.com/Gasvi281/ProyectoSistema2026-2/wiki/Product-Goal-&-Backlog-—-Real-Estate-Marketplace-(Proptech)) page.

| # | Item | What it delivered |
|---|---|---|
| 1.1 | Problem selection and Product Goal | The proptech funnel — slow agent response and unstructured follow-up — chosen over a property-catalog framing. The catalog is supporting cast; the funnel is the product. |
| 1.2 | Success metrics with baselines and targets | Five measurable metrics with an estimated baseline and a 3-month target each (first-response time >24h → <2h; logged follow-up ~20% → >80%; lead→visit conversion unknown → measurable +15%; weekly analytics usage 0% → >60%; leads lost at 48h high → <10%). |
| 1.3 | Roles and users | Three roles defined with their distinct needs: agent/agency (admin), team administrator (higher-level admin), and client (end user). The distinction between the two admin levels is what later justifies HU-08 and HU-13. |
| 1.4 | Epic decomposition | Five product epics (E1 Contact & Scheduling, E2 Lead Inbox, E3 Follow-up Automation, E4 Post-Visit Feedback, E5 Demand Analytics), each mapped to one of the three pillars: communication, follow-up, analytics. |
| 1.5 | Backlog with acceptance criteria | 20 user stories (HU-01 … HU-20), each with explicit ACs, MoSCoW priority, and a size. HU-20 declared Won't-Have up front rather than left ambiguous. |
| 1.6 | Estimation methodology | Fibonacci scale adopted over hour estimates, with three stated judgment factors (technical complexity, uncertainty/risk, relative effort) and an S/M/L/XL → points conversion guide, so estimates are comparable between team members. |
| 1.7 | Definition of Done | Eight binding conditions, including peer-reviewed PR into `main`, the project running from the README alone, no committed secrets, manual end-to-end testing with evidence, honest partial-completion reporting, and a live demo to a teammate before closing. |

---

## Why the Definition of Done is stricter than it looks

Two clauses in the DoD were written in response to specific risks the team expected, and both pay off in later sprints:

- **"The project runs by following only the README"** — this is what makes the one-command local environment in Sprint 2 a requirement rather than a nicety.
- **"Partial completion is declared as partial, never rounded up"** — the reason Sprint 4 can list a conditional task (3.6) with two possible owners instead of silently dropping it.
