# Zach Collins

**Builder of things · Owner, [Evening Glow](https://www.eveningglowllc.com/) · Software Developer**

I’m Zach. I own and operate Evening Glow, a premium outdoor lighting and audio design and installation business in Central Kentucky. I’m also a software developer. Some of what I build comes straight out of the work I do at Evening Glow. I’ve used my own software to put together proposals, including one for a stadium job I closed for over $30,000.

## LightDeck

LightDeck brings property photos, fixture plans, contractor-set pricing, and proposal preparation into one workflow. I work across product requirements, application logic, database design, automated testing, and release verification.

LightDeck is in a closed, founder-supported beta covering field capture and proposal, PDF and invoice drafts (scope as of September 2026).

[Product](https://www.lightdeck.tech/) · [Founder site](https://zachcollins.me/) · [Architecture](https://github.com/ZCOLLINSKY/lightdeck-architecture) · [Postgres patterns](https://github.com/ZCOLLINSKY/supabase-production-patterns)

## Engineering work you can inspect

| Problem | Approach | Public evidence |
| --- | --- | --- |
| Serverless instances need a shared usage limit | An atomic Postgres ledger records usage and checks the account limit | [Rate-limit RPC](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-16-durable-rate-limit-ledger.sql) |
| Webhooks can arrive concurrently or be retried | Bounded event claims and durable completion state | [Webhook claims](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-16-stripe-event-claims.sql) |
| A crash can happen after state is committed | An outbox records pending effects alongside the state change | [Outbox pattern](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-15-invoice-effect-outbox.sql) |
| AI output must not become business truth by accident | Structured source facts, constrained model proposals, validation, and human review | [AI architecture decisions](https://github.com/ZCOLLINSKY/lightdeck-architecture/blob/main/docs/ai-runtime-architecture.md) |
| Browser roles should not directly access application tables | Explicit grants, row-level security, and database constraints | [Database access boundaries](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-16-public-schema-lockdown.sql) |

Snapshots published September 3, 2026. Each file's header says whether it is an implemented pattern, design work or not yet verified in deployment.

## Stack and working approach

- **Application:** JavaScript, browser workflows, Vercel serverless functions.
- **Data:** Postgres on Supabase, SQL functions, constraints, indexes, and tenant-scoped data access.
- **Quality:** Playwright, API and contract tests, GitHub Actions, and release verification.
- **Applied AI:** structured context, model-output validation, human review, usage limits, and provenance.

I use AI development tools throughout the build process and take responsibility for product decisions, architecture, review, and validation. I’m particularly interested in reliable AI workflows and vertical SaaS grounded in real operational problems.

Running Evening Glow keeps me close to those problems: site visits, design decisions, pricing, installation, and customer handoffs. My background also includes Army service, logistics, and operations.

## Connect

[LinkedIn](https://www.linkedin.com/in/zachcollins-ky/) · [X](https://x.com/EveningGlow859) · [Hugging Face](https://huggingface.co/zachcollins89) · [Microsoft Learn](https://learn.microsoft.com/en-us/users/zachcollinsky/) · [zachcollins.me](https://zachcollins.me/) · [LightDeck](https://www.lightdeck.tech/) · [Email](mailto:zc@eveningglowllc.com)

Lexington, Kentucky. Open to conversations about vertical SaaS, applied AI, and software for service businesses.
