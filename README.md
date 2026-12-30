# Oppora

Oppora is an opportunity-intelligence and publishing workspace for **Horlar Jnr Academic Edge**.

It discovers scholarships, admissions, internships, hackathons, fellowships, grants, courses, conferences and competitions from selected WhatsApp groups/channels, public web sources, official websites and RSS feeds. It turns them into one canonical opportunity, attaches evidence, prepares a branded draft, and publishes only after a human approves the exact draft and destination.

**Status:** Starting point for implementation. No application code exists yet.
**Scope:** One organization, one administrator, one WhatsApp account, one or two publishing destinations.

## Documentation

Read in order:

1. [`docs/product.md`](docs/product.md) — what Oppora does, who it is for, UX, rules and MVP acceptance.
2. [`docs/architecture.md`](docs/architecture.md) — system design, data model, contracts, security, deployment and operations.
3. [`docs/agent.md`](docs/agent.md) — how coding agents work on the repo, implementation phases, proof-of-concept gates and references.

If a document conflicts with code or another document, stop and resolve it before implementing. Product invariants below cannot be overridden.

## Non-negotiable invariants

- All source types feed one normalized ingestion pipeline and one canonical opportunity model.
- Every outbound post uses one editorial workflow and requires explicit human approval of the exact draft version and destination set in the MVP.
- Editing an approved draft invalidates its approval.
- AI output is a recommendation, not proof; AI cannot approve, publish or mark an opportunity verified.
- Repeated reports do not make a claim true. Every published claim must trace to source evidence.
- Only explicitly selected WhatsApp sources may be monitored; only explicitly configured destinations may receive posts.
- Never publish private conversations, personal contact details or content from a disabled source.
- Never expose Clerk secret keys, provider API keys, WhatsApp session credentials or service tokens to the browser, logs or Git.
- Never send a WhatsApp post twice. Assume at-least-once delivery and use idempotency keys and explicit state transitions.
- A failed discovery, AI or delivery attempt must never delete the original collected source record.
- Uncertain send outcomes are `delivery_unknown`; reconcile or manually confirm before retrying.
- Do not add speculative features outside the MVP without updating these documents first.

## Current technical direction

| Area | Direction |
|---|---|
| Dashboard | Static TypeScript app (Vite) on Cloudflare Pages |
| API & orchestration | Cloudflare Workers |
| Canonical database | Cloudflare D1 |
| Binary storage | Cloudflare R2 |
| Async jobs | Cloudflare Queues with retries and DLQ |
| Scheduling | Cloudflare Cron Triggers |
| WhatsApp | Persistent Node.js service using maintained Baileys v7; never a request-scoped Worker |
| Web discovery | Context.dev behind a provider adapter |
| AI | Provider-neutral adapter; Gemini and OpenRouter are candidates pending evaluation |
| Authentication | Clerk with email/password and Google sign-in; private/invitation-only; API enforces authorization in D1 |
| Cloudflare Access | Not used |

The production Baileys socket runs outside Workers. A Worker/Durable Object deployment requires a documented long-lived compatibility proof of concept first.
