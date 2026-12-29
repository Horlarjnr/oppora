# Oppora — Project Documentation

**Working product name:** Oppora  
**Product owner:** Horlar Jnr Academic Edge  
**Tagline:** Discover opportunities. Share possibilities.  
**Status:** Pre-implementation specification  
**Last updated:** 2026-12-29

Oppora is an opportunity-intelligence and publishing platform. It discovers relevant opportunities from selected WhatsApp groups/channels, web search and scraping, official websites, and RSS feeds; normalizes and deduplicates them; gathers evidence; prepares branded drafts; and routes every draft through a controlled editorial workflow before publication.

## Read this documentation in order

1. [`product.md`](./product.md) — product scope, users, requirements and success measures.
2. [`architecture.md`](./architecture.md) — system boundaries, components, data flow and technology decisions.
3. [`data-model.md`](./data-model.md) — entities, relationships, lifecycle and data rules.
4. [`api-contracts.md`](./api-contracts.md) — service interfaces and event contracts.
5. [`design.md`](./design.md) — dashboard information architecture, interaction patterns and visual system.
6. [`security-privacy.md`](./security-privacy.md) — security, privacy, consent and operational safeguards.
7. [`server-requirements.md`](./server-requirements.md) — hosting and resource requirements.
8. [`deployment.md`](./deployment.md) — environments, configuration and release process.
9. [`testing-and-release.md`](./testing-and-release.md) — test strategy and acceptance gates.
10. [`discovery-sources.md`](./discovery-sources.md) — discovery integrations and source policy.
11. [`decisions.md`](./decisions.md) — architectural decisions and unresolved decisions.
12. [`agent.md`](./agent.md) — mandatory instructions for coding agents.

## Non-negotiable product invariants

- All source types feed one canonical opportunity pipeline.
- All outbound posts use one publication workflow.
- Human approval is required for every post in the initial release, including opportunities assessed as verified.
- AI assessments are recommendations, not proof of truth.
- An opportunity is not considered verified merely because several groups repeat it.
- Every published claim must be traceable to one or more source records.
- Never publish private conversations, personal contact details, or content from a source that is not explicitly enabled.
- Never expose WhatsApp session credentials, Clerk secret keys or provider API keys to the browser.
- Never send a WhatsApp post twice because a queue message was redelivered.
- A failed discovery or AI job must not delete the original collected content.
- Do not implement speculative features outside the MVP without updating the product and architecture documents first.

## Current architecture decision

Use Clerk for managed authentication (email/password and Google sign-in); keep the MVP private/invitation-only and enforce authorization in the API. Cloudflare Access is not used.

Use a Cloudflare-first platform for the dashboard and application backend:
- Cloudflare Pages for the static dashboard.
- Cloudflare Workers for authenticated APIs and orchestration.
- Cloudflare D1 as the canonical relational database.
- Cloudflare R2 for binary media and document objects.
- Cloudflare Queues for asynchronous processing.
- Cron Triggers for scheduled discovery.
- A small, always-on Node.js service for Baileys in the initial production design.
- Context.dev behind a provider adapter for web discovery, scraping and source-grounded research.

Do not run the production Baileys socket inside a normal request-scoped Worker. A Cloudflare-only Baileys deployment is an experiment that must pass a dedicated compatibility and long-lived-connection proof of concept before it can replace the Node.js service.

## Scope warning

This is a single-organization product for Horlar Jnr Academic Edge in its first release. Do not build multi-tenant SaaS billing, public user registration, multiple organizations, autonomous publishing, or complex role hierarchies in the MVP.


## Updated implementation handoff

Read `implementation-readiness.md` and `agent-start-here.md` before asking a coding agent to implement. The WhatsApp and AI evaluations are specified in `whatsapp-poc.md` and `ai-provider-evaluation.md`.
