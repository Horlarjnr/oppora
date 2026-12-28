# Architecture Decision Records — Oppora

This document records decisions made before implementation. Change decisions deliberately and update related documents.

## ADR-001 — Product scope
**Status:** Accepted  
**Decision:** Oppora is an internal opportunity intelligence and publishing workspace for Horlar Jnr Academic Edge.  
**Reason:** A single-organization MVP reduces complexity and allows focus on source quality and editorial workflow.  
**Consequence:** No multi-tenant SaaS or public registration in MVP.

## ADR-002 — Product name
**Status:** Proposed  
**Decision:** Use Oppora as the working product name.  
**Reason:** Broad enough for scholarships, admissions, jobs, grants, hackathons and other opportunities.  
**Consequence:** Check trademark, domain and social handle availability before public launch.

## ADR-003 — Cloudflare-first application infrastructure
**Status:** Accepted  
**Decision:** Pages + Workers + D1 + R2 + Queues + Cron.  
**Reason:** Lightweight managed infrastructure and good fit for static dashboard, APIs, relational records, object storage and background processing.  
**Consequence:** Respect Worker execution limits and keep long-lived WhatsApp connection out of request-scoped Worker runtime.

## ADR-004 — Baileys runtime
**Status:** Accepted for MVP  
**Decision:** Run Baileys in a separate persistent Node.js service.  
**Reason:** Baileys requires Node.js 20+ and a durable session; a dedicated process is the predictable initial production option.  
**Consequence:** Small always-on host required. A Cloudflare-only runtime is an experiment, not the default.

## ADR-005 — Canonical database and file storage
**Status:** Accepted  
**Decision:** D1 for relational business state; R2 for binary objects.  
**Reason:** Different storage needs.  
**Consequence:** No large file blobs in D1; no business-record JSON files as R2 objects.

## ADR-006 — Unified ingestion
**Status:** Accepted  
**Decision:** WhatsApp, web, RSS and manual sources feed one normalized ingestion pipeline.  
**Reason:** Avoid duplicated processing, review and publishing logic.  
**Consequence:** Every connector implements a shared source adapter contract.

## ADR-007 — Human approval
**Status:** Accepted  
**Decision:** Every outbound post requires human approval in the initial release.  
**Reason:** Opportunity information can be misleading, stale or incomplete; account reputation matters.  
**Consequence:** No autonomous publishing, even for AI-assessed verified items.

## ADR-008 — Verification model
**Status:** Accepted  
**Decision:** Separate source confidence, claim assessment and editorial readiness.  
**Reason:** A reputable source can still contain an incorrect or outdated claim; repeated social posts are not independent verification.  
**Consequence:** Do not use one boolean `verified` as the entire verification model.

## ADR-009 — Queue semantics
**Status:** Accepted  
**Decision:** Assume at-least-once queue delivery and implement idempotent consumers.  
**Reason:** Duplicate delivery is possible.  
**Consequence:** Use unique event keys, job IDs, publication idempotency keys and delivery reconciliation.

## ADR-010 — Frontend
**Status:** Accepted  
**Decision:** Static TypeScript application hosted on Cloudflare Pages; Vite is the recommended build tool.  
**Reason:** Dashboard does not require server-side rendering for the MVP.  
**Consequence:** All privileged operations go through the Worker API.

## ADR-011 — AI provider
**Status:** Open  
**Decision needed:** Select primary AI provider/model and budget after a short evaluation.  
**Options:** Cloudflare Workers AI, Context.dev-supported answer/research flow, or a separate LLM API.  
**Constraint:** Keep provider behind an adapter; structured outputs and source evidence required.

## ADR-012 — Authentication
**Status:** Open  
**Decision needed:** Choose Cloudflare Access or application-managed admin authentication.  
**Constraint:** Single owner/admin, no public signup, secure sessions, authorization enforced server-side.

## ADR-013 — WhatsApp account type
**Status:** Open  
**Decision needed:** Personal WhatsApp or dedicated WhatsApp Business account.  
**Constraint:** Confirm account risk, group/channel access and terms implications before production. Use a dedicated test account for development.

## ADR-014 — Channel ingestion
**Status:** Open pending proof of concept  
**Decision needed:** Confirm whether Baileys reliably receives the required updates from channels followed by the selected account.  
**Constraint:** Do not promise this capability until tested on a real account.

## ADR-015 — Discovery schedule and budget
**Status:** Open  
**Decision needed:** Set search frequency, per-run candidate cap and monthly Context.dev/AI budget.  
**Constraint:** Deduplicate before expensive scrape/AI calls; provide hard operational caps.

## ADR-016 — Retention
**Status:** Open  
**Decision needed:** Set retention duration for relevant WhatsApp source text, scraped excerpts, uploaded files and audit records.  
**Constraint:** Minimize personal data and do not retain unrelated conversations.
