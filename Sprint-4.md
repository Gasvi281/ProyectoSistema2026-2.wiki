# Sprint 4

## Sprint Goal

> **Deliver a complete, reliable visit-scheduling flow for the client — both through the app and by conversing with the assistant — and begin capturing each lead's interaction history and visit outcomes, so the team has real traceability from first contact through completed visit.**

**Why this scope:** this sprint connects the three previously-separate pieces of the system — the real backend (Homelitics API), the conversational assistant (Telegram + LangChain), and a new web app — into one consistent flow. The emphasis on "reliable" and "both through the app and by conversing" is deliberate: a visit scheduled from either channel must land in the backend in the exact same shape (see AC4 of HU-22 below), which is the hardest — and most valuable — part of this sprint to get right.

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

## Scope — Three work streams

This sprint splits into three parallel lines of work, each owned by one teammate, converging on the same backend (Homelitics API).

### Line 1 — Backend / Calendar integration
**Repo:** Homelitics API

| # | Technical task | Linked HU | Definition of "Done" |
|---|---|---|---|
| 1.1 | Confirm whether `GET /agents/{id}/slots` already discounts existing appointments (`appointments`) or only weekly rules + time-off | HU-05, HU-02 | `verify_db.py` or a manual test confirms an already-booked appointment makes that slot disappear from the endpoint |
| 1.2 | Define and implement the real source of per-agent availability (Google Calendar API, or at least sync `time-off` manually/via import) | HU-05 | A block made on the agent's calendar is reflected in `/agents/{id}/availability` with no manual DB intervention |
| 1.3 | Extend `jobs.py` to fire a reminder at 24h and 2h before the visit, reusing the hourly-sweep pattern (`ENABLE_SCHEDULER`) | HU-04 | With a test appointment at +24h and +2h, the job fires the send (check logs or inbox) without duplicating if `ENABLE_SCHEDULER` is on in more than one worker |
| 1.4 | Confirm and document the current state of `ENFORCE_AVAILABILITY` (true/false) and communicate it to L2 and L3 | HU-02, HU-22 | Value confirmed and written in the team channel; if `true`, tested that an unpublished slot responds `409` |
| 1.5 | End-to-end smoke test of the full chain: create appointment → shows blocked in `/slots` → reminder fires → feedback can be recorded | HU-02, HU-04, HU-14 | `scripts/smoke.sh` (or an extended one) passes with no manual intervention |

### Line 2 — Missing interfaces (web app)
**Repo:** Next.js app (proxy layer over Homelitics API — decided this sprint)

| # | Technical task | Linked HU | Definition of "Done" |
|---|---|---|---|
| 2.0 | Decide stack/repo for the interface (SSR from the same API repo, or a separate app) | — (infrastructure) | Repo created, runs locally, hits the Homelitics API with a test token |
| 2.1 | Available-slots selector: consume `GET /agents/{id}/slots?from=&to=` and render a 30-min grid | HU-02 | Client sees only genuinely free time slots (validated against 1.1) |
| 2.2 | Appointment confirmation: `POST /leads/{id}/appointments`, handle the `pending confirmation` state | HU-02 | Created appointment appears with the correct status and fires the agent notification (already covered by HU-03) |
| 2.3 | Reschedule/cancel from the same view: `PATCH /appointments/{id}` | HU-02 | Change reflects in real time for the agent (verify the notification channel, even if it's simple polling) |
| 2.4 | Minimal lead-history view: `GET /leads/{id}/interactions`, chronological timeline + manual notes | HU-07 | Agent sees all of a lead's interactions ordered by date, can add a note, and it persists |
| 2.5 | Post-visit feedback form: `POST /appointments/{id}/feedback` | HU-14 | Form appears as a pending task after the visit's scheduled date/time (AC1 of HU-14) |
| 2.6 | Validate with L1 what `/slots` actually returns before building 2.1 (avoid building against a contract that changes) | HU-02, HU-05 | Explicit confirmation in the team channel before starting 2.1 |

### Line 3 — Bot / Conversational assistant
**Repo:** Telegram bot + LangChain agent (`main.py`, `apps/agent/src/agent/core_langchain.py`)

| # | Technical task | Linked HU | Definition of "Done" |
|---|---|---|---|
| 3.1 | Design and register the `check_availability(agent_id, from, to)` tool, calling `GET /agents/{id}/slots` | HU-22 | Given "quiero agendar", the agent returns real (not invented) time slots in the Telegram conversation |
| 3.2 | Resolve the mapping from Telegram `chat_id` → `lead_id` / `agent_id` in Homelitics (check whether HU-21 already partially solved this against the catalog) | HU-22, HU-21 | The same Telegram user always resolves to the same lead, with no duplicates |
| 3.3 | Design and register the `book_appointment(lead_id, agent_id, slot)` tool, calling `POST /leads/{id}/appointments` | HU-22 | Appointment created from the chat appears in the backend with the same format as one created from the app (AC4 of HU-22) |
| 3.4 | Handle the "no availability in the requested range" case: widen the range and propose alternatives instead of failing (AC3 of HU-22) | HU-22 | Manual test: ask for a taken slot, the bot responds with nearby alternatives, not an error |
| 3.5 | Handle the `409` from `ENFORCE_AVAILABILITY`, if it applies (per what L1 confirms in 1.4) | HU-22 | The bot doesn't break or leave the conversation in an inconsistent state after a slot is rejected |
| 3.6 | *(Conditional — only if L2 doesn't reach 2.5)* Capture the post-visit survey via Telegram, reusing `POST /appointments/{id}/feedback` | HU-14 | Survey triggers automatically to the bot after the visit and the feedback persists |
| 3.7 | Fix the pending test bug (`test_handle_turn_history_per_client`), which accesses `.conversation_history` instead of `.conversation_store` — already flagged as an E6 bug, pending since Sprint 2 | HU-21 (retroactive closure) | Test passes against `.conversation_store`; the GitHub Issue is closed |

---

## Day-by-day plan

| Day | Line 1 | Line 2 | Line 3 |
|---|---|---|---|
| 1 | 1.1, 1.4 | 2.0 | 3.7, design of 3.1/3.3 |
| 2 | 1.2 (start) | 2.6 (validate with L1) | 3.2 |
| 3 | 1.2 (close) | 2.1 | 3.1 (against real data) |
| 4 | 1.3 | 2.2, 2.3 | 3.3 |
| 5 | 1.5 (partial) | 2.4 | 3.4, 3.5 |
| 6 | Decision: if HU-14 isn't at 2.5 → activate 3.6 | 2.5 (if reached) | — |
| 7 | All → joint smoke test (validates 1.5, AC4 of HU-22, full chain) | | |

---

## Cross-line dependencies (risk to watch)

- **2.1 blocks on 1.1** — the slots grid is only trustworthy once L1 confirms existing appointments are actually discounted from `/slots`.
- **2.6 blocks on 1.4** — `ENFORCE_AVAILABILITY`'s real value changes whether 2.1/3.1 need to handle a `409` on out-of-availability bookings.
- **3.1 blocks on 2.6** — same contract-validation dependency, mirrored on the bot side.
- **3.6 is conditional on 2.5** — a single feature (post-visit feedback) has two possible owners depending on which line has slack by Day 6; whoever finishes first should flag it in the team channel immediately, not on Day 6 itself.
- **AC4 of HU-22** (app and bot must produce identical backend appointments) is the sprint's de facto integration test — both 2.2 and 3.3 should be validated together, not independently, before either is marked Done.