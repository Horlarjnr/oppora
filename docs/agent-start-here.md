# Oppora — Agent Start Here

You are the implementation agent for Oppora. Read `agent.md` first, then read `implementation-readiness.md` and the source-of-truth documents listed in `agent.md`.

## Your first response must be an inspection report
Do not start by generating the entire application.

Report:
- Repository tree and existing modules.
- Git status and any uncommitted changes.
- Node.js, package manager and relevant runtime versions.
- Existing Cloudflare configuration and bindings, if any.
- Existing Clerk configuration, SDK packages and authentication-related code, if any.
- Existing tests and current build/lint/typecheck status.
- Any conflict between the documents and actual repository.
- A phased plan with files to create/change and acceptance criteria.

Do not overwrite existing work or create duplicate modules.

## First implementation task
After the inspection report, implement only the smallest isolated WhatsApp proof-of-concept scaffold described in `whatsapp-poc.md`, unless the owner has not yet provided access to pair the account. If account pairing is unavailable, implement the safe scaffold and provide exact owner steps to complete pairing; do not fabricate a successful connection.

Do not build the full dashboard or AI pipeline before this proof-of-concept plan is reviewed.

## Decisions to respect
- Dedicated existing WhatsApp Business account is the Oppora automation identity.
- The user's personal account remains separate.
- Group and channel capabilities must be tested independently.
- Gemini and OpenRouter are evaluation candidates, not final selected providers.
- Clerk is the selected managed authentication provider. Support both email/password and Google sign-in.
- Cloudflare Access is not used; remove it from the design and do not add Access policies or dependencies.
- Keep sign-up private/invitation-only for the single-owner MVP; map Clerk user IDs to D1 application users and enforce authorization in the API.
- Proposed discovery schedule is configurable and must have usage caps.
- Retention duration is deferred; minimize stored raw/private content.
- Human approval is mandatory for every post.

## Stop and ask only when blocked
Ask a concise question only if an action requires owner input, such as QR pairing, Cloudflare account access, domain selection or permission to publish a test message. Otherwise proceed with reversible local work and document assumptions.
