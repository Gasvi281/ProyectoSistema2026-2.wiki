# Architecture

**As of 27 October 2026, the end of Sprint 7.** Three repos, one backend. The web app, the Telegram assistant and the insights assistant are all channels over the Homelitics API. None of them owns business data.

| Repo | What runs there | Hosting |
|---|---|---|
| [homelitics-crm](https://github.com/Luisrrodriguezg/homelitics-crm) | Homelitics API (FastAPI) + the database schema and its pg_cron jobs | Render free tier (`homelitics-api.onrender.com`) + Supabase |
| [homelitics-front](https://github.com/Gasvi281/homelitics-front) | Web app (Next.js): the agent and admin panel, plus the client's visit pages | AWS Amplify (`main.d3eaoc2mghs21m.amplifyapp.com`) |
| [ProyectoSistema2026-2](https://github.com/Gasvi281/ProyectoSistema2026-2) | Telegram assistant (`apps/agent`) and insights assistant (`apps/insights`), LangGraph + Gemini | Telegram: local run with a cloudflared tunnel · Insights: Render (`insights-agent.onrender.com`, manual deploys) |

## 1. The system

```mermaid
flowchart TB
    client(["Client<br/>buyer or renter"])
    agent(["Agent / TEAM_ADMIN"])

    subgraph front["homelitics-front · Amplify"]
        web["Next.js web app<br/>/entrar · board · calendar · inbox · /riesgo"]
        proxy["Server proxies<br/>/api/homelitics/* (agent session)<br/>/api/publico/* (service account)"]
    end

    subgraph bot["ProyectoSistema2026-2"]
        tg["Telegram assistant<br/>LangGraph + Gemini"]
        ins["Insights assistant<br/>read-only, TEAM_ADMIN only"]
    end

    subgraph crm["homelitics-crm"]
        api["Homelitics API<br/>FastAPI · Render"]
    end

    subgraph supa["Supabase"]
        auth["Supabase Auth<br/>JWT · JWKS"]
        db[("Postgres<br/>pii · core · events · analytics")]
        cron["pg_cron<br/>at-risk sweep hourly<br/>outbox relay every 2 min"]
    end

    telegram["Telegram"]
    gemini["Gemini API"]
    langfuse["Langfuse<br/>traces"]
    cal["Google / Outlook / iCloud<br/>calendars"]

    client --> telegram --> tg
    client -->|"visit pages"| web
    agent --> web
    web --> proxy -->|"Bearer JWT"| api
    web -->|"chat, direct from the browser"| ins
    agent -.->|"email + password"| auth
    tg -->|"bot service account + X-Agency-Id"| api
    ins -->|"the admin's own JWT"| api
    tg --> gemini
    ins --> gemini
    tg -.-> langfuse
    ins -.-> langfuse
    api -->|"transaction pooler :6543"| db
    api -.->|"verify token"| auth
    cron --- db
    api <-->|".ics feed out · busy time in"| cal
```

**How to read it:** solid arrows are requests, dashed ones are sign-in, token checks and traces. Every request to the API carries a Supabase JWT, and the API turns it into one `core.agent` row (§17 of `docs/DECISIONS.md`). Each service function then filters by that agent's agency, because there is no RLS (§1).

## 2. Who calls the API, and as whom

| Caller | Identity on the request | Can do |
|---|---|---|
| Web app, agent pages | The agent's own Supabase JWT, kept in an `httpOnly` cookie; the Next.js server proxy attaches it | Whatever the role allows: an `AGENT` sees and works their agency's leads, a `TEAM_ADMIN` also reassigns, invites and sees analytics |
| Web app, client pages | A service account (`/api/publico/*`), one agency | Read the listing and the lead, book and move the visit |
| Telegram assistant | Bot service account `ai-ramirez-plc` + `X-Agency-Id` (one login per agency since HT-10) | Scoped writes (`clients:create`, `leads:create`, `visits:request`, …), within an hourly write budget. It never owns a lead, and nothing it writes counts as an agent response. |
| Insights assistant | The admin's own JWT, forwarded by every tool | Read-only GETs on `/analytics/*`, `/leads` and `/agents`. It is refused before any LLM call unless `GET /me` says an active `TEAM_ADMIN`. |
| New agent | No identity: the public `POST /invites/inspect` and `/accept` | Redeems a one-time invite and becomes an agent of the invite's agency, with the invite's role |

## 3. New in Sprint 7: signing in by invite (HT-09, HU-16)

```mermaid
sequenceDiagram
    actor Admin as TEAM_ADMIN
    actor New as New agent
    participant Web as Web app
    participant API as Homelitics API
    participant Auth as Supabase Auth
    participant DB as Postgres

    Admin->>Web: Invite (role, optional email)
    Web->>API: POST /invites
    API->>DB: core.agent_invite (sha256 of token)
    API-->>Admin: token, shown once
    Admin-->>New: link with the token in the URL fragment
    New->>API: POST /invites/accept (token, name, email, password)
    API->>DB: lock invite row, create person + agent
    API->>Auth: create confirmed user (service-role key)
    API->>DB: bind auth_user_id, mark invite redeemed, commit
    New->>Web: /entrar with email + password
    Web->>Auth: sign in, session in httpOnly cookies
    Web->>API: GET /me
    API-->>Web: agent, agency, role
```

## 4. New in Sprint 7: the in-app inbox (HT-08)

```mermaid
sequenceDiagram
    actor C as Client
    participant Bot as Telegram assistant
    participant API as Homelitics API
    participant DB as Postgres
    participant Web as Web app
    actor A as Listing's agent

    C->>Bot: "Quiero visitar este apartamento"
    Bot->>API: POST /clients, POST /leads
    API->>DB: lead + transition + domain_event (actor = bot) + notification LEAD_ASSIGNED, one transaction
    Bot->>API: GET /agents/{id}/slots, POST /leads/{id}/appointments
    API->>DB: appointment + notification VISIT_SCHEDULED, one transaction
    loop every 60 s while the tab is visible
        Web->>API: GET /me/notifications
        API-->>Web: messages + unread_count
    end
    Web-->>A: badge, toast "Nuevo aviso…"
    A->>Web: open the message
    Web->>API: POST /me/notifications/{id}/read
```

Only the bot or a TEAM_ADMIN triggers a message, and never for their own action. Messages hold ids only; names are joined on read, so right-to-erasure still works. Admins see every agency message at `GET /notifications`, and viewing it marks nothing read.

## 5. New in Sprint 7: the insights assistant (HU-18)

```mermaid
sequenceDiagram
    actor Ad as TEAM_ADMIN
    participant Web as Web app
    participant Ins as Insights assistant
    participant API as Homelitics API
    participant G as Gemini

    Ad->>Web: question in the floating panel
    Web->>Web: Server Action tokenInsights() hands the token to a TEAM_ADMIN only
    Web->>Ins: POST /insights/chat (Bearer, message, conversation_id)
    Ins->>API: GET /me (the gate, before any LLM call)
    API-->>Ins: role TEAM_ADMIN, active
    Ins->>G: question + tool definitions
    G-->>Ins: tool calls
    Ins->>API: GET /analytics/funnel, /analytics/north-star, /leads, …
    API-->>Ins: rows from analytics.* views
    Ins->>G: tool results
    G-->>Ins: answer in Spanish
    Ins-->>Web: reply (markdown) + sources[] + conversation_id
```

The browser calls the service directly, because Amplify's server functions time out before the answer, which can take up to 60 s. The token is the one exception to "the token never reaches the browser": a Server Action hands it out only to a confirmed TEAM_ADMIN, and the browser keeps it in memory only.

## 6. What runs without a request

| Job | Where | Every | What it does |
|---|---|---|---|
| At-risk sweep | pg_cron (`005`) | hour | Marks leads that have gone cold and writes `lead.went_cold` events |
| Outbox relay | pg_cron (`005`) | 2 min | Publishes `events.domain_event` rows |
| Calendar import | API, on demand | 15 min cache | Reads an agent's own calendar for busy time (`PUT /me/external-calendar`) |
| Inbox polling | Web app | 60 s, visible tab only | `GET /me/notifications` |

The API holds no scheduler in production, so Render's free tier can let it sleep. The first request after idle takes about a minute, and the login screen shows a loading state meanwhile (HU-16 AC5).
