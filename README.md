# Zach Collins

I build software for contractors and use it in the field. I run Evening Glow, an outdoor lighting company in Kentucky. I built [LightDeck](https://www.lightdeck.tech/try) to turn a site photo, fixture choices and my own prices into a proposal. I’ve used my own software to put together proposals, including one for a stadium job I closed for over $30,000.

[Compare two sample quotes](https://www.lightdeck.tech/try) · [Read the developer guide](https://aroundlex.com/developers) · [Explore the system design](https://github.com/ZCOLLINSKY/lightdeck-architecture)

## A customer paid. Why didn’t the receipt arrive?

I would start with two questions. Did the payment update commit? If it did, which follow-up tasks are still pending?

In the [LightDeck payment design](https://github.com/ZCOLLINSKY/lightdeck-architecture#money-path), a worker claims a Stripe event for a limited time. That lets another worker tell whether the event is finished, still being handled or ready to pick up again.

The same update that marks the invoice paid also records the pending work. If a worker stops there, the next one can find the unfinished task. The [event claim](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-16-stripe-event-claims.sql#L108-L138), [invoice outbox](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-15-invoice-effect-outbox.sql) and [follow-up leases](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-17-invoice-effect-lease.sql) cover different parts of that recovery.

## What else can you inspect?

| Question | Where to look |
| --- | --- |
| What if a proposal saves but the connection drops? | [PostgreSQL function](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-16-proposal-create-idempotency.sql#L93-L143). A retry with the same account and request ID gets the original token. Two edits with different IDs can target the same version. The second lock serializes the edits so the function can reject a second successor. |
| Who controls a quote? | [AI design](https://github.com/ZCOLLINSKY/lightdeck-architecture#ai-boundary) and [agent guide](https://www.lightdeck.tech/agents). Models can suggest a layout. The contractor sets prices and approves sending. |
| How do I check a release? | [Browser and API checks](https://github.com/ZCOLLINSKY/lightdeck-architecture#tests-and-gate) and [rollback guide](https://github.com/ZCOLLINSKY/lightdeck-architecture/blob/main/docs/incident-rollback.md). Verify the serving version and check for a database change before reverting code. |
| How can a developer verify a date? | In [one live Around Lex event](https://aroundlex.com/api/v1/events?limit=1), compare `occurrences` and `checkedAt`. Follow `source` to the original listing. [OpenAPI schema](https://aroundlex.com/api/v1/openapi.json) · [MCP setup](https://github.com/aroundlex/mcp). |

## How I work

I use JavaScript and PostgreSQL for LightDeck, TypeScript for Around Lex and [Bourbon Daybook](https://bourbondaybook.com/), and Python for internal automation. I define requirements, use coding agents for implementation, review the changes and decide what ships.

I’m a U.S. Army veteran. Leading freight shifts of 30–50 people taught me to leave the next person enough information to pick up an unfinished job.

The application code stays private. The public [architecture notes](https://github.com/ZCOLLINSKY/lightdeck-architecture) are dated snapshots. The [SQL repository](https://github.com/ZCOLLINSKY/supabase-production-patterns) explains which migrations have deployment records.

[Portfolio](https://zachcollins.me/) · [LinkedIn](https://www.linkedin.com/in/zachcollins-ky/) · [Usage limits](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-16-durable-rate-limit-ledger.sql) · [Database permissions](https://github.com/ZCOLLINSKY/supabase-production-patterns/blob/main/sql/2026-07-16-public-schema-lockdown.sql)