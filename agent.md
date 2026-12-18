# AGENT.md --- Instructions for Coding Agents

**Project:** SignalNest\
**Purpose:** Persistent implementation rules for OpenCode or another
coding agent.\
**Read this file before making changes.**

## 1. Product identity and mission

SignalNest is an AI-powered community information curator. It accepts
content submitted by the user, extracts and organizes facts, checks for
duplicates and potential issues, rewrites content using Gemini, and
prepares approved drafts for manual publication to the user's WhatsApp
Channel and Group.

Product tagline: **Good information. Clearly delivered.**

The product is a personal productivity tool. It is not a WhatsApp
client, unofficial WhatsApp bot or social network.

## 2. Source-of-truth documents

Before implementation, read these documents completely: 1.
`docs/product.md` --- product scope, requirements and acceptance
criteria. 2. `docs/architecture.md` --- system boundaries, modules, data
model and API proposal. 3. `docs/design.md` --- brand, visual system,
navigation and screen behavior. 4. `AGENT.md` --- these coding and
workflow rules.

If files are located at the repository root rather than in `docs/`,
locate them and preserve the existing organization. If documents
conflict, stop and report the conflict rather than silently choosing a
direction.

## 3. Non-negotiable product boundaries

-   Do not connect to, control or automate the user's personal WhatsApp
    account.
-   Do not request WhatsApp OTPs, passwords, linked-device QR codes or
    session credentials.
-   Do not add Baileys, WAHA, Evolution API or similar unofficial
    personal-account automation.
-   Do not claim that the app can read the user's existing WhatsApp
    groups or followed Channels.
-   Do not claim that the app can automatically publish to the user's
    personal WhatsApp Group or Channel.
-   MVP publishing is copy-ready text plus explicit user confirmation
    after manual posting.
-   Never mark an item as published merely because the user copied its
    text.
-   Never allow Gemini output to bypass backend policy checks or
    approval rules.
-   Never treat AI confidence as proof of authenticity.
-   Preserve the original submitted content and source information.

Any proposed change to these boundaries requires explicit user approval
and a documented review of official API support, privacy, security and
account risk.

## 4. Technology constraints

Use the stack defined in `docs/architecture.md`: - Frontend: Next.js and
JavaScript. - Backend: Node.js and Express. - Database: PostgreSQL. -
ORM: Prisma. - Background jobs: Redis and BullMQ. - AI: Google Gemini
API through a backend adapter. - Validation: Zod. - Local
infrastructure: Docker Compose.

Keep frontend and backend in separate directories.

Do not introduce Vite. Do not replace Next.js with another frontend
framework.

Prefer a modular monolith. Do not create microservices for the MVP.

Do not introduce TypeScript, a new state-management library, an agent
framework, a vector database or another infrastructure dependency unless
there is a clear requirement and the user approves the architectural
change.

Use the package manager already established in the repository. If no
package manager is established, choose one and document it consistently.

## 5. Working method

### Before coding

1.  Inspect the existing repository and current Git status.
2.  Read all product documents.
3.  Identify existing code, dependencies, conventions and incomplete
    work.
4.  Compare the repository against the required architecture.
5.  Produce a concise implementation plan with phases, files to
    create/change, risks and tests.
6.  Ask for clarification only when a decision materially affects
    product behavior, security, data loss or architecture.

Do not overwrite an existing project or delete files just to match a
proposed folder tree.

### During coding

-   Work in small, verifiable steps.
-   Implement one coherent feature at a time.
-   Reuse existing components and conventions where sensible.
-   Keep business logic out of UI components and route handlers.
-   Keep provider-specific Gemini logic inside its adapter.
-   Keep source and destination integrations behind interfaces.
-   Validate all external input at system boundaries.
-   Use clear names and small modules.
-   Add tests with each important feature.
-   Update documentation when commands, environment variables, endpoints
    or behavior change.
-   Do not leave placeholder buttons or fake success states.

### After each phase

-   Run relevant tests.
-   Run linting and build checks where configured.
-   Fix regressions before moving on.
-   Summarize changed files, behavior, commands run, test results and
    known limitations.
-   Do not claim a test passed unless it was actually run and passed.

## 6. Security and privacy rules

-   Secrets belong only in backend environment variables.
-   Never expose `GEMINI_API_KEY`, database credentials, Redis
    credentials or `JWT_SECRET` to frontend code.
-   Never commit `.env` files containing real secrets.
-   Maintain `.env.example` with safe placeholders.
-   Hash passwords using bcrypt or an equivalent appropriate password
    hashing algorithm.
-   Validate request bodies, query parameters, path parameters and
    uploaded files.
-   Add authentication and authorization checks to protected endpoints.
-   Rate-limit login and expensive processing endpoints.
-   Restrict CORS to configured frontend origins.
-   Redact secrets and authorization headers from logs.
-   Use secure cookie/token settings appropriate to the deployment.
-   Avoid collecting personal data that is not needed.
-   Do not send more source content to Gemini than is necessary for the
    requested processing.

### URL fetching and SSRF

If the application fetches a submitted URL: - Allow only expected
protocols, normally HTTP and HTTPS. - Block localhost, private,
link-local and internal network addresses. - Revalidate resolved
addresses and redirects. - Apply request timeouts and response-size
limits. - Do not fetch arbitrary local files or internal service
endpoints. - Never treat a successful HTTP response as proof that an
opportunity is legitimate.

### File uploads

-   Enforce file-size limits.
-   Validate MIME type and file extension.
-   Generate safe storage names.
-   Do not execute uploaded files.
-   Keep uploaded files outside publicly executable paths.
-   Record storage metadata and handle deletion safely.

## 7. AI behavior rules

Gemini is an assistant for classification, extraction and rewriting. It
is not the source of truth.

The AI workflow must: - Preserve all material facts from the source. -
Preserve original application links and contact details. - Preserve
deadlines, eligibility requirements and conditions. - Never invent
benefits, salary, guarantees, dates, organizations or eligibility. -
Represent missing values as null or an explicit missing-information
flag. - Separate extracted facts from model-generated summaries. -
Distinguish `unverified`, `verified`, `conflicting`, `expired` and
`incomplete` where appropriate. - Explain why an item requires human
review. - Return structured data validated by Zod. - Fail safely when
output is malformed or unsupported. - Use bounded retries and handle
rate limits. - Record the model identifier and prompt version.

Do not use model confidence alone to automatically approve or publish
content.

## 8. Approval and publication rules

For MVP: - AI processing may create a draft. - Backend policy checks
determine whether it needs review. - The user must explicitly approve
the draft. - The user manually posts to WhatsApp. - The user explicitly
records whether the item was published to each destination. - Channel
and Group publication states must be tracked independently. - Rejected
content must not be offered as ready to publish unless the user
deliberately reopens it.

The UI must clearly distinguish: - Copy ready - Copied - Published
(confirmed by user)

## 9. Data integrity rules

-   Never overwrite original submitted text with AI output.
-   Keep draft revisions or a reliable edit history.
-   Use database transactions for multi-step state changes where needed.
-   Enforce valid status transitions in backend services.
-   Use unique constraints and indexes for stable identifiers and exact
    content fingerprints.
-   Make background processing idempotent where possible.
-   Avoid duplicate jobs and duplicate publication records.
-   Store timestamps consistently, preferably UTC, and render them in
    the user's local timezone.

## 10. Frontend rules

-   Follow `docs/design.md`.
-   Build reusable components for status chips, forms, cards, dialogs,
    tables, alerts and empty states.
-   Provide loading, success, empty and error states for every
    data-driven screen.
-   Make the UI responsive and keyboard accessible.
-   Use semantic HTML and visible form labels.
-   Do not rely on color alone to communicate status.
-   Keep original content, extracted facts, warnings and edited draft
    visually distinct.
-   Do not show fake analytics or hardcoded production data.
-   Do not use placeholder interactions that appear functional but do
    nothing.
-   Keep API calls in service modules rather than scattering fetch logic
    across components.

## 11. Backend rules

-   Keep route definitions thin.
-   Put business rules in service modules.
-   Put database operations behind clear data-access functions where
    appropriate.
-   Validate inputs with Zod.
-   Return consistent error responses.
-   Use centralized error handling.
-   Keep AI provider code in `integrations/ai/gemini`.
-   Keep queue processors separate from HTTP request handlers.
-   Add health/readiness endpoints without exposing sensitive
    configuration.
-   Avoid logging full submitted content by default.

## 12. Environment configuration

Maintain `.env.example` with variables such as:

``` env
NODE_ENV=development
PORT=5000
FRONTEND_URL=http://localhost:3000

DATABASE_URL=postgresql://postgres:postgres@localhost:5432/signalnest
REDIS_URL=redis://localhost:6379

JWT_SECRET=replace_with_a_long_random_secret
GEMINI_API_KEY=replace_with_your_gemini_api_key
GEMINI_MODEL=replace_with_a_supported_model
```

These are examples, not production credentials. Confirm the selected
Gemini model against current Google documentation before configuring it.
Do not hardcode model names throughout the codebase; centralize
configuration.

## 13. Testing expectations

At minimum, test: - Authentication and protected routes. - Intake
validation and persistence. - Exact duplicate detection. - Zod
validation of AI output. - Missing, conflicting and expired information
flags. - Rewriting does not drop important facts or URLs in
representative test cases. - Approval and rejection transitions. - Copy
action does not mark an item published. - User-confirmed publication
status is recorded per destination. - Queue retry and idempotency
behavior. - URL-fetch security if URL fetching is implemented.

Mock Gemini in automated tests. Tests must not require a real API key or
incur AI charges.

## 14. Documentation expectations

Maintain: - Root `README.md` with prerequisites, setup, Docker,
migrations, run commands and troubleshooting. - `.env.example`. - API
documentation or an OpenAPI specification. - Architecture and design
docs. - Database migration instructions. - Deployment notes. - Known
limitations, especially WhatsApp integration boundaries.

## 15. Definition of done

A task is done only when: - The requested behavior is implemented. -
Input validation and error handling are present. - Relevant tests are
added and pass. - The UI includes loading, empty and error states where
applicable. - Security and product boundaries are respected. -
Documentation is updated. - No fake or misleading success behavior
remains. - The coding agent reports exactly what changed and what was
verified.

## 16. First task for the coding agent

Do not immediately generate the entire application.

First inspect the repository, read the product documents, and return: 1.
Current repository assessment. 2. Proposed implementation phases. 3. Any
conflicts between existing code and the documents. 4. Required
environment variables and local prerequisites. 5. Initial database model
proposal. 6. Risks or unresolved questions.

Wait for the user's approval of the plan before making broad
architectural changes. After approval, implement the foundation in small
phases and verify each phase before proceeding.
