# SignalNest --- Technical Architecture

**Document status:** Proposed MVP architecture\
**Version:** 1.0\
**Date:** 18 December 2026

## 1. Architecture summary

SignalNest is a modular monolith for the first release, with a Next.js
frontend and a Node.js/Express backend. PostgreSQL stores application
data, Prisma manages database access, Redis and BullMQ handle
asynchronous processing, and Gemini provides AI capabilities.

The architecture deliberately separates: - Content intake from content
processing. - AI orchestration from WhatsApp-specific behavior. -
Approval decisions from publication records. - Source adapters from
destination adapters.

The MVP does not connect to or control the user's personal WhatsApp
account. It prepares content for manual publication.

## 2. System context

``` mermaid
flowchart TD
    U[User] --> FE[Next.js Dashboard]
    FE --> API[Express REST API]
    API --> DB[(PostgreSQL)]
    API --> Q[BullMQ Queue]
    Q --> W[Processing Worker]
    W --> AI[Gemini API]
    W --> DB
    API --> DB
    FE -->|Copy approved draft| U
    U -->|Manual post| WA[WhatsApp Group / Channel]
    U -->|Submit source content| FE
```

## 3. Technology choices

  -----------------------------------------------------------------------
  Layer                   Technology              Responsibility
  ----------------------- ----------------------- -----------------------
  Web application         Next.js, JavaScript     Dashboard and user
                                                  interface

  API                     Node.js, Express        Business logic and REST
                                                  endpoints

  Database                PostgreSQL              Persistent application
                                                  data

  ORM                     Prisma                  Schema, migrations and
                                                  typed data access

  Queue                   Redis + BullMQ          Background AI
                                                  processing and retries

  AI provider             Google Gemini API       Classification,
                                                  extraction, rewriting

  Validation              Zod                     Request and AI response
                                                  validation

  Authentication          JWT + bcrypt            Initial single-user
                                                  authentication

  Local environment       Docker Compose          PostgreSQL and Redis
                                                  services

  Tests                   Node test runner or     Unit and API
                          Jest/Vitest; Supertest  integration tests
  -----------------------------------------------------------------------

Use JavaScript consistently for the initial codebase unless a deliberate
project-wide TypeScript decision is made before implementation. Do not
mix module systems or add dependencies without a clear need.

## 4. Repository layout

``` text
signalnest/
├── frontend/
│   ├── app/
│   ├── components/
│   ├── features/
│   ├── hooks/
│   ├── lib/
│   ├── services/
│   ├── public/
│   └── package.json
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   ├── intake/
│   │   │   ├── content/
│   │   │   ├── processing/
│   │   │   ├── approvals/
│   │   │   ├── publishing/
│   │   │   ├── preferences/
│   │   │   ├── analytics/
│   │   │   └── audit/
│   │   ├── integrations/
│   │   │   ├── ai/
│   │   │   │   └── gemini/
│   │   │   ├── sources/
│   │   │   └── destinations/
│   │   ├── queues/
│   │   ├── middleware/
│   │   ├── shared/
│   │   ├── app.js
│   │   └── server.js
│   ├── prisma/
│   │   └── schema.prisma
│   ├── tests/
│   └── package.json
├── infrastructure/
│   └── docker-compose.yml
├── docs/
│   ├── product.md
│   ├── architecture.md
│   ├── design.md
│   └── agent.md
├── .env.example
├── .gitignore
└── README.md
```

## 5. Backend module responsibilities

### Auth

-   Login/logout and current-user endpoints.
-   Password hashing and token/session handling.
-   Authentication middleware and rate limits.
-   Single-user MVP assumption; keep user ownership fields in the schema
    for future extension.

### Intake

-   Accept text, URLs, metadata and attachments.
-   Normalize submissions into a common internal format.
-   Validate file types and sizes.
-   Save original content before queueing processing.

### Content

-   List, search, filter and retrieve incoming items.
-   Store extracted facts, checks and generated drafts.
-   Maintain status transitions and content version history.

### Processing

-   Orchestrate deterministic checks and Gemini tasks.
-   Validate structured AI output with Zod.
-   Apply policy rules after model output.
-   Save model identifier, prompt version and processing result.

### Approvals

-   Compare original and draft.
-   Support edit, approve, reject and request-regeneration actions.
-   Record actor, decision, reason and timestamps.

### Publishing

-   Copy-ready output and destination tracking.
-   Create publication records only after explicit user action.
-   Track per-destination status independently.
-   Do not send messages to WhatsApp in MVP.

### Preferences

-   Store tone, formatting, emoji, attribution and message-length
    preferences.
-   Store user-provided writing examples and feedback.
-   Version preferences or prompt configuration so changes are
    traceable.

### Analytics and audit

-   Aggregate processing and publishing metrics.
-   Record significant state changes.
-   Redact secrets and minimize sensitive content in logs.

## 6. Integration boundaries

### AI provider adapter

Expose an internal interface such as:

``` js
{
  classifyAndExtract(input, options),
  rewriteContent(input, preferences, options),
  assessContent(input, extractedFacts, options)
}
```

The Gemini adapter owns provider-specific SDK calls. The rest of the
application must not depend directly on Gemini SDK response formats.

Read the API key and selected model from backend environment variables.
Never expose them to the browser or commit them to source control.
Handle rate limits, timeouts, invalid responses and provider errors.

### Source adapter interface

Future source connectors should normalize input to a common shape:

``` js
{
  sourceType: "manual",
  sourceName: "User submission",
  sourceUrl: null,
  originalText: "Original submitted message",
  receivedAt: "ISO-8601 timestamp",
  attachments: []
}
```

The MVP implements `manual` intake only. Future RSS, email or other
connectors must be added as separate adapters and must comply with the
source's access rules.

### Destination adapter interface

Model destinations independently from the publishing mechanism. The MVP
implements a `manual` destination workflow: prepare text, copy it, and
let the user confirm publication.

Do not implement a Baileys, WAHA, Evolution API or other unofficial
WhatsApp session-control adapter for the user's personal account.
Reconsider only if the user explicitly changes the risk preference and
after a separate policy/security review. Official Meta APIs may be
integrated only for use cases they actually support.

## 7. Content processing pipeline

``` mermaid
flowchart TD
    A[Submit content] --> B[Validate request]
    B --> C[Persist original]
    C --> D[Create processing job]
    D --> E[Normalize and fingerprint]
    E --> F{Exact duplicate?}
    F -->|Yes| G[Flag duplicate]
    F -->|No| H[Extract facts and classify]
    H --> I[Run deterministic checks]
    I --> J[Gemini rewrite]
    J --> K[Validate structured response]
    K --> L[Apply backend policy rules]
    L --> M[Save draft and warnings]
    M --> N[User review]
    N -->|Approve| O[Ready to publish]
    N -->|Edit| P[Save edited version]
    P --> N
    N -->|Reject| R[Rejected]
    O --> S[Copy and manually publish]
    S --> T[User confirms destination status]
```

### Processing sequence

1.  Validate and persist the original submission.
2.  Generate a normalized content fingerprint.
3.  Detect exact duplicates and suggest near-duplicates.
4.  Extract facts and classify the content.
5.  Run deterministic date, URL and required-field checks.
6.  Ask Gemini to produce a rewrite and structured warnings.
7.  Validate output with Zod.
8.  Apply backend policy rules; model output cannot override these
    rules.
9.  Save the result and show the user the original alongside the draft.
10. Wait for an explicit user decision.

### Suggested AI response contract

``` json
{
  "category": "internship",
  "relevance": "relevant",
  "summary": "Short factual summary",
  "facts": {
    "organization": null,
    "title": null,
    "deadline": null,
    "eventDate": null,
    "eligibility": [],
    "location": null,
    "benefits": [],
    "applicationUrl": null,
    "contactDetails": []
  },
  "verificationStatus": "unverified",
  "riskFlags": [],
  "missingInformation": [],
  "editedContent": "WhatsApp-ready draft",
  "requiresHumanReview": true
}
```

Treat this as a contract to validate, not as a guarantee that the
model's claims are true. Use enums and nullable fields in the actual Zod
schema. Reject malformed output and retry only within bounded limits.

## 8. Data model proposal

The coding agent should refine relations and indexes before creating
migrations.

  -----------------------------------------------------------------------
  Model                               Purpose / important fields
  ----------------------------------- -----------------------------------
  User                                email, passwordHash, createdAt

  Source                              name, type, sourceUrl, notes,
                                      isActive

  IncomingItem                        sourceId, originalText,
                                      normalizedText, sourceUrl,
                                      contentHash, receivedAt, status

  Attachment                          incomingItemId, storageKey,
                                      mimeType, size, extractedText

  ProcessedDraft                      incomingItemId, version, category,
                                      editedContent, model, promptVersion

  ExtractedFact                       processedDraftId, key, value,
                                      evidence, confidence

  ContentCheck                        incomingItemId, checkType, status,
                                      details

  ApprovalDecision                    processedDraftId, decision, reason,
                                      decidedAt

  Destination                         name, type, isActive

  PublicationRecord                   processedDraftId, destinationId,
                                      status, publishedAt, notes

  WritingPreference                   userId, preferenceKey,
                                      preferenceValue

  WritingExample                      userId, originalText,
                                      preferredText, notes

  Feedback                            processedDraftId, feedbackType,
                                      reason, createdAt

  AgentRun                            incomingItemId, stage, status,
                                      model, promptVersion, errorCode

  AuditEvent                          actorId, entityType, entityId,
                                      action, metadata, createdAt
  -----------------------------------------------------------------------

Use JSONB only for flexible metadata, not as a substitute for core
relational fields. Add indexes for status, category, receivedAt,
contentHash and foreign keys. Consider PostgreSQL full-text search for
MVP before adding a separate search engine.

## 9. State model

Suggested `IncomingItem.status` values: - `submitted` - `queued` -
`processing` - `needs_review` - `ready_for_approval` - `approved` -
`rejected` - `failed` - `archived`

Suggested `PublicationRecord.status` values: - `not_started` -
`ready_to_copy` - `copied` - `published_confirmed` - `failed` -
`cancelled`

Do not infer `published_confirmed` from a copy action. The user must
explicitly confirm it.

## 10. API surface proposal

Use `/api/v1` prefix and consistent JSON envelopes.

### Auth

-   `POST /api/v1/auth/login`
-   `POST /api/v1/auth/logout`
-   `GET /api/v1/auth/me`

### Intake and content

-   `POST /api/v1/items`
-   `GET /api/v1/items`
-   `GET /api/v1/items/:id`
-   `PATCH /api/v1/items/:id`
-   `POST /api/v1/items/:id/reprocess`
-   `POST /api/v1/items/:id/archive`

### Drafts and approvals

-   `GET /api/v1/items/:id/drafts`
-   `PATCH /api/v1/drafts/:id`
-   `POST /api/v1/drafts/:id/approve`
-   `POST /api/v1/drafts/:id/reject`
-   `POST /api/v1/drafts/:id/regenerate`

### Publishing

-   `GET /api/v1/drafts/:id/publishing`
-   `POST /api/v1/drafts/:id/copy-ready`
-   `POST /api/v1/drafts/:id/publications`
-   `PATCH /api/v1/publications/:id`

### Preferences and insights

-   `GET /api/v1/preferences`
-   `PATCH /api/v1/preferences`
-   `POST /api/v1/examples`
-   `GET /api/v1/analytics/overview`
-   `GET /api/v1/audit-events`

The exact endpoint design can change, but authorization, validation,
status transitions and error semantics must remain consistent.

## 11. Queue and reliability

Use BullMQ for AI processing jobs. Jobs should: - Be idempotent where
possible. - Have bounded retries with exponential backoff. - Have
explicit timeout limits. - Store failure details without leaking
secrets. - Avoid duplicate processing on repeated requests. - Support
graceful worker shutdown. - Be observable through structured logs.

Do not enqueue a job before the original item is safely persisted.

## 12. Security and privacy

-   Keep `GEMINI_API_KEY`, `JWT_SECRET`, database credentials and Redis
    credentials on the server.
-   Provide `.env.example` with placeholders only.
-   Validate and sanitize all API inputs.
-   Enforce upload limits and MIME-type checks.
-   Protect against SSRF when fetching submitted URLs: restrict
    protocols, block private/internal IP ranges, re-check redirects and
    set timeouts.
-   Rate-limit authentication and expensive AI endpoints.
-   Use secure password hashing and appropriate token expiry.
-   Avoid storing WhatsApp session credentials or QR-derived secrets.
-   Redact authorization headers and API keys from logs.
-   Restrict CORS to configured frontend origins.
-   Use HTTPS in deployed environments.
-   Provide data deletion/export strategy before public multi-user use.

## 13. Local development and deployment

### Local

Docker Compose should run PostgreSQL and Redis. The frontend and backend
may run locally during development or in containers if documented
clearly.

The README must explain: 1. Prerequisites. 2. Environment setup. 3.
Docker startup. 4. Prisma generate and migrate commands. 5. Backend
startup. 6. Frontend startup. 7. Test execution. 8. Common
troubleshooting.

### Production

Deploy frontend, backend/worker, PostgreSQL and Redis as separate
services or managed equivalents. Use a persistent database, private
network access where available, backups, health checks, error monitoring
and secret management.

## 14. Testing strategy

-   Unit tests for validators, normalizers, duplicate detection and
    policy rules.
-   AI adapter tests with mocked provider responses.
-   Tests for malformed or unsafe model output.
-   API integration tests for authentication, intake, approval and
    publication status.
-   Queue retry/idempotency tests.
-   End-to-end test for submit → process → review → approve → copy →
    user-confirmed publication.
-   Security tests for URL fetching and upload validation.

## 15. Architecture decisions

-   Start with a modular monolith, not microservices.
-   Keep the AI provider behind an adapter.
-   Use manual intake and manual publishing in MVP.
-   Do not use unofficial personal WhatsApp automation.
-   Do not use AI confidence as an authenticity guarantee.
-   Do not automatically publish to WhatsApp in MVP.
-   Keep all important status transitions in backend services, not
    frontend-only logic.
