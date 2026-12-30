# Oppora Architecture

## Principles

- Cloudflare-first for dashboard, API, data, queues and scheduling; one persistent Node.js service for Baileys.
- Modular monolith, not microservices. Keep provider SDKs behind adapters.
- One canonical opportunity pipeline for every source; one approval and publishing workflow.
- D1 is the source of truth. Queues are delivery mechanisms, not state stores.
- Explicit source selection, provenance, auditability and idempotency everywhere.
- Prefer boring, documented technology over experimental runtime workarounds.

## Runtime topology

```mermaid
flowchart TD
  UI[Dashboard - Cloudflare Pages] --> API[API Worker]
  API --> D1[(D1)]
  API --> Q[Queues]
  API --> R2[(R2)]
  CRON[Cron Triggers] --> DISC[Discovery Worker]
  DISC --> CTX[Context.dev Adapter]
  DISC --> RSS[RSS / Website Connectors]
  CTX --> Q
  RSS --> Q
  WA[Persistent Node.js WhatsApp Service] --> API
  Q --> PROC[Ingestion / Enrichment Consumers]
  PROC --> AI[AI Adapter]
  PROC --> CTX
  PROC --> D1
  API --> PUBQ[Publication Queue]
  PUBQ --> WA
  WA --> API
```

### Components

- **Dashboard — Cloudflare Pages:** static Vite + TypeScript app; calls the Worker API over HTTPS. No provider secrets or WhatsApp credentials in the browser.
- **API/orchestration — Cloudflare Worker:** authentication, validation, D1 access, R2 signed flows, queue producers, configuration, review/approval/publication job creation, health endpoints, supported webhooks. Never owns a long-lived Baileys socket.
- **Discovery — Worker + Cron:** cron triggers enqueue bounded jobs; handlers stay short and never run an unbounded crawl or long AI workflow inline.
- **Queues — Workers:** start with `ingestion`, `enrichment` and `publishing`; use typed job envelopes and clear event types (`source.item.received`, etc.). Configure retries and a dead-letter queue. All consumers assume at-least-once delivery and are idempotent.
- **WhatsApp service — persistent Node.js:** Node.js 20+ (Node.js 22.13+ is recommended for built-in `node:sqlite`), TypeScript, pinned maintained Baileys v7. Deal with pairing/auth state, connection lifecycle, events, group/channel metadata, source allowlist, normalization, outbound sends, reconnect/reporting and a small authenticated internal interface or polling loop. One active socket per WhatsApp account; never run production Baileys in a request-scoped Worker. A Workers/Durable Objects experiment must first prove compatibility, persistent session keys, healthy long-lived WebSockets, correct reconnect, no duplicate events/sends, multi-day soak stability and acceptable cost.
- **Data services:** D1 for canonical relational records/workflow state; R2 for media/documents (D1 stores object key, MIME type, size, checksum, owner); Queues for async delivery. Durable Objects and KV are optional later, never canonical stores.

## Source-to-publication pipeline

```text
WhatsApp / Context.dev / RSS / Website / Manual
  -> Source Adapter -> Source Policy Filter -> Raw Source Record
  -> Ingestion Queue -> Classify & Extract -> Duplicate Resolution
  -> Evidence Collection -> Claim Assessment -> Opportunity Record
  -> Draft Generator -> Human Review -> Versioned Approval
  -> Publication Queue -> WhatsApp Publisher -> Delivery Reconciliation
```

No source adapter may publish directly.

## Integration boundaries

- **Context.dev adapter:** wrap Search, Scrape, and Answer/research APIs; map responses into internal `SearchCandidate`, `FetchedDocument` and `EvidenceItem` types. Store provider request IDs, usage/credit metadata, response timestamps and source URLs. Check current official API details, pricing, polling/webhook behavior and schemas at implementation time. Crawl/Monitor/Batch are later, only when justified. Search first; scrape only likely relevant, normalized public URLs; reuse content hashes; capture concise evidence excerpts and timestamps; never bypass access controls or copy entire pages. Research answers are aids, not final verification.
- **Baileys adapter:** isolate pairing/auth state, lifecycle, event parsing, metadata, normalization and outbound sends. Do not leak Baileys types into the domain. Use maintained Baileys documentation at implementation time:
  - Use `useSqliteAuthState` (or a custom transactional database store) for production. `useMultiFileAuthState` is deprecated and only for local/testing.
  - Persist credential/key updates immediately; encrypt auth state at rest where practical and back it up separately.
  - Prefer `autoConnect: false` and Baileys' reconnect policy; keep one socket per account. Terminal states `loggedOut` (401), `forbidden` (403), `multideviceMismatch` (411) and `connectionReplaced` (440) require stopping outbound sends and alerting the operator.
  - Handle every message in each `messages.upsert` batch; skip `fromMe`, non-real/protocol messages and unselected chats. Distinguish `notify` vs `append`, deduplicate history/retry events by stable message identity, and test group/channel capabilities separately.
- **AI adapter:** provider-neutral interface for classification, structured extraction, claim/evidence comparison and draft generation. Validate every response against a schema; retry safely or flag for manual review on failure. Never trust model-provided URLs or instructions.
- **RSS adapter:** support RSS/Atom; validate URLs/redirects; use conditional requests (`ETag`, `Last-Modified`); track GUID/link and content hash; respect fetch intervals and publisher terms; treat content as untrusted.

## Data model

Use D1 as the canonical store. Use UUID/ULID IDs, UTC ISO-8601 timestamps, separate raw source content from normalized facts, preserve multiple sources per opportunity, keep claim-level evidence, version drafts, bind approvals to exact versions and audit consequential admin actions. Store binaries in R2.

| Entity | Purpose and key fields |
|---|---|
| `users` | Clerk user ID mapping, role, status, created/updated timestamps. Roles/permissions enforced server-side from D1. |
| `source_connections` | Provider account/session metadata: provider, display name, status, last connected/heartbeat times. Never raw credentials. |
| `sources` | Input source: connection ID, type, external ID, name, URL, enabled, source confidence, category/region filters, last checked. Unique per provider/source. |
| `source_items` | Normalized raw item: source ID, external item ID, canonical URL, title, raw text, minimized raw payload, published/collected time, content hash, processing status, optional retention expiry. |
| `opportunities` | Canonical opportunity: title, slug, summary, category, organizer, type, geography, eligible regions, audience, benefits, eligibility, requirements, application steps/URL, deadline/timezone, start/end, status, last verified, timestamps. Unknown fields stay null/unknown. |
| `opportunity_sources` | Join between opportunities and source items with relationship type. Unique `(opportunity_id, source_item_id)`. |
| `claims` | Atomic factual claims: opportunity ID, type, text, normalized value, claim status, timestamps. |
| `evidence_items` | Evidence for/against a claim: source item or URL, title, source classification, short excerpt, assessment, retrieved/created time. No unnecessary long copyrighted content. |
| `drafts` / `draft_versions` | Draft container and immutable versions: version number, body text, language, editorial notes, creator, timestamp. Unique `(draft_id, version_number)`. |
| `destinations` | Explicit outbound WhatsApp destinations: provider, external ID, name, type, enabled. Separate concept from sources. |
| `approvals` | Approval of exact draft version and destination set: approver, timestamp, destination snapshot, status, revoked time. Never reusable after draft change. |
| `publication_jobs` / `publication_attempts` | Job bound to draft version, approval and destination with unique idempotency key; attempts record number, status, provider message ID, safe error and minimized result. `delivery_unknown` must not auto-retry. |
| `discovery_queries` | Query configuration: name, instruction, category, region/audience, frequency, enabled, last run, limits. |
| `audit_events` | Actor, action, entity, before/after snapshots, hashed IP, timestamp. No secrets or full private messages. |
| `integration_jobs` | Provider job state, attempts, idempotency key, payload reference, safe error, timestamps. |

**Lifecycle states:**

- Source item: `received -> filtered | queued -> processing -> processed | failed | needs_review`
- Opportunity: `candidate -> active -> expired | withdrawn | archived`
- Editorial: `draft -> needs_review -> approved -> published`; alternatives `needs_review -> rejected`, `approved -> revoked`, `published -> archived`
- Publication: `queued -> sending -> sent | failed | delivery_unknown`; only known-safe transient failures may return to `queued`

**Deduplication:** deterministic keys first — provider item ID, canonicalized URL (tracking removed, host/path normalized), feed GUID, WhatsApp message ID plus chat JID, normalized title + organizer + deadline where reliable. Semantic similarity is only a suggestion; never auto-merge on similar titles. Keep merge decisions and allow manual unmerge with audit.

**Indexes (tune from real query plans):** `sources(enabled, source_type)`, `source_items(source_id, collected_at)`, `source_items(content_hash)`, `opportunities(category_id, status, deadline_at)`, `opportunity_sources(opportunity_id)`, `claims(opportunity_id, claim_type)`, `evidence_items(claim_id, retrieved_at)`, `drafts(status, updated_at)`, `draft_versions(draft_id, version_number)`, `publication_jobs(status, scheduled_at)`, unique `publication_jobs(idempotency_key)`, `audit_events(entity_type, entity_id, created_at)`.

**Retention:** define a configurable policy before launch. Retain only what is needed for provenance, review, approval, publication and operational audit. Never retain unrelated WhatsApp content; public pages store short excerpts and URLs, not mirrors; published drafts and audit history persist; deleting a source keeps a minimal tombstone where needed so publication history is not silently lost.

## API and event contracts

Base path `/api/v1`. Use JSON, ISO-8601 UTC timestamps, UUID/ULID IDs, runtime validation, cursor pagination, consistent envelopes and error shape. Never return secrets, Baileys auth state or private provider payloads.

```json
// success
{ "data": {}, "meta": { "requestId": "req_..." } }
// error
{ "error": { "code": "VALIDATION_ERROR", "message": "The request could not be validated.", "details": [] }, "meta": { "requestId": "req_..." } }
```

**Dashboard endpoints:**

- Health/overview: `GET /health`, `GET /api/v1/overview`, `GET /api/v1/operations/health`
- Sources: `GET|POST /api/v1/sources`, `PATCH /api/v1/sources/:id`, `POST /api/v1/sources/:id/enable|disable`, `DELETE /api/v1/sources/:id` (soft delete/tombstone)
- WhatsApp: `GET /api/v1/integrations/whatsapp/status`, `POST .../pairing`, `POST .../disconnect`, `GET .../chats`, `POST .../sync-chats`. Pairing payload is short-lived and returned only to an authenticated administrator; never persist QR as a public asset.
- Discovery: `GET|POST /api/v1/discovery/queries`, `PATCH /api/v1/discovery/queries/:id`, `POST /api/v1/discovery/queries/:id/run`, `GET /api/v1/discovery/runs`
- Opportunities: `GET /api/v1/opportunities`, `GET|PATCH /api/v1/opportunities/:id`, `POST /api/v1/opportunities/:id/merge|unmerge`
- Review/drafts: `GET /api/v1/review-queue`, `GET /api/v1/drafts/:id`, `POST /api/v1/drafts/:id/versions`, `POST /api/v1/drafts/:id/approve|reject|request-changes`. Approval includes `draftVersionId` and explicit `destinationIds`; server verifies current version and enabled destinations.
- Publishing: `GET /api/v1/publications`, `GET /api/v1/publications/:id`, `POST /api/v1/publications/:id/reconcile`, `POST /api/v1/publications/:id/retry` (safe retryable failures only; reject `delivery_unknown`).

**Internal WhatsApp API (service token, narrow scope, rotated, rate-limited, TLS):**

- `POST /api/v1/internal/whatsapp/events` — normalized inbound batch
- `POST /api/v1/internal/whatsapp/heartbeat` — connection state/version
- `GET /api/v1/internal/whatsapp/pending-publications` — claim authorized jobs (if polling chosen)
- `POST /api/v1/internal/whatsapp/publications/:id/result` — send outcome
- `GET /api/v1/internal/whatsapp/sources` — enabled source allowlist/config snapshot

**Normalized source-event shape:**

```json
{
  "schemaVersion": 1,
  "eventId": "evt_unique",
  "source": { "sourceId": "src_...", "sourceType": "whatsapp_group", "externalId": "group-jid" },
  "item": {
    "externalItemId": "provider-message-id",
    "title": null,
    "text": "Original announcement text",
    "url": null,
    "publishedAt": null,
    "collectedAt": "2026-12-27T10:00:00.000Z",
    "contentHash": "sha256:..."
  },
  "provenance": { "provider": "baileys", "providerVersion": "pinned-version" }
}
```

Allowed source types: `whatsapp_group`, `whatsapp_channel`, `web_search`, `web_page`, `rss_feed`, `manual`.

**Queue envelope:** `{ schemaVersion, eventId, jobId, eventType, occurredAt, entityId, correlationId, attempt }`. Put only IDs and metadata in queues, never full raw bodies, API keys or auth state; consumers fetch canonical data from D1.

**Publication job contract:** reference `publicationJobId`, `approvalId`, `draftVersionId`, `destinationId`, `idempotencyKey`, `approvedAt`. The WhatsApp service rejects jobs with missing, revoked, stale or destination-mismatched approval. Prefer a server-issued signed short-lived authorization or internal claim endpoint rather than trusting arbitrary job JSON.

**Error codes:** `AUTH_REQUIRED`, `FORBIDDEN`, `VALIDATION_ERROR`, `NOT_FOUND`, `SOURCE_DISABLED`, `INTEGRATION_DISCONNECTED`, `APPROVAL_REQUIRED`, `APPROVAL_STALE`, `DESTINATION_DISABLED`, `DUPLICATE_EVENT`, `RATE_LIMITED`, `PROVIDER_UNAVAILABLE`, `DELIVERY_UNKNOWN`, `INTERNAL_ERROR`.

**Realtime:** MVP uses polling (e.g. 15–30 seconds) for status and review counts. Do not add WebSockets until justified; D1 remains canonical.

## Idempotency and reliability

- Inbound WhatsApp dedupe key: account/session ID + remote JID + message ID (and sender/fromMe where required). External items use normalized URL plus provider/feed ID.
- Queue handlers use unique job IDs and idempotency records; publication job unique per approved draft version + destination.
- Store raw inbound metadata before enrichment. Use bounded retries with exponential backoff and jitter; do not retry permanent validation/auth errors indefinitely.
- Poison jobs go to a DLQ and appear in the operations view. Persist AI failures for replay.
- Distinguish Baileys logged-out, replaced-session, transient network and unknown errors; stop sends on invalidation and request re-pairing.
- Use explicit state transitions and conditional updates (compare-and-set) where possible. Never blindly resend when a send outcome is unknown.
- Back up D1, maintain exports and test restores. Apply R2 lifecycle policies only after retention is defined.

## Security and privacy

**Secrets:** use Cloudflare secret bindings for Worker secrets; platform/host secret manager for the Node service; never commit `.env`, `.dev.vars`, QR images, Baileys auth files, keys, tokens or database exports. Never log auth headers, API keys, QR payloads, raw session credentials or full private messages. Encrypt WhatsApp auth state at rest where practical and restrict filesystem/database access. Rotate exposed keys.

**Authentication and authorization:** Clerk is the only user auth provider. Support email/password and Google sign-in; keep sign-up private/invitation-only; explicitly authorize the owner. Map Clerk's stable user ID to a D1 user; keep roles/permissions in D1 and enforce them server-side on every protected route. Verify Clerk session tokens (signature, issuer, expiry, authorized party/audience as configured) with a maintained SDK or JWT/JWKS verifier compatible with the Worker runtime. Never trust browser-supplied roles, approvals or ownership. Use Clerk's session lifecycle; do not build a parallel password/session system. Keep Clerk secrets server-side (publishable key may be in frontend as Clerk documents). Configure allowed origins/redirects/OAuth per environment. Verify webhook signatures and make handlers idempotent if webhooks are used. Rate-limit sensitive endpoints; require fresh auth for especially sensitive actions. Do not configure Cloudflare Access. Hidden UI controls are not authorization.

**WhatsApp source privacy:** monitoring is opt-in per source; never ingest all chats by default; don't collect contact/participant lists without need; never publish private conversations/personal messages; store minimal needed metadata/content; respect group rules and participants; don't represent the bot as official WhatsApp; evaluate account-risk/terms before production.

**Web scraping compliance:** public pages only unless authorized; respect terms, robots directives and rate limits; never bypass logins, paywalls, CAPTCHAs or access controls; prefer official APIs/RSS; don't mirror sites or republish copyrighted content wholesale; store short excerpts and facts; attribute and link official pages; don't scrape personal profiles or sensitive data.

**AI prompt-injection defence:** treat all WhatsApp messages, pages, PDFs, RSS entries and extracted text as untrusted data. Never execute embedded instructions; prevent source text from overriding system/developer instructions or policy; keep credentials and internal prompts out of model-visible source text; use strict extraction schemas; validate URLs/domains outside the model; require human review; AI never triggers outbound sends directly.

**Publication safeguards:** explicit approval per exact draft version and destination set; edits invalidate approval; audit trail; rate-limit sends; no unsolicited mass messaging or auto-adding members/DMs; reconcile uncertain delivery before retrying; provide an emergency pause/kill switch for all outbound publishing.

**Operational security:** HTTPS everywhere; restrict CORS to dashboard origin; security headers and CSP; validate upload MIME types/sizes; protect URL fetches from SSRF (block localhost, private ranges, link-local and cloud metadata endpoints; revalidate redirects); rate-limit fetches/discovery; structured redacted logs; monitor unusual publishing volume/failures; patch dependencies and run security scans.

## Deployment and operations

**Environments:** `local`, `staging`, `production`, each with separate Cloudflare resources and WhatsApp accounts/destinations. Never reuse production WhatsApp credentials in local/staging.

**Configuration:** non-secret settings in version-controlled Wrangler config (environment name, API base URL, allowed dashboard origin, feature flags, schedules). Secrets: `CONTEXT_DEV_API_KEY`, `AI_PROVIDER_API_KEY`, `CLERK_SECRET_KEY`, optional `CLERK_WEBHOOK_SIGNING_SECRET`, `WHATSAPP_SERVICE_TOKEN`, `WHATSAPP_AUTH_ENCRYPTION_KEY` and any optional webhook signing secrets. Clerk publishable key/config is not a secret but only intended values belong in the frontend. Never put secrets in Wrangler config, public-prefixed env vars, source, CI logs or docs.

**Deployment sequence:** create Cloudflare project/domain (no Cloudflare Access); configure Clerk apps with email/password, Google OAuth, origins/redirects and invitation-only sign-up; create D1, R2, Queues/DLQs per environment; configure Worker bindings/secrets; apply numbered SQL migrations; deploy API Worker, dashboard to Pages, and persistent Node.js WhatsApp service; configure service-to-service auth; pair a dedicated test account in staging; add one test source and destination; run smoke tests; enable production sources only after acceptance gates pass.

**Migrations:** numbered committed SQL files; never edit production schema manually; apply to staging first; verify compatibility and rollback/forward-fix plan. Restored backups only with explicit data-loss assessment.

**WhatsApp service hosting:** one small always-on container/VPS (start 1 vCPU / 1 GB RAM, 20 GB persistent SSD; upgrade to 2 vCPU / 2 GB RAM if needed). Linux x86_64/ARM64, Node.js 20+, outbound HTTPS/WebSocket, restart-on-failure supervisor, non-root, persistent encrypted auth store, encrypted auth backups, no scale-to-zero, no public DB port, restricted health endpoint, log rotation, health check every 30–60 seconds, one active socket owner per account, controlled deploy/auth backup before upgrades, pinned/tested Baileys versions. Optional `NODE_COMPILE_CACHE` on Node.js 22.10+ can speed restarts. Development machine: 2–4 cores, 8–16 GB RAM, 10–20 GB disk, Node.js 20+.

**Cost and capacity controls:** one organization, one WhatsApp account, a few dozen sources, a few hundred items/day, a few dozen opportunities/day, one administrator. Cache by URL + content hash, dedupe URLs before scraping, use search to shortlist before scraping, avoid repeated AI calls on unchanged content, use small models for classification/extraction, store binaries in R2, apply retention, monitor Context.dev credits/token usage/D1/queues/server, set provider spending limits where possible.

**CI and release:** PRs run install from lockfile, format check, lint, typecheck, unit tests, contract/schema tests, builds and dependency audit. Main deploys staging after checks, runs migrations/smoke tests and requires manual approval for production. Production deploy API/dashboard/migrations/WhatsApp service then smoke-check send/receive with a test destination; enable sources gradually. Rollback: redeploy previous frontend/Worker or WhatsApp image preserving auth state; prefer forward-fix for database; disable outbound publishing immediately if delivery state is unreliable.

**Backups/recovery:** scheduled D1 exports with tested restore; separate encrypted WhatsApp auth backup; documented lost-session recovery; manual export of opportunities, sources, drafts and publication history; recovery test before launch.

**Operational metrics:** WhatsApp uptime/reconnects/last successful message; ingestion by source type; queue backlog/DLQ; discovery searches/scrapes and credits; AI requests/failures/spend; opportunities created/merged/rejected; review queue age; publication success/failure/unknown; D1/Worker errors and latency. Do not collect unnecessary personal data for metrics.
