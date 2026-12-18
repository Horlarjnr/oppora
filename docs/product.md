# SignalNest --- Product Requirements Document

**Working name:** SignalNest\
**Tagline:** Good information. Clearly delivered.\
**Document status:** Product definition for MVP planning\
**Version:** 1.0\
**Date:** 18 December 2026

## 1. Product overview

SignalNest is an AI-powered community information curator. It helps an
individual collect useful announcements and opportunities from
communities and public sources, assess and organize the information,
rewrite it into clear WhatsApp-ready posts, and prepare it for
distribution to the user's own WhatsApp Channel and Group.

The first release is a **personal productivity tool**, not a WhatsApp
bot with direct control of the user's personal account. The user remains
in control of intake and final WhatsApp publishing.

## 2. Problem

Useful scholarships, internships, jobs, events, educational resources
and announcements are scattered across WhatsApp groups, Channels,
websites and other communities. Important information is easy to miss,
repeated posts create noise, and messages are often poorly formatted or
missing context. Rewriting and reposting manually takes time and can
introduce mistakes.

SignalNest reduces this effort while preserving source traceability and
human control.

## 3. Product vision

Make it easy to turn scattered community information into trustworthy,
useful and well-presented updates.

## 4. Target user and primary use case

### Primary user

An individual who follows multiple WhatsApp groups and Channels and
curates useful information for their own WhatsApp Channel and Group.

### Core use case

1.  The user finds a useful message in a WhatsApp group or Channel.
2.  The user submits it to SignalNest by pasting text, adding a link, or
    uploading supported media in the dashboard.
3.  SignalNest extracts facts, categorizes the content, checks for
    duplicates and obvious issues, and drafts a polished version.
4.  The user reviews the original and edited content, corrects it if
    necessary, and approves or rejects it.
5.  SignalNest provides the approved text for the user to copy and
    publish manually to WhatsApp.
6.  SignalNest records the publication status when the user confirms
    that it was posted.

## 5. Goals

-   Reduce the time required to curate and rewrite useful announcements.
-   Improve readability, structure and consistency of WhatsApp posts.
-   Preserve important facts, links, dates, eligibility conditions and
    contact details.
-   Detect duplicate, expired, incomplete or suspicious content where
    possible.
-   Keep the user in control of sensitive decisions and final
    publication.
-   Learn the user's preferred writing style from explicit preferences
    and feedback.
-   Keep the core product independent of any one content source or
    publishing channel.

## 6. Non-goals for the MVP

-   Logging into or controlling the user's personal WhatsApp account.
-   Automatically reading all existing WhatsApp groups or followed
    Channels.
-   Automatically publishing to personal WhatsApp groups or Channels.
-   Bypassing WhatsApp's official APIs or account safeguards.
-   Guaranteeing that an opportunity or source is authentic.
-   Training or fine-tuning a foundation model.
-   Building a multi-user SaaS platform, billing system or public
    marketplace.
-   Scraping websites that prohibit it or bypassing access controls.

These boundaries may be revisited only if official, permitted
integrations become available and are separately reviewed.

## 7. Supported content categories

-   Scholarships and grants
-   Internships and industrial training
-   Jobs and career opportunities
-   Education, courses and learning resources
-   Events, conferences and workshops
-   General announcements and community updates

The category system should be extensible. Unknown or mixed content
should be classified as `other` or `needs_review`, not forced into an
incorrect category.

## 8. Intake methods

### MVP intake

-   Paste message text into a dashboard form.
-   Submit a source URL.
-   Add source name/type and optional date received.
-   Upload supported images or documents for extraction where
    technically feasible.
-   Add an optional note explaining why the content is relevant.

### Future intake adapters

-   RSS feeds and permitted public feeds.
-   Approved website integrations.
-   Email newsletters or forwarding inboxes.
-   Official APIs from other platforms where permitted.
-   WhatsApp integration only where Meta provides a supported API for
    the exact use case.

Every intake method must produce the same normalized internal content
record.

## 9. Core functional requirements

### FR-01 --- Authentication

The application must provide secure single-user authentication for the
initial release. Passwords must be hashed with bcrypt or an equivalent
secure password hashing function. Sessions/tokens must be handled
securely.

### FR-02 --- Content submission

The user must be able to submit text, a URL, source metadata and
optional attachments. Required fields and file limits must be validated
by the backend.

### FR-03 --- Original preservation

The application must retain the original submitted text, source details,
submitted time and attachment references. AI rewriting must never
overwrite the original.

### FR-04 --- Categorization

The AI workflow must classify content into supported categories and
provide a reason or extracted evidence. Low-confidence or ambiguous
classifications must be flagged for review.

### FR-05 --- Fact extraction

Extract, when present: - Organization/provider name - Opportunity or
announcement title - Application/event link - Deadline and event dates -
Eligibility requirements - Location or delivery mode - Benefits or
compensation - Required documents - Contact details - Source attribution

Missing information must remain missing. The AI must not fill gaps with
guesses.

### FR-06 --- Content quality and risk checks

The system should flag: - Expired deadlines or past event dates -
Missing or malformed links - Suspicious or unrelated domains -
Conflicting dates or eligibility details - Claims that cannot be
supported by the submitted material - Duplicate or near-duplicate
content - Incomplete information requiring human review

A model-generated confidence score is not proof of authenticity.
Verification status must be distinct from AI confidence.

### FR-07 --- Rewriting

Generate one WhatsApp-ready draft using the user's selected writing
style. Initial styles: - Professional and concise - Engaging and
social-media-friendly - Balanced (default)

Preserve all material facts and conditions. Keep URLs unchanged unless
the user explicitly edits them. Do not invent urgency, guarantees,
benefits or eligibility conditions.

### FR-08 --- Review and approval

The user must be able to compare original and rewritten content, edit
the draft, approve it, reject it, or request a rewrite. The application
must record the decision and relevant timestamps.

### FR-09 --- Publishing assistant

For MVP, provide: - Copy approved message to clipboard. - Show intended
destinations: user's WhatsApp Channel and Group. - Allow the user to
mark each destination as published. - Record publication time and
optional notes. - Avoid claiming a post was published unless the user
confirms it.

### FR-10 --- Duplicate detection

Use normalized text and URL/content fingerprints to identify exact
duplicates. Similarity-based detection may suggest possible duplicates
but must not silently discard content.

### FR-11 --- Feedback and preferences

Allow the user to save writing preferences, preferred structure, emoji
policy, tone, signature/attribution preferences and examples of
preferred edits. Feedback should improve prompts and future drafts
without silently changing historical posts.

### FR-12 --- Audit history

Record content processing stages, AI model/version, approval actions,
edits, publishing confirmations and errors. Avoid logging secrets or
unnecessary personal information.

### FR-13 --- Search and filters

Allow filtering by category, status, source, date, approval state and
publication state. Provide keyword search.

### FR-14 --- Scheduling

MVP may support a planned publication date/time as a reminder and queue
state. It must not imply automatic WhatsApp publishing. Scheduling
should trigger an in-app reminder or show items due for manual
publication.

## 10. Approval policy

The application must support three decisions: - `AUTO_ELIGIBLE`: content
passed deterministic policy checks and may be marked ready for user
review or an explicitly enabled internal auto-approval policy. -
`REQUIRES_REVIEW`: incomplete, ambiguous, high-impact, suspicious,
conflicting or low-confidence content. - `REJECTED`: irrelevant,
duplicate confirmed by user, clearly expired or otherwise disallowed by
configured rules.

**MVP safety default:** no content is automatically sent to WhatsApp. A
user must explicitly approve the draft and manually publish it. Any
future auto-approval must be separately enabled, auditable and must not
bypass the manual WhatsApp publishing boundary.

## 11. User experience and key screens

1.  Login
2.  Dashboard overview
3.  Submit content
4.  Incoming content list
5.  Content review/detail (original, extracted facts, checks, edited
    draft)
6.  Approval queue
7.  Published history
8.  Sources and source notes
9.  Writing preferences and examples
10. AI settings (model/configuration, safe limits, prompt version)
11. Activity logs
12. Settings

The UI should be responsive, clean and focused on fast review. It should
make the original source and any warnings easy to see.

## 12. Key data entities

-   User
-   Source
-   IncomingItem
-   Attachment
-   ExtractedFact
-   ProcessedDraft
-   ContentCheck
-   ApprovalDecision
-   Destination
-   PublicationRecord
-   WritingPreference
-   WritingExample
-   Feedback
-   AgentRun
-   AuditEvent

Use stable IDs, timestamps and explicit statuses. Store source URLs and
content hashes where appropriate.

## 13. Success metrics

Track: - Number of items submitted and processed. - Median time from
submission to approved draft. - Percentage of drafts accepted with no
edits. - Average number of edits per accepted draft. - Duplicate
detection precision based on user feedback. - Percentage of items
flagged for review. - Percentage of approved items manually marked
published. - AI processing failure rate and cost per processed item.

Do not optimize for publication volume at the expense of factual
accuracy.

## 14. MVP acceptance criteria

The MVP is ready for user testing when: - The user can sign in
securely. - The user can submit text and links with source details. -
Original content is preserved. - Gemini can return structured category,
extracted facts, risk flags and a rewritten draft. - Backend validation
rejects malformed AI output. - The user can edit, approve or reject
drafts. - The user can copy approved text and record manual publication
to each destination. - Search, filters and activity history work. -
Duplicate checks identify exact duplicates. - The app can run locally
with documented Docker instructions. - Secrets are stored only in
backend environment variables. - Tests cover the core workflow and
important safety rules.

## 15. Product principles

1.  **Accuracy before polish.** Never make a message more attractive by
    changing its facts.
2.  **Source traceability.** Every draft must link back to its submitted
    source.
3.  **Human control.** The user owns approval and final WhatsApp
    publishing.
4.  **Privacy by design.** Collect only the information required to
    process the content.
5.  **Safe integration.** Do not automate personal WhatsApp through
    unofficial session control.
6.  **Replaceable integrations.** Source adapters and destination
    adapters must not be coupled to AI logic.
7.  **Transparent uncertainty.** Clearly distinguish verified,
    unverified, incomplete and conflicting information.
