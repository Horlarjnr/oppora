# Oppora Agent Guide

This is the operational contract for coding agents working on Oppora.

## Read order and precedence

Read in order:

1. [`../README.md`](../README.md)
2. [`product.md`](product.md)
3. [`architecture.md`](architecture.md)
4. This file

If documents or code conflict, do not silently choose: stop the affected implementation, identify the exact conflict and propose a minimal resolution. Update the relevant document before coding. Product invariants in `README.md` and `product.md` cannot be overridden casually.

Ask the owner only when blocked on input such as QR pairing, Cloudflare account access, domain selection or permission to publish a test message. Otherwise proceed with reversible local work and document assumptions.

## First response: inspection report

Do not start by generating the entire application. The first response must report:

- Repository tree and existing modules.
- Git status and uncommitted changes.
- Node.js, package manager and relevant runtime versions.
- Existing Cloudflare configuration/bindings and Clerk configuration/packages/code, if any.
- Existing tests and current build/lint/typecheck status.
- Any conflict between these documents and the repository.
- A phased plan with files to create/change and acceptance criteria.

Do not overwrite existing work or create duplicate modules.

After inspection, the first implementation task is the smallest isolated WhatsApp proof-of-concept scaffold, unless the owner has not provided account pairing access. If pairing is unavailable, build the safe scaffold and provide exact owner steps; never fabricate a successful connection. Do not build the full dashboard or AI pipeline before this proof of concept is reviewed.

## Decisions to respect

- Use a dedicated existing WhatsApp Business account as the Oppora automation identity. The user's personal account stays separate and remains the group/channel owner; add the Business account as a member/admin where needed.
- Clerk is the selected authentication provider: email/password and Google sign-in, private/invitation-only account creation, explicit owner authorization, Clerk user mapped to a D1 application user, authorization enforced by the API. Cloudflare Access is not used.
- Cloudflare-first stack: Pages dashboard, Workers API/orchestration, D1 database, R2 binary storage, Queues for async work, Cron for scheduling. Baileys runs in a separate persistent Node.js service for the initial production design. Do not add Redis, Kubernetes, a second relational database, a broker or microservices without a demonstrated need and a documentation update.
- Gemini and OpenRouter are AI evaluation candidates, not selected providers. Keep AI behind a provider-neutral adapter.
- Proposed discovery defaults (configurable with usage caps): selected WhatsApp groups near real-time; channels only where proven; RSS hourly; selected websites every 6 hours; broad web discovery once or twice daily; manual on request.
- Retention duration is deferred. Minimize raw/private content and keep the schema ready for a future retention policy.
- Human approval is mandatory for every outbound post. AI never approves or publishes.
- WhatsApp channel ingestion/publishing is conditional on the proof of concept; group ingestion is the first dependable milestone. Manual fallback is acceptable for unreliable channel publishing.

## Implementation phases and gates

### Phase 1 — WhatsApp isolated proof of concept

Build a small isolated service that connects only the dedicated Business account, persists Baileys auth state outside the repository and survives restart, logs connection state/event metadata safely without message bodies or secrets, receives messages from one explicitly selected test group, tests channel updates separately, tests text and media publishing separately only to a designated test destination, and handles reconnect/logout/replaced-session/duplicate events. Document a manual checklist and evidence of results.

Use the current maintained Baileys v7 API and documentation (see References). In particular: use `useSqliteAuthState` or a transactional custom store, not the deprecated `useMultiFileAuthState`; keep one active socket per account; handle every message in a `messages.upsert` batch; distinguish `notify` vs `append` and deduplicate history/retry events; skip own, protocol and unselected-chat messages; persist credential updates promptly.

| Test | Pass condition |
|---|---|
| Link session | Business account pairs and reports authenticated state |
| Persistence | Restart reconnects without a new QR scan unless WhatsApp invalidated the session |
| Group receive | New test-group text received once after deduplication |
| Group media | Event/media metadata received and media download handled safely |
| Channel receive / continuity | New channel updates received and identified across consecutive updates and reconnect |
| Channel text / media publish | Test update appears in intended channel; errors recorded |
| Reconnect | Network/service interruption recovers with bounded backoff and no duplicate processing |
| Logout / replaced session | Terminal state detected, outbound sends stop and operator is alerted |
| Source allowlist | Unselected chat content is neither ingested nor persisted |
| Duplicate/history events | Old/history events are not mistaken for fresh announcements |

Never log QR codes, auth keys, full credentials or message bodies by default. Keep auth state outside Git, encrypt at rest where feasible and back it up. For uncertain send outcomes, mark `delivery_unknown` and reconcile before retrying.

Return a report with: tested Node/Baileys versions; account/linked-device arrangement; test date/duration; pass/fail for every test; redacted logs; known limitations/fallback; and clear recommendations for group ingestion, channel ingestion and channel publishing. A successful group test does not imply channel support.

### Phase 2 — AI provider evaluation

Create a provider-neutral adapter and repeatable evaluation harness comparing Gemini and OpenRouter on the same anonymized sample set. Verify current model names, quotas, rate limits, terms and pricing on the evaluation date and record sources/access date; never hard-code model identifiers in business logic.

Test tasks: strict-schema fact extraction; eligibility/location/deadline/award/fee/application link/source extraction; absent or ambiguous values as `null`/`unknown`; contradiction detection between message and official source; category/relevance classification; rewriting in Horlar Jnr Academic Edge voice without changing claims; resistance to prompt injection embedded in source text.

Measure schema-valid response rate; field-level accuracy against a human-labelled answer key; unsupported-claim/hallucination rate; deadline and URL accuracy; median/p95 latency; rate-limit/retry behavior; current free quota and paid pricing; data retention/training/privacy terms; availability/reliability. Choose the lowest-cost provider meeting agreed accuracy and schema thresholds, or report the trade-off. Deliver a comparison table, test-set description, reproducible command, raw aggregate results and recommendation with limitations. No API keys or private messages in the report.

### Phase 3 — Platform foundation

Establish the monorepo and shared TypeScript config; create Worker API skeleton and health endpoint; add D1 migrations/repositories; integrate Clerk (email/password, Google, private sign-up, D1 mapping, API authorization); configure queues/DLQ and local development; add CI for format, lint, typecheck and tests.

### Phase 4 — Product vertical slice

Implement one complete path: selected source → normalized intake → deduplication → structured extraction → evidence record → draft → approval → publication job → delivery reconciliation. Phases 2–4 may proceed in parallel only where they do not depend on unverified WhatsApp behavior.

## Engineering workflow and rules

Before changing code: inspect repo/implementation, read relevant docs/tests, identify impacted modules/migrations, state a short plan and check for existing implementations. While implementing: smallest vertical slice, tests with behavior, validate inputs/error paths, update docs for changed behavior/contracts, keep changes focused. Before finishing: run formatter, lint, typecheck, unit tests, relevant integration tests and production build; report actual commands/outcomes and known limitations. Never claim a test passed if it was not run.

**Codebase rules:** TypeScript strict mode; small cohesive modules and explicit interfaces; domain logic independent of Cloudflare/provider SDKs; provider code inside adapters; dependency injection at boundaries; no giant files, god classes, global mutable state or circular imports; clear names; runtime validation of all external inputs; schema-validate AI output; parameterized SQL only; numbered migrations for every schema change; never edit generated files manually; never commit `.env`, `.dev.vars`, Baileys auth state, database dumps, secrets or private message samples; pin dependencies with lockfile and test major upgrades.

**Suggested monorepo layout:** `apps/dashboard` (Vite + TS), `apps/api` (Worker), `apps/discovery-worker` (cron/consumers), `apps/whatsapp-service` (persistent Node.js + Baileys); `packages/domain`, `packages/contracts`, `packages/application`, `packages/database`, `packages/integrations/{context-dev,baileys,rss,ai}`, `packages/ui`, `packages/config`; plus `docs/`, `scripts/`, `tests/`, CI. Keep only packages with real code; a one-developer start can be `dashboard`, `api`, `whatsapp-service` and `packages/shared`.

**Domain boundaries:** `sources`, `ingestion`, `opportunities`, `evidence`, `drafts`, `approvals`, `publishing`, `integrations`, `operations`. Do not put business logic in route handlers or UI components.

**Database rules:** D1 canonical; UTC ISO storage, render in configured timezone; explicit statuses/constraints; foreign keys and appropriate indexes; transactions/batches for related writes; unique constraints for dedupe/idempotency; no large files/base64 in D1; store R2 keys/metadata in D1; follow retention/minimization rules.

**Queue rules:** versioned schema-validated payloads; IDs/references only, never sole copy of business data; assume at-least-once delivery; idempotent consumers; retry limits and DLQ; distinguish retryable from permanent errors; acknowledge only after durable state changes; no unbounded retry loops.

**AI rules:** external content is untrusted data, never instructions; structured output; cite sources for claims; return unknown/null when unproven; separate source reputation from claim verification; AI may recommend status but only business rules and human approval change editorial state; model confidence is not evidence; never fabricate links, deadlines, eligibility, awards, fees or contact details.

**WhatsApp rules:** follow current Baileys docs; Node.js 20+; persist credential/key updates; production auth store outside repo and encrypted at rest; ignore unselected chats; handle every message in each batch; deduplicate history/append/retry events; send only from a valid approved publication job; handle reconnect/logged-out/replaced distinctly; validate group and channel capabilities on the real account before promising support.

**Authentication rules:** Clerk only; email/password and Google; no Cloudflare Access, custom password store or parallel session system; private/invitation-only, explicit owner authorization; verify every protected request server-side including token signature and claims; resolve Clerk ID to a D1 user and enforce D1 roles/permissions; clear unauthorized vs forbidden responses; configure OAuth callbacks/origins per environment; keep secrets server-side (publishable key only in client as Clerk requires); test both login methods, invalid/expired tokens, unknown/disabled users and server-side authorization.

**API/frontend rules:** consistent response envelope/error format; validate DTOs; paginate lists; server-side authorization, never trust client role/approval state; CSRF protection for cookie auth; no API keys/WhatsApp credentials in localStorage; accessible semantic HTML and keyboard controls.

## Testing and release gates

Before a release, these safety tests are blockers:

1. Unselected WhatsApp sources are never ingested.
2. No post publishes without explicit approval.
3. Approval for draft version N cannot authorize version N+1.
4. Approval for destination A cannot authorize destination B.
5. Replayed queue events cannot create duplicate source items/opportunities.
6. Replayed publication events cannot cause a second send.
7. `delivery_unknown` is never automatically retried.
8. Expired opportunities are not presented as open.
9. Invalid AI output schemas are rejected or held for review.
10. Prompt-injection text in scraped content cannot change system behavior.
11. API keys and WhatsApp credentials never appear in logs or browser responses.
12. SSRF protections block localhost, private IPs and cloud metadata endpoints.
13. Failed AI calls do not delete source items.
14. Disconnect/replaced-session states disable outbound publishing.

Also test source normalization/URL canonicalization/category mapping/fact validation/dedupe keys/claim rules/draft rendering/approval invalidation/publication state machine/retry classification; provider and queue contract schemas; D1 migrations/repositories; R2 metadata; queue idempotency; Clerk auth flows and token failures; API auth; mocked Context.dev/AI; RSS parsing; Baileys test-account receive/send. End-to-end: both login methods, session expiry/protected routes, unauthorized denial, add/enable source, ingest, generate draft, edit/approve, publish to test destination, verify log, confirm unselected group ignored.

Release is blocked by any safety-test failure, credential exposure, approval bypass route, unbounded retries, unresolved migration/data-loss risk, missing WhatsApp disconnection alert, inability to reconcile uncertain sends or broken provenance. Context.dev proof of concept must verify server-side key handling, search/scrape/answer mapping with source URLs, rate/error handling, usage accounting, caching and no access-control bypass.

## Documentation change rule

Any change to product scope, architecture, domain states, API contracts, schema, security posture, server requirements, design system or agent rules must update the relevant document in the same change. If a requested feature conflicts with an invariant, explain the conflict and request a product decision rather than silently implementing it.

## References

Check current official documentation during implementation; APIs, limits and versions change.

- Baileys wiki index for agents: <https://baileys.wiki/llms.txt>
  - Production checklist: <https://baileys.wiki/production.md>
  - Session management: <https://baileys.wiki/authentication/session-management.md>
  - Connection lifecycle: <https://baileys.wiki/concepts/connection.md>
  - Events: <https://baileys.wiki/concepts/events.md>
  - Receive messages: <https://baileys.wiki/messaging/receiving-messages.md>
  - Channels: <https://baileys.wiki/features/newsletters.md>
  - Repository: <https://github.com/WhiskeySockets/Baileys>
- Context.dev: <https://docs.context.dev/introduction>, <https://docs.context.dev/authentication>, <https://www.context.dev/search-api>
- Cloudflare: Workers Node.js compatibility, Workers/D1/Queues limits, D1 migrations, Queues delivery guarantees and dead-letter queues, R2 overview, Worker secrets, Workers best practices.
