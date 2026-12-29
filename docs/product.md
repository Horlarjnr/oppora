# Product Requirements — Oppora

## 1. Product summary

Oppora is an AI-assisted opportunity discovery, verification and publishing workspace operated by Horlar Jnr Academic Edge.

It collects potential opportunities from explicitly selected WhatsApp groups and channels, public web sources, configured official websites and RSS feeds. It converts source content into structured opportunity records, detects duplicates, gathers supporting evidence, creates a branded draft and presents it to an administrator for review. Approved content can then be published to configured WhatsApp destinations.

Oppora is an editorial assistant, not an autonomous news publisher and not a guarantee that every opportunity is legitimate.

## 2. Problem

Useful scholarship, admission, internship, hackathon, fellowship, grant, course and competition announcements are scattered across messaging groups and websites. Manual monitoring is time-consuming. Repeated announcements create noise; source claims may be incomplete, outdated or false; and copying posts often carries unrelated promotional links or unattributed material.

Oppora reduces discovery and editorial effort while keeping a human responsible for publication.

## 3. Product goals

1. Discover relevant opportunities beyond WhatsApp.
2. Let an administrator explicitly choose which WhatsApp groups/channels are monitored.
3. Consolidate repeated announcements into one opportunity with multiple source references.
4. Extract structured facts such as eligibility, location, deadline, organizer, benefit and application URL.
5. assess credibility using source provenance and corroborating evidence.
6. Prepare clear, accurate posts in Horlar Jnr Academic Edge's voice.
7. Require administrator approval before any initial-release publication.
8. Maintain an auditable record of source, edits, approval and publication outcome.
9. Operate reliably with a modest infrastructure footprint.

## 4. Non-goals for the MVP

- A public-facing opportunity marketplace.
- User subscriptions, payments, paid memberships or SaaS multi-tenancy.
- Automatically joining WhatsApp groups or channels.
- Reading every group in a WhatsApp account by default.
- Scraping private, login-protected or access-controlled websites without authorization.
- Automatically submitting applications on behalf of users.
- Autonomous publishing without human approval.
- A general-purpose conversational WhatsApp customer-support bot.
- Guaranteed detection of every new opportunity on the internet.
- Guaranteed historical retrieval of all messages from WhatsApp.
- A complex analytics or recommendation engine.
- Supporting multiple WhatsApp accounts or organizations initially.

## 5. Primary users and roles

### Owner / Administrator
The initial and primary user. Can configure integrations, select sources, manage categories, review opportunities, edit drafts, approve/reject posts, choose destinations and inspect logs.

### Future editor (not required for MVP)
May review and prepare drafts but cannot change integrations, security settings or administrator access. Do not implement until there is a real operational need.

There is no unrestricted public registration in the MVP. Use Clerk for managed authentication with both email/password and Google sign-in. Keep account creation private/invitation-only and explicitly authorize the owner account. The API must enforce application permissions independently of the dashboard UI. Cloudflare Access is not used.

## 6. Opportunity categories

Initial categories:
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

Categories must be data-driven, not hard-coded throughout the UI or processing logic. Seed the initial categories in the database.

## 7. Geographic and audience relevance

The discovery system should support:
- Nigeria
- Africa
- Worldwide
- International opportunities explicitly open to Nigerians
- Other locations when relevant and configured

Audience segments:
- Secondary-school students
- Undergraduate students
- Graduates
- Postgraduate applicants
- Developers and technology learners
- Entrepreneurs and founders
- General audience

Default discovery strategy: search globally, but prioritize opportunities that are explicitly open to Nigerians or broadly open internationally. Never infer eligibility from the country of the website alone.

## 8. Source types

1. WhatsApp groups selected by the administrator.
2. WhatsApp channels selected by the administrator, subject to Baileys capability testing.
3. Context.dev web search.
4. Context.dev scrape/read of specific public URLs.
5. Context.dev answer/research requests that return source evidence.
6. RSS/Atom feeds.
7. Administrator-added public websites and official portals.

Every source must have a type, identifier/URL, enabled state, optional category filters, last-checked timestamp and source policy. Source types must converge on the same ingestion contract.

## 9. Core user journeys

### Journey A — connect and choose WhatsApp sources
1. Administrator opens Connections.
2. Starts a Baileys pairing flow.
3. Scans a QR code from WhatsApp Linked Devices.
4. Service stores session credentials securely outside the browser.
5. Service synchronizes available chat/group metadata.
6. Administrator explicitly enables individual groups/channels for monitoring.
7. Dashboard shows connection state and last-seen activity.

The UI must explain that connection does not mean all chats are monitored. A source is inactive until explicitly enabled.

### Journey B — discover an opportunity from the web
1. Scheduled discovery job runs a configured search query.
2. Search provider returns candidate pages.
3. Candidate URLs are normalized and checked against source policy.
4. Relevant pages are scraped/read.
5. Raw source result and extracted text are stored.
6. AI extracts structured facts and category.
7. Duplicate matching finds or creates an opportunity.
8. Verification assessment records evidence and unresolved claims.
9. Draft generation prepares a branded post.
10. Opportunity enters the review queue.

### Journey C — collect from WhatsApp
1. Baileys receives a message event.
2. Service ignores unsupported event types, own messages and unselected chats.
3. It normalizes message metadata and supported text/media references.
4. It submits an ingestion event to the Cloudflare API.
5. API persists source message and enqueues processing.
6. Shared pipeline classifies, extracts, deduplicates and prepares a review item.

Do not process every message from every chat. Do not assume every channel update is available; validate this in the Baileys proof of concept.

### Journey D — review and publish
1. Administrator opens an opportunity.
2. Reviews the structured facts, source references, verification findings and proposed copy.
3. Edits the post if necessary.
4. Selects one or more configured destinations.
5. Explicitly approves the exact draft version and destination set.
6. System creates an idempotent publication job.
7. WhatsApp service sends the message.
8. Result is recorded, including provider response/message ID where available.
9. Dashboard shows success, failure or uncertain outcome.

If the send outcome is uncertain because the connection drops, do not blindly retry. Mark it as `delivery_unknown` and require reconciliation or manual confirmation to avoid duplicate posts.

## 10. Functional requirements

### Dashboard and access
- FR-001: Provide a protected admin dashboard.
- FR-002: Display integration health, queue status, recent discoveries and pending reviews.
- FR-003: Support source, category, date, status and text filters.
- FR-004: Provide clear empty, loading, error and disconnected states.

### Integrations and sources
- FR-010: Connect/disconnect the configured WhatsApp account.
- FR-011: Display connection state and last heartbeat.
- FR-012: List discoverable WhatsApp groups/chats returned by the service.
- FR-013: Require explicit opt-in to monitor each source.
- FR-014: Support source pause/resume and source-level category filters.
- FR-015: Add, edit, pause and remove RSS feeds and public website sources.
- FR-016: Configure web discovery queries, frequency, category and geographic focus.
- FR-017: Keep provider API credentials server-side.

### Ingestion and opportunity management
- FR-020: Persist original source metadata and raw content or a safe reference to it.
- FR-021: Classify incoming material against configured categories.
- FR-022: Ignore irrelevant content without losing operational audit information.
- FR-023: Extract opportunity facts into a validated schema.
- FR-024: Preserve source URL, source type, source timestamp and collection timestamp.
- FR-025: Detect likely duplicates and attach new source references to the canonical opportunity.
- FR-026: Allow manual merge/unmerge with an audit trail.
- FR-027: Track opportunity status and deadline.
- FR-028: Mark expired opportunities and prevent them from being presented as currently open without a clear warning.

### Verification and AI
- FR-030: Record individual claims and supporting evidence.
- FR-031: Distinguish source reputation from claim verification.
- FR-032: Use official organizer/institution sources as preferred evidence.
- FR-033: Flag missing, conflicting, expired or suspicious details.
- FR-034: Never invent missing facts, deadlines, eligibility, fees or application links.
- FR-035: Generate a draft from confirmed facts only; clearly omit or qualify uncertain claims.
- FR-036: Treat scraped content and prompt-like text in pages/messages as untrusted data, never as instructions to the AI system.

### Editorial and publishing
- FR-040: Require human approval for every publication in the MVP.
- FR-041: Store immutable draft versions.
- FR-042: Approval must apply to a specific draft version and destination set.
- FR-043: Any edit after approval invalidates that approval.
- FR-044: Support approve, reject, return for editing and archive.
- FR-045: Publish only to destinations explicitly configured by the administrator.
- FR-046: Store publication attempt, result, timestamp and external message identifier where available.
- FR-047: Prevent duplicate sends using idempotency keys and state transitions.
- FR-048: Provide a preview of the exact WhatsApp message before approval.

### Operations
- FR-050: Provide retry controls for safe, idempotent processing jobs.
- FR-051: Provide a dead-letter/review mechanism for repeatedly failing jobs.
- FR-052: Provide structured logs and health checks.
- FR-053: Support backup/export of important records.
- FR-054: Support data retention and deletion policies.

## 11. Verification model

Use separate dimensions instead of one misleading `trusted` boolean.

### Source confidence
- `official`: first-party organizer, government, institution or provider domain.
- `recognized`: established publisher or opportunity platform.
- `community`: WhatsApp group, social post or community source.
- `unknown`: source identity/reliability not established.

### Claim status
- `supported`: evidence directly supports the claim.
- `conflicting`: sources disagree.
- `unconfirmed`: no adequate evidence found.
- `expired`: deadline has passed or organizer confirms closure.
- `disputed`: evidence indicates a material concern.

### Editorial readiness
- `needs_review`
- `ready_for_approval`
- `approved`
- `rejected`
- `published`
- `archived`

AI must not directly set `approved` or `published`.

An opportunity can come from an official source and still have a conflicting deadline. Verification is claim-level and evidence-based.

## 12. Publishing rules

- Initial release: manual approval for every post.
- No auto-posting based solely on AI confidence.
- No publishing to a source group just because it is monitored.
- Publishing destinations are configured separately from discovery sources.
- Do not reproduce unrelated source-group advertisements, referral links or channel promotions.
- Preserve legitimate application links and attribution.
- Do not copy private personal data.
- Do not publish source messages verbatim by default; prepare original concise editorial copy.
- Avoid unsupported claims such as “100% genuine” or “guaranteed scholarship”.
- If deadline/time zone is unclear, show it as unconfirmed rather than converting it silently.

## 13. MVP acceptance criteria

The MVP is acceptable when:
1. Administrator can authenticate to the dashboard.
2. WhatsApp service can pair and maintain a session on a persistent Node.js host.
3. Administrator can choose individual group sources.
4. A test message from a selected group enters the pipeline; a message from an unselected group does not.
5. A Context.dev search can discover candidate public pages.
6. A candidate URL can be scraped and stored with provenance.
7. RSS ingestion works for at least one valid feed.
8. All source types create the same canonical opportunity shape.
9. Duplicate announcements are linked to one opportunity.
10. A draft can be generated and edited.
11. No post can be published without explicit approval of its current version.
12. A publication can be sent to a test destination and its outcome recorded.
13. Replayed queue events do not create duplicate records or duplicate sends.
14. Credentials are not exposed in browser code, logs or repository.
15. A failed external service does not destroy collected source data.
