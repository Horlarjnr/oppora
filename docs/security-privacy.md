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
- Store the Clerk secret key and any Clerk webhook signing secret using the API host/platform secret manager; never expose them to the frontend.
- Store Node.js service secrets in the hosting provider's secret manager/environment.
- Never commit `.env`, `.dev.vars`, QR images, Baileys auth files, private keys, tokens or database exports.
- Never expose secrets to frontend JavaScript.
- Never log authorization headers, API keys, QR payloads or raw session credentials.
- Rotate service tokens and provider keys when exposed or when staff access changes.
- Encrypt persistent WhatsApp auth state at rest using a managed encryption key where practical.
- Restrict filesystem/database access to the WhatsApp service identity.

Baileys session credentials are high-value secrets and should be treated like private SSH keys.

## 3. Authentication and authorization

MVP authentication provider: **Clerk**.
- Support email/password and Google sign-in through Clerk-managed flows/components.
- Keep registration private/invitation-only; no unrestricted public self-registration.
- Explicitly authorize the initial owner account. Do not assume that any successfully authenticated Clerk user is automatically an Oppora administrator.
- Map Clerk's stable user ID to an application user record in D1. Keep application roles and permissions in D1 and enforce them server-side on every protected API route.
- Verify Clerk session tokens on the API using a maintained Clerk SDK or a correctly configured JWT/JWKS verifier compatible with the runtime. Validate signature, issuer, expiry and authorized party/audience as applicable to the Clerk token configuration.
- Never trust role, approval or ownership values supplied only by the browser or mutable client-side metadata.
- Use Clerk's supported session lifecycle, sign-out and revocation behavior. Do not invent a parallel password/session system.
- Keep Clerk secret keys and OAuth client secrets server-side. The Clerk publishable key may be used in the frontend as documented by Clerk.
- Configure allowed origins, callback/redirect URLs and Google OAuth credentials explicitly for each environment.
- If Clerk webhooks are used to synchronize user lifecycle events, verify webhook signatures and make handlers idempotent.
- Rate-limit sensitive application endpoints and require fresh authentication for especially sensitive actions where feasible.
- Cloudflare Access is not part of the system and must not be configured as an authentication layer.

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
