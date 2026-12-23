# ArabBot Studio

**Multi-tenant, Arabic-first AI agent platform for WhatsApp Business, built for how MENA customers actually write.**

> **Source code is private.** This repository is a project showcase. A public product tour is linked below, and a code walkthrough is available on request.

## Problem

Businesses across MENA run sales and support on WhatsApp, where customers mix Modern Standard Arabic with Egyptian, Gulf, and Levantine dialects, English, and Arabizi. Generic chatbot builders assume clean MSA input, single-tenant deployments, and English-first flows. The result is brittle intent detection, unsafe replies, no clear path to a human agent, and operational tooling that does not fit how small teams work.

## Solution

ArabBot Studio is a multi-tenant SaaS workspace for building, testing, and operating WhatsApp AI agents end to end:

- Configure bots and test the full pipeline in a live sandbox before going live.
- Understand dialectal Arabic through normalization and intent routing.
- Ground replies in per-bot knowledge bases and route intents to specialist agents.
- Apply business guardrails that can block, replace, or escalate replies.
- Keep customer context in one place and hand conversations to humans when needed.
- Operate the business with workspace roles, analytics, billing, and a superadmin console.

## My role

**Founder & AI Engineer.** I own product direction, system architecture, and full-stack delivery:

- **Backend:** API design, data model, webhook ingestion, orchestration pipeline, multi-tenant access control, billing lifecycle, and CI.
- **Frontend:** React workspace dashboard covering bot editing, knowledge, guardrails, conversations, customers, handoffs, analytics, billing, and admin.
- **Quality:** architecture decision records, automated tests, migration checks on SQLite and PostgreSQL, dependency audits, and secret scanning.

## Key capabilities

| Area | What it does |
| --- | --- |
| Multi-tenant workspaces | Workspace isolation, role-based access, and superadmin operations. |
| Arabic & English conversation | Normalizes dialectal Arabic toward MSA and classifies intent in a single model pass. |
| Knowledge base (RAG) | Per-bot knowledge with local vector indexes, reindexing, and retrieval-grounded replies. |
| Specialist agents | Routes intents to focused agent personas and falls back to the bot's main persona. |
| Guardrails | Tenant-defined rules for blocked content, replacement replies, and human escalation. |
| Customer context | Customer profiles, tags, notes, and conversation history supplied as context to replies. |
| Human handoff | Escalation queue where agents can review conversations and reply directly. |
| Live sandbox | Tests routing, retrieval, and guardrails without creating conversations or sending messages. |
| Channels | WhatsApp Business Cloud API, with additional social and web-widget channels in the codebase. |
| Billing & operations | Paddle, Paymob, and manual bank/InstaPay approvals; plan limits; analytics; admin console. |

## Tech stack

- **Backend:** Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2 (async), Alembic, PostgreSQL 16 (SQLite for local development and tests), Redis.
- **AI & retrieval:** Google Gemini for generation and embeddings, LangChain Core, FAISS.
- **Security:** JWT access tokens with HttpOnly refresh cookies, bcrypt password hashing, workspace-scoped RBAC, encrypted tenant credentials, and linear-time RE2 for tenant-supplied patterns.
- **Frontend:** React 19, TypeScript, Vite, React Router, Tailwind CSS 4, Lucide icons, Framer Motion, Recharts.
- **Delivery:** Docker (multi-stage, non-root), Render blueprint, Cloudflare Workers for the frontend, GitHub Actions CI (`pip-audit`, frontend dependency audit, Gitleaks, tests, and migration checks).

## Architecture

```mermaid
flowchart LR
  subgraph Channels["Customer channels"]
    WA["WhatsApp Business Cloud API"]
    OM["Additional social and web channels"]
  end

  subgraph Product["ArabBot Studio"]
    UI["React workspace dashboard<br/>bots · knowledge · guardrails · conversations · billing · admin"]
    API["FastAPI backend<br/>REST API · webhooks · auth · RBAC"]
    ORCH["Message orchestrator<br/>dialect-aware intent routing · specialist agents · guardrails"]
    KB["Knowledge retrieval<br/>per-bot RAG"]
  end

  subgraph Data["Data layer"]
    PG[("PostgreSQL")]
    RD[("Redis")]
    VS[("FAISS vector indexes")]
  end

  subgraph Models["Model layer"]
    GM["Google Gemini<br/>generation + embeddings"]
  end

  subgraph Billing["Billing"]
    PAY["Paddle · Paymob · manual approvals"]
  end

  WA --> API
  OM --> API
  UI --> API
  API --> ORCH
  ORCH --> KB
  KB --> VS
  KB --> GM
  ORCH --> GM
  ORCH --> PG
  ORCH --> API
  API --> PG
  API --> RD
  PAY --> API
```

### Message path

1. A customer message arrives through a channel webhook and is verified and deduplicated before being queued for background processing.
2. The orchestrator loads the bot, workspace, and customer context, then normalizes the message and classifies intent.
3. The matching specialist agent (or the bot's default persona) is selected. When knowledge is relevant, the knowledge service retrieves the best-matching chunks from that bot's vector index.
4. The model produces a reply, which passes through tenant guardrails before delivery. Rules can block, replace, or escalate the response.
5. Approved replies are sent back through the channel; escalated conversations are placed in the human handoff queue.

## Engineering challenges & decisions

- **Dialect before intent.** Arabic dialect variation breaks naive keyword or MSA-only routing. Normalization and classification are combined into a single fast model call, avoiding a second LLM round-trip while still yielding structured routing data.
- **Tenant isolation by construction.** Every workspace resource is workspace-scoped, mutating configuration requires an admin role, and provider credentials are encrypted at rest. Multi-tenancy is enforced in shared middleware and access helpers rather than in individual screens.
- **Webhook reliability.** Messaging platforms retry slow webhooks. The app acknowledges quickly after verification, deduplicates inbound message IDs, and moves the AI pipeline to background tasks.
- **Local-first retrieval, deliberate upgrade path.** Each bot gets its own FAISS index for low-latency, low-ops retrieval in a single-worker deployment. The architecture keeps the retrieval boundary explicit so it can move to a shared vector database when horizontal scaling requires it.
- **Treat model input and output as untrusted.** Inbound messages, customer context, and retrieved chunks are delimitated as data; guardrails evaluate generated replies; tenant-supplied patterns use a linear-time regex engine to avoid catastrophic backtracking on the event loop.
- **Billing needs the same rigor as auth.** Provider webhooks are signature-verified with replay protection, checkout sessions are bound server-side, and a lifecycle loop handles grace periods and plan downgrades.
- **Documented decisions.** Architecture Decision Records capture the reasoning behind the stack, tenancy model, guardrails engine, billing, and security hardening.

## Verification

- **CI:** GitHub Actions runs backend tests, Alembic migrations on SQLite, upgrade and downgrade checks on PostgreSQL 16, frontend lint with zero warnings, Vitest tests, type-check and production build, dependency audits, and a Gitleaks secret scan.
- **Tests:** 100+ test modules across the pytest backend and Vitest frontend suites, plus billing end-to-end scenarios.
- **Design record:** 25 architecture and design decision records under `docs/decisions`.
- **Evaluation harness:** the repo includes an evaluation script for intent accuracy, retrieval recall, and latency. Its latest checked-in smoke run (10 queries over an 8-document corpus) recorded 10/10 intent matches and 9/9 Recall@5; this is a small smoke check, not a production benchmark.

## Status

**Active development.** The codebase, test suites, and evaluation harness continue to evolve. Source code is private and available for a guided walkthrough on request.

- **Product tour:** https://arabbot-studio-fe.aiorg1.workers.dev

## Contact

**Ahmed Elsayed** — AI Engineer, Cairo, Egypt. Open to UAE relocation and remote roles.

- Email: ahmedgabal994@gmail.com
- LinkedIn: https://www.linkedin.com/in/ahmed-gabal-09a8b32a3
- GitHub: https://github.com/AHMEDGabal1

---

*WhatsApp is a trademark of Meta Platforms, Inc. This project is independent and not affiliated with or endorsed by Meta.*
