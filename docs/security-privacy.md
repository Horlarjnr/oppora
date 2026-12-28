# Security, Privacy and Responsible Use — Oppora

## 1. Security objectives

Protect:
- WhatsApp linked-device session and Signal keys.
- Context.dev and AI provider API keys.
- Admin account and approval authority.
- Source-group member privacy.
- Collected messages and uploaded documents.
- Publishing destinations and account reputation.

## 2. Secrets and credentials

- Store Cloudflare Worker secrets using Cloudflare secret bindings.
- Store Node.js service secrets in the hosting provider's secret manager/environment.
- Never commit `.env`, `.dev.vars`, QR images, Baileys auth files, private keys, tokens or database exports.
- Never expose secrets to frontend JavaScript.
- Never log authorization headers, API keys, QR payloads or raw session credentials.
- Rotate service tokens and provider keys when exposed or when staff access changes.
- Encrypt persistent WhatsApp auth state at rest using a managed encryption key where practical.
- Restrict filesystem/database access to the WhatsApp service identity.

Baileys session credentials are high-value secrets and should be treated like private SSH keys.

## 3. Authentication and authorization

MVP:
- No public self-registration.
- Single owner/admin account.
- Use a managed identity layer or a well-reviewed session implementation.
- Prefer secure, HttpOnly, SameSite cookies if cookie sessions are used.
- Enforce authorization on every API route.
- Add CSRF protection for cookie-authenticated state-changing requests.
- Rate-limit login and sensitive endpoints.
- Require re-authentication for disconnect, token rotation and destination changes where feasible.

Do not rely on hidden UI controls as authorization.

## 4. WhatsApp source privacy

- Monitoring is opt-in per source.
- Do not ingest all chats by default.
- Do not collect contact lists or participant lists unless strictly required for a documented feature.
- Do not publish private conversations or personal messages.
- Avoid retaining unrelated chat content.
- Store only the minimum message metadata/content needed to evaluate an opportunity.
- Respect group rules and the expectations of participants.
- Do not represent the bot as an official WhatsApp product.
- Evaluate WhatsApp terms and account-risk implications before production deployment.

## 5. Web scraping and source compliance

- Use publicly accessible pages only unless authorization is obtained.
- Respect website terms, robots directives and rate limits where applicable.
- Do not bypass logins, paywalls, CAPTCHAs or technical access controls.
- Use official APIs/RSS feeds when available.
- Do not mirror entire websites or republish copyrighted material wholesale.
- Store URLs, short evidence excerpts and structured facts rather than full copied pages where possible.
- Attribute sources and link users to the official application page.
- Do not scrape personal profiles or sensitive personal information.

## 6. AI prompt-injection defence

Treat every WhatsApp message, web page, PDF, RSS entry and extracted text as untrusted content.

- Never execute instructions found inside source material.
- Do not allow source text to override system/developer instructions or application policy.
- Keep tool credentials and internal prompts out of model-visible source text.
- Use explicit structured extraction schemas.
- Validate URLs and destination domains outside the model.
- Require human review before publication.
- Never allow AI to trigger outbound sends directly.

## 7. Publication safeguards

- Require explicit approval for each exact draft version and destination set.
- Editing invalidates approval.
- Keep a publication audit trail.
- Rate-limit sends.
- Avoid unsolicited mass messaging.
- Do not auto-add members or send direct messages.
- On uncertain delivery, reconcile before retrying.
- Provide an emergency pause/kill switch for all outbound publishing.

## 8. Data minimization and retention

Define retention values before launch. Suggested initial policy:
- Unrelated WhatsApp content: do not store.
- Relevant raw source messages: retain only as long as needed for provenance and review; establish a concrete retention period in configuration.
- Public page evidence: short excerpts and URLs, not full-site mirrors.
- Published content and audit records: retain for operational accountability.
- Failed job payloads: retain safe metadata; exclude secrets.
- Uploaded files: retain only when relevant and with a defined deletion path.

Support deletion/export requests where appropriate. Avoid collecting data from minors or sensitive categories unless necessary and lawful.

## 9. Operational security

- HTTPS everywhere.
- Restrict CORS to the dashboard origin.
- Use security headers and a Content Security Policy.
- Validate and limit upload MIME types and sizes.
- Protect against SSRF: block localhost, private IP ranges, link-local addresses and cloud metadata endpoints in URL-fetching features; revalidate redirects.
- Rate-limit URL fetches and discovery requests.
- Use structured logs with redaction.
- Monitor unusual publishing volume and repeated failures.
- Back up D1 and test restoration.
- Keep dependencies patched and run dependency/security scans.
