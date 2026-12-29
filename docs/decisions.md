# Oppora — Architecture Decision Records

**Version:** 1.2  
**Updated:** 29 December 2026  
**Status:** Pre-implementation baseline. Proposed choices are explicitly marked.

This file records decisions made before implementation. Update it whenever a decision changes, and update every affected specification in the same change.

## Accepted decisions

### ADR-001 — Product scope
**Status:** Accepted  
Oppora is an internal opportunity intelligence and publishing workspace for Horlar Jnr Academic Edge. The MVP is single-organization and operator-led. No public signup or multi-tenant SaaS functionality.

### ADR-002 — Product name
**Status:** Working name  
Use **Oppora** during development. Check trademark, domain and social-handle availability before public launch.

### ADR-003 — Cloudflare-first application infrastructure
**Status:** Accepted, subject to deployment validation  
Use Cloudflare Workers for the API, D1 for structured application data, R2 for binary objects, Queues for asynchronous processing, Cron Triggers for scheduled discovery, and Pages or Workers static assets for the dashboard. Keep the persistent WhatsApp connection outside request-scoped Workers.

### ADR-004 — Baileys runtime
**Status:** Accepted for proof of concept and provisional MVP  
Run Baileys in a separate persistent Node.js service. Do not move it into Workers or Durable Objects for production without a documented compatibility test covering connection lifecycle, reconnection, session persistence and event delivery.

### ADR-005 — Canonical storage
**Status:** Accepted  
D1 is the canonical store for structured business state. R2 stores binary files/media when needed. Do not store large blobs in D1.

### ADR-006 — Unified ingestion
**Status:** Accepted  
WhatsApp, web, RSS and manual sources feed one normalized ingestion pipeline. Each connector implements a shared source-adapter contract.

### ADR-007 — Human approval
**Status:** Accepted  
Every outbound post requires human approval in the MVP. AI cannot approve or publish autonomously. Editing an approved draft invalidates its approval.

### ADR-008 — Evidence-based verification
**Status:** Accepted  
Separate source credibility, claim-level evidence and editorial readiness. A model confidence score is not verification.

### ADR-009 — Queue semantics
**Status:** Accepted  
Assume at-least-once queue delivery. Use idempotency keys, bounded retries, dead-letter handling and publication reconciliation.

### ADR-010 — Dashboard
**Status:** Accepted  
Use a static TypeScript dashboard (Vite recommended) hosted on Cloudflare Pages or Workers static assets. All privileged operations go through the Worker API.

### ADR-011 — WhatsApp account
**Status:** Accepted for initial integration test  
Use the user's separate, existing WhatsApp Business account as the dedicated Oppora connection. The user's personal account remains the existing owner of the group/channel and is not the automation session. Add the Business account as an administrator/member where needed.

**Important:** Admin membership does not guarantee that Baileys can receive every group or channel event. Verify the actual account and each required capability before production. Baileys is an unofficial WhatsApp Web protocol client; account/service continuity risk must be documented.

### ADR-012 — Managed application authentication
**Status:** Accepted  
Use **Clerk** as Oppora's managed authentication provider. Support both **email/password** and **Google sign-in**. Clerk manages sign-in UI, credential handling, email verification, password recovery, OAuth flow and user sessions. The dashboard uses Clerk's frontend SDK/components; the API verifies Clerk-issued session tokens using a maintained Clerk SDK or a correctly configured JWT/JWKS verification path compatible with the deployed runtime.

Remove Cloudflare Access completely from the authentication and deployment design. It is not an outer access gate and must not be configured as a prerequisite for dashboard or API access.

Keep the MVP private and single-operator: disable unrestricted public self-registration and use Clerk's supported invitation/allowlist or sign-up restriction controls. The initial owner account is explicitly authorized. Map Clerk's stable user ID to an application user record in D1. Store application roles/permissions in D1 and enforce them on every API route; never trust role or approval claims supplied only by the browser or mutable client-side metadata. Clerk authenticates identity; Oppora's API remains responsible for authorization.

Configure Google OAuth credentials and allowed redirect/origin URLs in Clerk's dashboard. Keep Clerk secret keys server-side and the publishable key in the frontend only where required by Clerk's SDK. Do not place secret keys in source control, client bundles, logs or public environment variables. Document Clerk environment variables and webhook signing secrets, if webhooks are used, in deployment configuration.

### ADR-013 — AI provider strategy
**Status:** Accepted architecture; provider choice pending evaluation  
Implement a provider-neutral AI adapter. Evaluate Gemini API and OpenRouter using the same representative Oppora test set. Do not hard-code a provider into domain logic. Do not assume a free tier is permanent, unlimited or suitable for production. Verify current model availability, free quotas, data-use terms, rate limits and pricing at implementation time.

**Provisional evaluation order:** Gemini as the first candidate; OpenRouter as an alternative/testing gateway. This is not a final provider selection.

### ADR-014 — Channel ingestion and publishing
**Status:** Proof of concept required  
Test group message ingestion, channel update ingestion, text publishing and media publishing independently using the dedicated Business account. Group monitoring is the first dependable milestone. Channel capabilities remain conditional on test results. Provide manual fallback for channel publication if automation is unreliable.

### ADR-015 — Discovery frequency
**Status:** Proposed MVP defaults; configurable  
- Selected WhatsApp groups: event-driven / near real-time.
- WhatsApp channels: event-driven where supported and proven.
- RSS: every 1 hour.
- Selected websites: every 6 hours.
- Broader web discovery: once or twice daily.
- Manual discovery: on operator request.

Use change detection, caching and deduplication before scraping or invoking AI. Add per-source limits, global daily caps and monthly usage visibility. These are initial defaults, not promises about Context.dev billing or API call counts.

### ADR-016 — Data retention
**Status:** Deferred  
Do not set a fixed retention duration in the MVP. Apply data minimization: retain only information needed for opportunity review, provenance, approval, publication and basic operational audit. Avoid retaining unrelated private conversations or unnecessary raw message bodies. Keep the schema capable of supporting a future retention policy and analytics without committing to indefinite raw-data storage.

## Implementation gates

1. **Gate A — Repository inspection:** coding agent inspects current repository and reports actual runtime/tool versions; no destructive changes.
2. **Gate B — WhatsApp proof of concept:** test dedicated Business account connection, group events, channel events, text/media publishing, reconnect and restart persistence. No production claims until passed.
3. **Gate C — AI evaluation:** compare candidate providers on a fixed test set; document factual extraction quality, schema compliance, latency, quota, terms and cost.
4. **Gate D — Platform foundation:** implement Cloudflare resources, Clerk authentication and API authorization, database migrations, queues and health/operations surfaces.
5. **Gate E — End-to-end MVP:** source intake → normalized opportunity → evidence → draft → human approval → publish → reconciliation.

The agent may begin repository inspection, scaffolding and isolated proof-of-concept work immediately. It must not silently treat pending tests as passed.
