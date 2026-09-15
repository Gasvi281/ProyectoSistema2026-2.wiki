# Sprint 2

## Sprint Goal

> **Build a backend that can prove the funnel metrics, not just store rows — a data model designed around the five Product Goal measurements, a realistic dataset with known patterns hidden inside it, and an API over both — so that every later feature has a real, queryable system to build against instead of a mock.**

**Why this scope:** the Product Goal committed the team to five numbers in Sprint 1, and a schema that merely records leads cannot produce any of them. The through-line across all three technical tasks is *measurability*. HT-01 makes the metrics computable by treating stage transitions as the source of truth rather than a mutable status column. HT-02 then generates history with causal patterns deliberately injected — slow-responder agents, overpriced listings that attract views but not offers, abandoned leads — so that when the analytics of E5 are built, their correctness can be **verified against known ground truth** rather than assumed from plausible-looking charts. HT-03 exposes the result. HU-01 belongs in this sprint and not with the interface work because its hardest acceptance criterion, AC3 (a returning client continues the same thread instead of creating a duplicate lead), is a database uniqueness guarantee — reimplementing it in application code races under concurrent submissions.

---

## Scope

| # | Item | Issue | What it delivered |
|---|---|---|---|
| HT-01 | Data model & governance framework | [#23](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/23) | The relational schema split across `pii` / `core` / `events` / `analytics`, with `TIMESTAMPTZ`, `NUMERIC(15,2)` for money, and UUID keys. PII isolated in its own schema so right-to-erasure is a single scrub that leaves all funnel history intact. A data dictionary classifying every column, plus the documented decision on tenant isolation. |
| HT-02 | Synthetic data generator & environment seeding | [#25](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/25) | A deterministic, parameterizable generator (`--scale`, `--seed`) producing 12–18 months of simulated history — not uniform random sampling, but a temporal simulation with seasonal view traffic and leads walking the funnel with dwell times conditioned on agent responsiveness and pricing. Ground truth documented, and deliberate noise (duplicate clients, reformatted phones, missing emails) included to exercise the HU-01 dedup path. |
| HT-03 | FastAPI service layer | [#24](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/24) | The API over the HT-01 schema: layered routers/services, async SQLAlchemy on the connection pooler, JWT auth with tenant isolation, and the core MVP endpoints. Domain events published via an outbox, with the inactivity sweep as the first consumer. Dashboards read the `analytics` views exclusively — never `core` directly. |
| HU-01 | Direct contact from the property listing | [#2](https://github.com/Gasvi281/ProyectoSistema2026-2/issues/2) | Create-or-return lead on contact: a first contact registers a lead with property, timestamp, and channel; a repeat contact returns the existing thread. Enforced by `UNIQUE (client_id, listing_id)` at the database level, so the API returns 201 or 200 off the insert conflict rather than checking first and racing. |

---

## What made this sprint the foundation

Three decisions taken here constrain everything built afterwards, and are worth knowing before changing anything:

- **Transitions are truth; current stage is a cache.** The application writes to the stage-transition log and a trigger updates the lead's current stage. Without this, every funnel metric in E5 is unmeasurable — there is no way to reconstruct when a lead moved, only where it ended up.
- **Person and role are separate.** Agents, owners, and clients are thin rows pointing at a single person record. This is what makes the HT-01 AC3 anonymization procedure a one-row update instead of a cascade through the whole history.
- **Ground truth is a testing asset, not documentation.** Because HT-02 records exactly which agents were made slow and which listings were overpriced, the E5 dashboards in later sprints have real assertions available to them — a dashboard that cannot recover an injected pattern is wrong, and this sprint is what makes that statement checkable.
