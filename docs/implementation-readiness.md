# Oppora — Implementation Readiness & Handoff

**Purpose:** Give the coding agent a clear, non-conflicting starting point and tell the project owner what is needed.

## Current product decisions

| Area | Current direction | Status |
|---|---|---|
| WhatsApp identity | Separate existing WhatsApp Business account dedicated to Oppora; personal account remains separate | Accepted for test |
| WhatsApp groups | Baileys, selected groups only, event-driven ingestion | Test required |
| WhatsApp channels | Baileys capability test; do not promise until proven | Open test |
| AI | Provider adapter; evaluate Gemini and OpenRouter | Provider not selected |
| Authentication provider | Clerk-managed authentication | Accepted |
| Login methods | Email/password and Google sign-in | Accepted |
| Account access | Private/invitation-only; initial owner explicitly authorized | Required configuration |
| Application authorization | Clerk identity + D1 user/role records; API-enforced | Required |
| Cloudflare Access | Not used; remove from auth/deployment setup | Rejected |
| Discovery schedule | Groups near real-time; RSS hourly; websites every 6h; broad discovery 1–2 times/day | Proposed defaults |
| Retention | No fixed duration now; minimize retained data | Deferred |
| Publishing | Human approval required for every post | Accepted |
| Data architecture | D1 + R2 + Queues; persistent Node.js Baileys service | Accepted baseline |

## What the project owner should do

### Required before the WhatsApp proof of concept
1. Confirm the dedicated WhatsApp Business account can be linked to the development service/device.
2. Add that Business account to the selected test group(s) and make it an administrator where required.
3. Add/follow the Business account to the channel(s) that Oppora is expected to monitor; make it an administrator if channel publishing is required.
4. Choose one low-risk test group and one test channel. Do not start by connecting every source.
5. Be available to scan the QR code and confirm the linked-device session.
6. Do not send production credentials, QR screenshots, session files or API keys in chat or commit them to Git.

### Required before production deployment
- Choose a domain/subdomain for the dashboard and API.
- Create/confirm the Cloudflare account and project resources required by the selected hosting architecture (not Cloudflare Access).
- Create a Clerk application for development/staging/production as appropriate. Configure email/password and Google sign-in, authorized domains/redirect URLs, and private or invitation-only account creation.
- Configure Google OAuth credentials in Clerk and test both login methods.
- Add Clerk publishable key to the dashboard environment and Clerk secret key only to the API/server secret store. Never expose the secret key to the browser.
- Create a dedicated Context.dev API key if Context.dev is to be enabled.
- Create candidate AI provider API keys only after reviewing provider terms and current quota/pricing.
- Decide where the persistent Node.js service will run and who can access the host.
- Review the WhatsApp account and platform risk before using the integration for business-critical publishing.

The owner does **not** need to decide a precise retention period or pay for a model/server before the proof-of-concept and evaluation reports are reviewed.

## What the coding agent should do first

### Phase 0 — Inspect, do not overwrite
- Inspect repository, Git status, existing code, package manager, Node version, deployment configuration and installed tools.
- Read `README.md`, `product.md`, `architecture.md`, `data-model.md`, `api-contracts.md`, `security-privacy.md`, `design.md`, `server-requirements.md`, `deployment.md`, `testing-and-release.md`, `discovery-sources.md`, `decisions.md` and `agent.md`.
- Identify contradictions, missing credentials and unavailable external dependencies.
- Return a concise report with proposed folder structure, commands and acceptance criteria.
- Do not create a second implementation of an existing module.

### Phase 1 — WhatsApp isolated proof of concept
Build a small, isolated service that:
- Connects only the dedicated WhatsApp Business account.
- Persists Baileys auth state outside the repository and survives restart.
- Logs connection state and event metadata safely without logging message contents or secrets.
- Receives messages from one explicitly selected test group.
- Tests channel update reception separately.
- Tests text publishing and media publishing separately, only to an explicitly designated test destination.
- Handles reconnect, logout, replaced session and duplicate events.
- Includes a documented manual test checklist and evidence of results.

Do not yet build full ingestion, AI processing or dashboard features around unproven channel functionality.

### Phase 2 — AI provider evaluation
Create a provider-neutral adapter and a repeatable evaluation script/test harness. Compare Gemini and OpenRouter on the same anonymized sample set. Do not call one provider “best” without recording measured results.

### Phase 3 — Platform foundation
Only after Phase 0 and while the proof-of-concept proceeds:
- Establish the monorepo and shared TypeScript configuration.
- Create Cloudflare Worker API skeleton and health endpoint.
- Add D1 migrations and basic repository layer.
- Integrate Clerk authentication (email/password and Google sign-in), private account creation, D1 user mapping and API-side authorization.
- Configure queues, dead-letter behavior and local development.
- Add CI for formatting, linting, typechecking and tests.

### Phase 4 — Product vertical slice
Implement one complete path:
selected source → normalized intake → deduplication → structured extraction → evidence record → draft → approval → publish job → delivery reconciliation.

## Non-goals for the first implementation
- Multi-tenant SaaS or public signup.
- Autonomous publishing.
- Monitoring all WhatsApp chats/groups.
- Indefinite archival of raw WhatsApp messages.
- Complex analytics or reporting.
- Multiple AI agents with separate pipelines.
- Redis/Kubernetes or extra infrastructure without measured need.
- Treating channel support as guaranteed before the test passes.

## Definition of ready to begin
The agent can start Phase 0 immediately. Phase 1 requires the owner to be available for WhatsApp account linking and test destinations. Phases 2–4 can proceed in parallel only where they do not depend on unverified WhatsApp behavior.
