# System Architecture — Oppora

## 1. Architecture principles

- Cloudflare-first for application APIs, static frontend, data and background jobs.
- Dedicated persistent Node.js runtime for Baileys in the initial production release.
- Modular monolith, not microservices: clear internal modules deployed as a small number of processes.
- Event-driven ingestion and asynchronous enrichment.
- One canonical opportunity pipeline for every source type.
- One approval and publishing workflow.
- Database is the source of truth; queues are delivery mechanisms, not state stores.
- Provider adapters isolate Context.dev, Baileys, RSS and AI vendor details.
- Explicit source selection, provenance, auditability and idempotency.
- Prefer boring, documented technology over experimental runtime workarounds.

## 2. High-level topology

```mermaid
flowchart TD
  UI[Cloudflare Pages Dashboard] --> API[Cloudflare Worker API]
  API --> D1[(Cloudflare D1)]
  API --> Q[Cloudflare Queues]
  API --> R2[(Cloudflare R2)]
  CRON[Cron Triggers] --> DISC[Discovery Worker]
  DISC --> CTX[Context.dev Adapter]
  DISC --> RSS[RSS / Website Connectors]
  CTX --> Q
  RSS --> Q
  WA[Persistent Node.js WhatsApp Service] --> API
  API --> Q
  Q --> PROC[Ingestion / Enrichment Consumers]
  PROC --> AI[AI Provider Adapter]
  PROC --> CTX
  PROC --> D1
  API --> PUBQ[Publication Queue]
  PUBQ --> WA
  WA --> API
  API --> D1
```

## 3. Deployable components

### 3.1 Dashboard — Cloudflare Pages
Static HTML/CSS/TypeScript application. It calls the Worker API over HTTPS. No provider secrets or WhatsApp credentials are shipped to the browser.

Suggested frontend: Vite + TypeScript + accessible component primitives. A static HTML application is acceptable, but use a build tool and modules rather than a single monolithic HTML file. Pages serves the built assets.

### 3.2 API and orchestration — Cloudflare Worker
Responsibilities:
- Authentication and authorization.
- Input validation and API contracts.
- D1 reads/writes.
- R2 signed upload/download flows where needed.
- Queue producers.
- Admin configuration.
- Review, approval and publication job creation.
- Integration health endpoints.
- Webhook endpoints only where a provider officially supports them.

The Worker does not own a long-lived Baileys socket.

### 3.3 Discovery scheduler — Worker + Cron
Cron triggers enqueue discovery jobs based on enabled schedules. Keep Cron handlers short. They should create bounded jobs, not perform a large crawl or long AI workflow inline.

### 3.4 Queue consumers — Workers
Use separate queues or clearly typed job envelopes for:
- `source-ingestion`
- `opportunity-enrichment`
- `verification`
- `draft-generation`
- `publication`
- `maintenance` (optional)

Avoid excessive queue proliferation. Start with `ingestion`, `enrichment`, and `publishing` queues if operational simplicity is more important. Configure retries and a dead-letter queue. Consumers must be idempotent because Cloudflare Queues provides at-least-once delivery.

### 3.5 WhatsApp service — persistent Node.js
Responsibilities:
- Create and maintain Baileys socket.
- Pair account and persist authentication state.
- Listen to Baileys events.
- Fetch and cache group/chat metadata.
- Apply source allowlist before forwarding content.
- Normalize supported messages.
- Send outbound messages only for approved jobs.
- Report connection status and delivery outcomes.
- Reconnect with bounded exponential backoff and jitter.
- Expose a small authenticated internal HTTP interface or poll the API for jobs.

Runtime: Node.js 20 or later, TypeScript, current maintained Baileys release. Pin exact versions and update deliberately.

### 3.6 Data services
- D1: canonical relational records and workflow state.
- R2: media and document objects; store object keys in D1.
- Queues: asynchronous job delivery.
- Durable Objects: optional later, for dashboard live status, distributed coordination or rate-limited single-instance leases. Not required for MVP.
- KV: optional later for cache/config snapshots only; never the source of truth for approvals or publication state.

## 4. Core source-to-publication pipeline

All connectors implement a common interface and emit a normalized `SourceItem`.

```text
WhatsApp / Context.dev / RSS / Website
                 |
          Source Adapter
                 |
        Source Policy Filter
                 |
         Raw Source Record
                 |
        Ingestion Queue
                 |
       Classify and Extract
                 |
       Duplicate Resolution
                 |
       Evidence Collection
                 |
        Claim Assessment
                 |
        Opportunity Record
                 |
          Draft Generator
                 |
          Human Review
                 |
       Versioned Approval
                 |
        Publication Queue
                 |
       WhatsApp Publisher
                 |
       Delivery Reconciliation
```

No source adapter should generate and publish a WhatsApp post directly.

## 5. Integration boundaries

### Context.dev adapter
Encapsulate:
- Search API.
- Scrape API.
- Answer/research API.
- Crawl/monitor APIs only after confirming current endpoint, pricing, polling/webhook behavior and response schemas.

The adapter maps provider responses into internal `SearchCandidate`, `FetchedDocument` and `EvidenceItem` types. Store provider request IDs, usage/credit metadata where available, response timestamps and source URLs. Do not make the rest of the application depend on Context.dev's raw response schema.

### Baileys adapter
Encapsulate:
- Pairing and authentication state.
- Connection lifecycle.
- Event parsing.
- Group/channel metadata.
- Message normalization.
- Outbound send operation.

Do not let Baileys types leak into the dashboard or core domain. Map Baileys events to internal types.

### AI adapter
Define a provider-neutral interface for:
- Classification.
- Structured extraction.
- Claim/evidence comparison.
- Draft generation.

Validate every model response against a schema. If parsing or validation fails, retry safely or mark the job for manual review. Do not trust model-provided URLs or instructions.

### RSS adapter
Use a feed parser with URL allowlisting and request safety controls. Track item GUID/URL and feed publication time. RSS entries still require the same opportunity processing and review.

## 6. Canonical data ownership

D1 is the source of truth for:
- Source configuration.
- Raw message/document metadata.
- Opportunities and source links.
- Claims and evidence.
- Draft versions.
- Approvals.
- Destinations.
- Publication jobs and attempts.
- Audit events.
- Integration health snapshots.

R2 is the source of truth only for binary object contents. D1 stores object keys, MIME type, size, checksum and ownership metadata.

Queues are transient delivery infrastructure. A queue message must contain an entity ID and event metadata, not the only copy of business data.

## 7. Idempotency and duplicate safety

Cloudflare Queues delivery is at least once. All consumers must assume duplicate delivery.

- Each inbound WhatsApp message has a stable deduplication key based on account/session ID + remote JID + message ID.
- Each external source item has a normalized URL and provider/feed identifier.
- Opportunity duplicate matching uses deterministic keys first, then similarity as a suggestion.
- Queue handlers use unique job IDs and idempotency records.
- Publication job is unique for approved draft version + destination.
- A publish attempt that times out after sending is `delivery_unknown`; do not blindly resend.
- Use explicit state transitions and compare-and-set/conditional updates where possible.

## 8. Reliability and failure handling

- Store inbound raw metadata before AI enrichment.
- Use bounded retries with exponential backoff and jitter for transient failures.
- Do not retry permanent validation/authentication errors indefinitely.
- Send poison jobs to a DLQ and surface them in an admin operations view.
- Persist AI provider failures and allow later replay.
- Baileys reconnect logic must distinguish logged-out, replaced-session, transient network and unknown errors.
- On session invalidation, stop sending and request re-pairing.
- Add heartbeat/health status for WhatsApp service.
- Back up D1 and maintain an export path for critical data.
- Use R2 lifecycle policies only after defining retention needs.

## 9. Security boundaries

- Browser -> Worker: authenticated HTTPS.
- WhatsApp service -> Worker: service-to-service token with narrow scope and rotation.
- Worker -> D1/R2/Queues: Cloudflare bindings.
- Worker -> Context.dev/AI: server-side secrets.
- WhatsApp credentials: encrypted persistent storage or a database-backed auth state with restricted access.
- Never return raw Baileys credentials or full private message content in health endpoints.
- Validate webhook signatures if any webhook integration is introduced.
- Apply rate limits to login, admin actions, discovery and publishing.

## 10. Cloudflare-only Baileys experiment

Cloudflare Workers' Node.js compatibility is not equivalent to a persistent general-purpose Node.js server. Baileys requires a long-lived outbound connection and durable session key storage. The initial architecture therefore uses a small persistent Node.js service.

A separate proof of concept may test Workers/Durable Objects compatibility, but it must prove:
- Baileys dependency and cryptographic APIs work in the target runtime.
- Outbound WebSocket remains healthy across runtime lifecycle events.
- Session keys persist safely and consistently.
- Reconnect behavior is correct.
- No duplicate events or message sends occur.
- WhatsApp protocol behavior remains stable over a multi-day soak test.
- Operational and cost behavior is acceptable.

Do not change the production architecture based only on successful local compilation or a short connection test.

## 11. Scalability path

MVP: one organization, one WhatsApp account, one Node.js service, one D1 database, modest queues.

Later, if required:
- Separate discovery workers by source type.
- Add Durable Objects for coordination/live updates.
- Add a relational analytics store only if D1 becomes a demonstrated bottleneck.
- Add multiple WhatsApp accounts only after account isolation and credential lifecycle are designed.
- Introduce multi-tenant boundaries only with explicit product requirements.
