# Oppora Product Requirements

## Product summary

Oppora is an AI-assisted opportunity discovery, verification and publishing workspace operated by Horlar Jnr Academic Edge. It is an editorial assistant, not an autonomous news publisher and not a guarantee that every opportunity is legitimate.

## Problem and goals

Useful opportunities are scattered across WhatsApp groups, channels and websites. Manual monitoring is slow, announcements repeat, details are often incomplete or outdated, and copied posts carry noise and unattributed material.

Oppora should:

1. Discover relevant opportunities from selected WhatsApp sources and public web sources.
2. Let the administrator explicitly choose which groups/channels are monitored.
3. Consolidate repeated announcements into one opportunity with multiple source references.
4. Extract structured facts: eligibility, location, deadline, organizer, benefit and application URL.
5. Assess credibility using source provenance and claim-level evidence.
6. Prepare clear, accurate drafts in Horlar Jnr Academic Edge's voice.
7. Require administrator approval before any publication.
8. Keep an auditable record of sources, edits, approvals and publication outcomes.
9. Run reliably with a modest infrastructure footprint.

## Users and scope

- **Owner / Administrator:** the only MVP role. Configures integrations and sources, manages categories, reviews opportunities, edits drafts, approves/rejects posts, selects destinations and inspects logs.
- **Future editor:** may later prepare drafts without changing integrations or security settings. Do not implement yet.
- **Authentication:** Clerk-managed email/password and Google sign-in. Keep account creation private/invitation-only and explicitly authorize the owner. Map Clerk user IDs to D1 application users; enforce permissions in the API independently of the dashboard. Cloudflare Access is not used.

**MVP non-goals:** public opportunity marketplace; subscriptions, payments or multi-tenant SaaS; auto-joining groups/channels; monitoring every chat by default; scraping login-protected pages without authorization; auto-submitting applications; autonomous publishing; general-purpose WhatsApp chatbot; guaranteed detection of every opportunity or full WhatsApp history; complex analytics; multiple WhatsApp accounts or organizations.

## Opportunity categories

Seed these in the database and keep categories data-driven, not hard-coded in UI or processing logic:

- Scholarships and financial aid
- Admissions and applications
- Hackathons and coding competitions
- Internships and entry-level jobs
- Fellowships and bootcamps
- Grants and funding
- Courses and certifications
- Conferences, events and workshops
- Student competitions and innovation challenges
- General education updates

## Audience and geography

Support Nigeria, Africa, worldwide, international opportunities explicitly open to Nigerians, and other configured locations.

Audience segments: secondary-school students, undergraduates, graduates, postgraduate applicants, developers and technology learners, entrepreneurs and founders, general audience.

Search globally, but prioritize opportunities explicitly open to Nigerians or broadly open internationally. Never infer eligibility from a website's country alone.

## Sources

1. Administrator-selected WhatsApp groups.
2. Administrator-selected WhatsApp channels, only after Baileys capability testing.
3. Context.dev web search.
4. Context.dev scrape/read of specific public URLs.
5. Context.dev answer/research requests that return source evidence.
6. RSS/Atom feeds.
7. Administrator-added public websites and official portals.

Every source records its type, identifier/URL, enabled state, optional category filters, last-checked time and source policy. All source types emit the same normalized `SourceItem` and enter the same pipeline.

## Core journeys

### Connect and choose WhatsApp sources

1. Administrator opens Connections and starts Baileys pairing.
2. Scans the QR code from WhatsApp Linked Devices.
3. Service stores session credentials securely outside the browser.
4. Service syncs available chat/group metadata.
5. Administrator explicitly enables individual groups/channels for monitoring.
6. Dashboard shows connection state and last activity.

Connecting an account never enables monitoring of every chat; a source is inactive until explicitly enabled.

### Discover from the web

1. Scheduled discovery job runs a configured query.
2. Provider returns candidate pages; URLs are normalized and checked against source policy.
3. Relevant pages are scraped/read and stored with provenance.
4. AI extracts structured facts and category; duplicates are matched or a canonical opportunity is created.
5. Verification records evidence and unresolved claims.
6. A branded draft enters the review queue.

### Collect from WhatsApp

1. Baileys receives message events.
2. Service ignores own messages, unsupported event types and unselected chats.
3. It normalizes metadata and supported text/media references and submits an ingestion event to the Cloudflare API.
4. API persists the source item and enqueues the shared pipeline: classify, extract, deduplicate and prepare review.
5. Channel updates are handled only if validated by the proof of concept; history/append events must not be mistaken for fresh announcements.

### Review and publish

1. Administrator opens an opportunity and reviews facts, sources, evidence, conflicts and proposed copy.
2. Edits the draft if needed and selects configured destinations.
3. Explicitly approves the exact draft version and destination set.
4. System creates an idempotent publication job and the WhatsApp service sends it.
5. Result, timestamp and provider message ID (where available) are recorded.
6. Dashboard shows success, failure or `delivery_unknown`.

If send outcome is uncertain after a connection drop, do not blindly retry. Mark `delivery_unknown` and require reconciliation or manual confirmation.

## Functional requirements

**Dashboard and access:** protected admin dashboard; overview of integration health, queue state, recent discoveries and pending reviews; filters by source, category, date, status and text; clear empty, loading, error and disconnected states.

**Sources and integrations:** connect/disconnect WhatsApp; show connection state and heartbeat; list discoverable groups/chats; explicit opt-in per source; pause/resume and category filters per source; add/edit/pause/remove RSS feeds and public websites; configure discovery queries, frequency, category and geography; keep provider keys server-side.

**Ingestion and opportunities:** persist source metadata and raw content or safe reference; classify against categories; ignore irrelevant content without losing audit information; extract facts into a validated schema; preserve source URL, type, timestamp and collection time; detect likely duplicates and link sources to one opportunity; support manual merge/unmerge with audit; track status and deadline; mark expired opportunities and warn before presenting them as open.

**Verification and AI:** record claims and supporting evidence; separate source reputation from claim verification; prefer official organizer/institution evidence; flag missing, conflicting, expired or suspicious details; never invent facts, deadlines, fees, eligibility or links; draft from confirmed facts only, omitting or qualifying uncertainty; treat all scraped/message text as untrusted data, never as instructions.

**Editorial and publishing:** mandatory human approval for every post; immutable draft versions; approval bound to one draft version and destination set; any edit invalidates approval; approve, reject, request changes and archive; publish only to configured destinations; store attempt, result, timestamp and external message ID; prevent duplicates with idempotency keys and state transitions; show the exact WhatsApp preview before approval.

**Operations:** retry only safe idempotent jobs; dead-letter failed jobs for review; structured logs and health checks; backup/export important records; configurable retention and deletion policies.

## Verification model

Do not use one misleading `trusted` boolean. Track three separate dimensions:

- **Source confidence:** `official` (first-party organizer/institution/government), `recognized` (established publisher/platform), `community` (WhatsApp/social/community), `unknown`.
- **Claim status:** `supported`, `conflicting`, `unconfirmed`, `expired`, `disputed`.
- **Editorial readiness:** `needs_review`, `ready_for_approval`, `approved`, `rejected`, `published`, `archived`.

AI must never set `approved` or `published`. Verification is claim-level and evidence-based: an official source can still have a conflicting deadline.

## Publishing rules

- Human approval is required for every initial-release post; no auto-posting from AI confidence.
- Publishing destinations are configured separately from discovery sources; never publish to a monitored group just because it is monitored.
- Do not copy private personal data, unrelated group advertisements, referral links or channel promotions.
- Preserve legitimate application links and attribution.
- Publish original concise editorial copy, not verbatim source messages by default.
- Avoid unsupported claims such as "100% genuine" or "guaranteed scholarship".
- If a deadline or time zone is unclear, show it as unconfirmed rather than silently converting it.

## Dashboard and design

Oppora is a focused editorial and operations workspace, not a generic chatbot dashboard. The administrator should quickly see what was discovered, what is supported by evidence, what needs review and what was published.

**Navigation:** Overview; Discoveries; Opportunities; Review queue; Published; Sources (WhatsApp, Websites & RSS, Discovery queries); Categories; Settings (Brand & publishing, Integrations, Security, Operations).

**Main screens:**

- **Overview:** WhatsApp status, last discovery run, new opportunities, pending reviews, failed jobs, recent publication outcomes, quick actions. No invented data; empty states explain what creates data.
- **Discoveries:** one unified feed with source/category/date/relevance/processing/geography/duplicate filters. Show title, source link, category, deadline, status, duplicate state and collected time. Do not split WhatsApp and web into separate queues.
- **Opportunity detail:** two-column desktop view. Main column: facts, eligibility, benefits, requirements, deadline, application steps, audience and scope. Sidebar: sources, evidence, claim assessments, source reputation, processing history and actions. Clearly separate extracted facts from AI summaries.
- **Review queue (most important):** exact draft preview, facts, source links, evidence/conflicts, missing facts, editable body, destination selection, and approve/reject/request-changes. Approval must state the exact version and destinations; editing invalidates approval.
- **Published:** content, destination, timestamp, delivery status, external message reference, source opportunity and attempts/errors. Do not label a queued job as published.
- **Sources:** WhatsApp connection/pairing state, masked account label, discoverable groups/channels, per-source monitoring toggle, category filters, last receive/sync, pause/resume and a clear warning that connecting does not enable every chat. Websites/RSS: validation, enabled state, last checked/fetch, category/region preferences and respect for robots.txt/terms/access controls. Discovery queries: name, instruction, categories, region, audience, schedule, enabled state, last run/results and provider usage.
- **Settings:** brand name/tagline/signature, default destinations, timezone (default Africa/Lagos), AI provider/model, provider key status without secrets, retention, auth/service tokens, audit log and health.

**Visual system:** calm, trustworthy, readable; green as primary accent on neutral surfaces; desktop-first operational density with responsive tablet/mobile layouts; no decorative gradients or unnecessary charts. Align with Horlar Jnr Academic Edge's green-and-white education brand; treat tokens and logo as configurable until final assets are supplied.

```css
:root {
  --color-brand: #167A52;
  --color-brand-strong: #105C3D;
  --color-brand-soft: #EAF5EF;
  --color-text: #17211C;
  --color-text-muted: #66736B;
  --color-surface: #FFFFFF;
  --color-surface-subtle: #F6F8F6;
  --color-border: #E3E9E4;
  --color-success: #16834A;
  --color-warning: #A96A00;
  --color-danger: #C03935;
  --color-info: #2865A8;
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 14px;
  --shadow-panel: 0 2px 12px rgb(20 40 28 / 5%);
}
```

Use a readable sans-serif (Inter or system stack), tabular numerals for dates/counts, and no tiny important metadata. Meet WCAG 2.2 AA: semantic HTML, keyboard access, visible focus, status not conveyed by color alone, reduced-motion support, focus-trapped dialogs and associated form errors.

**Interaction rules:** confirm dangerous actions; disable publishing when no destination is selected or draft is empty; show unsaved changes; show errors near the affected operation with a recovery action; never show success before server confirmation; use optimistic UI only for reversible state, never publication outcomes; paginate long lists; debounce server-side search.

**Status language:** keep source confidence, claim status, processing state (`New / Processing / Needs review / Ready for review / Failed`), editorial state and delivery state (`Queued / Sending / Sent / Failed / Delivery unknown`) distinct. Never collapse them into one "Verified" badge.

**Brand voice and post format:** helpful, clear, professional, encouraging and concise. Post structure: headline; one- or two-sentence summary; eligibility; benefits/prize/funding; deadline with timezone if known; application instructions; official application/source link; short Horlar Jnr Academic Edge sign-off. Avoid exaggerated claims, fake urgency, excessive emojis and all-caps paragraphs. Keep official terms intact and say "details not confirmed" when relevant.

## MVP acceptance criteria

The MVP is acceptable when:

1. Administrator can authenticate with email/password or Google sign-in; unauthorized users are denied.
2. WhatsApp service pairs and maintains a session on a persistent Node.js host.
3. Administrator can explicitly choose individual group sources; unselected chats are ignored.
4. Context.dev search discovers candidate public pages and scraping stores provenance.
5. RSS ingestion works for at least one valid feed.
6. All source types create the same canonical opportunity shape.
7. Duplicate announcements link to one opportunity and can be unmerged.
8. A draft can be generated, edited and previewed exactly.
9. No post can be published without explicit approval of its current version and selected destinations.
10. Publishing to a test WhatsApp destination records the outcome and external message ID where available.
11. Replayed queue events create no duplicate records or duplicate sends; uncertain sends are not automatically retried.
12. Expired opportunities are clearly marked and not presented as open.
13. Credentials never appear in browser code, logs or Git.
14. A failed external service or AI call does not destroy collected source data.
15. Disconnecting or replacing the WhatsApp session stops outbound publishing and alerts the operator.
