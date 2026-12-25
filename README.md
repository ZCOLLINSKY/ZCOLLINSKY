# Zach Collins

**Independent Software Engineer | Backend & full-stack • applied AI • technical operations**  
Lexington, Kentucky · U.S. Army veteran · former freight operations supervisor

I’m an independent software engineer focused on real operational problems. I have four years of coding and automation experience independently and on the job, including 2+ years of hands-on independent software engineering. I use AI coding agents in my workflow, and I take responsibility for product decisions, architecture, review, and release validation.

## Start here: inspect my work

| If you want to see... | Open this | What it demonstrates |
|---|---|---|
| A real, customer-facing product | [LightDeck sample workflow](https://www.lightdeck.tech/try) | Field capture, measurement, pricing, customer approval, invoicing. Free open beta; sample is fictional and requires no account. |
| How I design and review a backend | [LightDeck architecture and CI](https://github.com/ZCOLLINSKY/lightdeck-architecture) | Serverless application architecture, decisions, AI ownership boundaries, test strategy and release runbooks. Dated public extract, not current full private source. |
| Actual database design and SQL | [PostgreSQL production patterns](https://github.com/ZCOLLINSKY/supabase-production-patterns) | Transaction workflows, repeat-safe writes and durable receipts. Each sample retains its documented implementation status; not all migrations have a production receipt. |
| Live typed API and developer documentation | [Around Lex developers](https://aroundlex.com/developers) | REST/OpenAPI, source-checked data, explicit uncertainty, pagination and read-only MCP. |
| A national data application | [Bourbon Daybook](https://bourbondaybook.com/) | Next.js, React and TypeScript, date-aware planning, structured data and source provenance. |

## Engineering work you can inspect directly

| Problem | Approach | Public evidence |
| --- | --- | --- |
| A request can retry after losing its response | Repeat-safe proposal creation | [Idempotent proposal creation](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-16-proposal-create-idempotency.sql) |
| Serverless workers need a shared usage limit | Atomic PostgreSQL usage ledger | [Rate-limit RPC](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-16-durable-rate-limit-ledger.sql) |
| Webhooks can arrive concurrently or be retried | Bounded event claims and durable completion state | [Webhook claims](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-16-stripe-event-claims.sql) |
| A crash can happen after state is committed | Record pending effects alongside the state change | [Outbox pattern](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-15-invoice-effect-outbox.sql) |
| AI output must not silently become business truth | Structured facts, constrained proposals, validation and human review | [AI architecture decisions](https://github.com/ZCOLLINSKY/lightdeck-architecture/blob/main/docs/ai-runtime-architecture.md) |

| Database access must stay scoped | Explicit grants, row-level security and constraints | [Database access boundaries](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-16-public-schema-lockdown.sql) |

The SQL and architecture samples are dated public extracts. Each retains its implementation status; a design sample is not proof of a current production deployment.

## How I work

- **Backend and integrations:** Python, JavaScript/TypeScript, Node.js, REST, SQL, PostgreSQL/Supabase, serverless and webhooks.
- **Quality and delivery:** Git/GitHub, GitHub Actions, Playwright, API contracts, Vitest and independent review. LightDeck's release process uses desktop, phone and tablet acceptance and tracks failures and skips explicitly rather than equating a green check with readiness. Familiar with Grafana Labs and Sentry.
- **AI engineering:** Claude Code, Codex, LLM APIs, structured outputs, tool workflows, human review and evaluation. Around Lex and Daybook have a 2,000-case synthetic evaluation corpus, not 2,000 verified production successes.
- **Operations and customers:** Ran 30–50-person freight shifts at UPS Freight/TForce Freight and own [Evening Glow](https://www.eveningglowllc.com/), the field-service business that inspired LightDeck. I used my software to prepare a proposal for a $30,000+ stadium job. I understand the operational consequence of inaccurate or incomplete software.

## About the repositories

Core product repositories and internal agent dashboards remain private. Public samples are intentionally curated, with customer data, credentials and private project material excluded. I can explain the system and my own contributions, including how AI assistance is verified. A sample is not evidence of a specific migration having shipped unless its documented receipt confirms it.

[Personal website](https://zachcollins.me/) · [LinkedIn](https://linkedin.com/in/zachcollins-ky) · [GitHub](https://github.com/ZCOLLINSKY)
