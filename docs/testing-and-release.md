# Testing and Release Strategy — Oppora

## 1. Test pyramid

### Unit tests
- Source normalization.
- URL canonicalization.
- Category mapping.
- Opportunity fact validation.
- Duplicate key generation.
- Claim/evidence state rules.
- Draft rendering.
- Approval invalidation.
- Publication state machine.
- Retry classification.

### Contract tests
- Context.dev adapter request/response mapping.
- AI structured output schemas.
- Baileys event normalization.
- Queue event schema versioning.
- Internal WhatsApp service API.
- RSS parser output.

### Integration tests
- D1 repositories and migrations.
- R2 upload/download metadata.
- Queue producer/consumer idempotency.
- Clerk email/password and Google sign-in flows.
- Clerk session-token verification by the API (valid, expired, malformed, wrong-issuer and wrong-origin/authorized-party cases).
- Invitation/private-signup restrictions and unauthorized-user denial.
- D1 user mapping and server-side role/permission enforcement.
- Worker API authentication.
- Context.dev mocked provider responses.
- AI provider mocked responses.
- Baileys test account receive/send flow.

### End-to-end tests
- Admin login using email/password.
- Admin login using Google sign-in.
- Sign-out, session expiry and protected-route behavior.
- Attempted access by a non-invited/unauthorized account is denied.
- Admin login.
- Add and enable a source.
- Ingest a sample item.
- Generate opportunity and draft.
- Review/edit/approve.
- Publish to a dedicated test WhatsApp destination.
- Verify publication log.
- Confirm unselected group messages are ignored.

## 2. Critical safety tests

These tests are release blockers:
1. Unselected WhatsApp source is never ingested into the opportunity pipeline.
2. No post can publish without explicit approval.
3. Approval for draft version N cannot authorize version N+1.
4. Approval for destination A cannot authorize destination B.
5. Replayed queue event cannot create duplicate opportunity/source item.
6. Replayed publication event cannot cause a second send.
7. `delivery_unknown` cannot be automatically retried.
8. Expired opportunities are not presented as open.
9. AI output with invalid schema is rejected/held for review.
10. Prompt-injection text inside scraped content cannot change system behavior.
11. API keys and WhatsApp credentials do not appear in logs or browser responses.
12. SSRF protections block localhost, private IPs and cloud metadata endpoints.
13. A failed AI call does not delete the source item.
14. Disconnect/replaced-session state disables outbound publishing.

## 3. WhatsApp proof of concept gates

Before full product implementation, prove:
- Pairing works on the selected Node.js host.
- Session survives process restart.
- Credential updates are persisted.
- Selected group messages are received.
- Unselected group messages are ignored.
- Batch message events are fully processed.
- Group metadata can be listed.
- Channel update behavior is tested on the intended account.
- Outbound message can be sent to a test group.
- Reconnect works after a network interruption.
- Logged-out/replaced session is surfaced correctly.
- 48–72 hour soak test does not show memory leak or reconnect loop.

## 4. Context.dev proof of concept gates

- API key stored server-side.
- Search response mapped to internal candidate schema.
- Scrape response mapped to internal fetched-document schema.
- Answers/research response retains source URLs.
- Rate limits and provider errors handled.
- Credit/usage accounting captured where available.
- Duplicate page content is not repeatedly scraped without reason.
- No access-control bypass is attempted.
- Current API endpoint/parameters are verified against live docs at implementation time.

## 5. Release acceptance

A release is blocked by:
- Any safety test failure.
- Any credential exposure.
- Any route that can bypass approval.
- Unbounded retry behavior.
- Unresolved migration/data-loss risk.
- Missing operational alert for WhatsApp disconnection.
- Inability to reconcile uncertain sends.
- Broken source provenance.

## 6. Operational metrics

Track:
- WhatsApp connection uptime and reconnect count.
- Last successful message received.
- Source ingestion count by source type.
- Queue backlog and DLQ count.
- Discovery search/scrape volume and provider credits.
- AI requests, failures and spend.
- Opportunities created, merged and rejected.
- Review queue age.
- Publication success/failure/unknown count.
- D1 storage/query errors.
- Worker error rate and latency.

Do not collect more personal message data than needed to produce these metrics.
