# API and Event Contracts — Oppora

## 1. API conventions

Base path: `/api/v1`

- JSON request/response bodies.
- ISO-8601 UTC timestamps.
- UUID/ULID resource IDs.
- Validate requests at the API boundary.
- Use cursor pagination for potentially large collections.
- Use consistent error shape.
- Never return secrets, Baileys auth state or private provider response payloads.

Example success:
```json
{
  "data": {},
  "meta": { "requestId": "req_..." }
}
```

Example error:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request could not be validated.",
    "details": []
  },
  "meta": { "requestId": "req_..." }
}
```

## 2. Dashboard API surface

### Health and overview
- `GET /health`
- `GET /api/v1/overview`
- `GET /api/v1/operations/health`

### Sources
- `GET /api/v1/sources`
- `POST /api/v1/sources`
- `PATCH /api/v1/sources/:id`
- `POST /api/v1/sources/:id/enable`
- `POST /api/v1/sources/:id/disable`
- `DELETE /api/v1/sources/:id` (soft delete/tombstone policy)

### WhatsApp connection
- `GET /api/v1/integrations/whatsapp/status`
- `POST /api/v1/integrations/whatsapp/pairing`
- `POST /api/v1/integrations/whatsapp/disconnect`
- `GET /api/v1/integrations/whatsapp/chats`
- `POST /api/v1/integrations/whatsapp/sync-chats`

The pairing endpoint returns a short-lived QR/pairing payload only to an authenticated administrator. Never persist QR images as public assets.

### Discovery
- `GET /api/v1/discovery/queries`
- `POST /api/v1/discovery/queries`
- `PATCH /api/v1/discovery/queries/:id`
- `POST /api/v1/discovery/queries/:id/run`
- `GET /api/v1/discovery/runs`

### Opportunities
- `GET /api/v1/opportunities`
- `GET /api/v1/opportunities/:id`
- `PATCH /api/v1/opportunities/:id`
- `POST /api/v1/opportunities/:id/merge`
- `POST /api/v1/opportunities/:id/unmerge`

### Review and drafts
- `GET /api/v1/review-queue`
- `GET /api/v1/drafts/:id`
- `POST /api/v1/drafts/:id/versions`
- `POST /api/v1/drafts/:id/approve`
- `POST /api/v1/drafts/:id/reject`
- `POST /api/v1/drafts/:id/request-changes`

Approval request must include `draftVersionId` and explicit `destinationIds`. Server verifies the version is current and the destinations are enabled.

### Publishing
- `GET /api/v1/publications`
- `GET /api/v1/publications/:id`
- `POST /api/v1/publications/:id/reconcile`
- `POST /api/v1/publications/:id/retry` (only for safe retryable failure; reject if delivery is unknown)

## 3. Internal WhatsApp service API

The Node.js WhatsApp service should call a narrowly scoped internal API:
- `POST /api/v1/internal/whatsapp/events` — normalized inbound event batch.
- `POST /api/v1/internal/whatsapp/heartbeat` — connection state and version.
- `GET /api/v1/internal/whatsapp/pending-publications` — claim next authorized jobs, if polling model is chosen.
- `POST /api/v1/internal/whatsapp/publications/:id/result` — report send outcome.
- `GET /api/v1/internal/whatsapp/sources` — enabled source allowlist/config snapshot.

Authenticate with a dedicated service token, rotate it, rate-limit it and scope it to these endpoints. Prefer short-lived signed requests if operationally feasible.

## 4. Normalized source event

```json
{
  "schemaVersion": 1,
  "eventId": "evt_unique",
  "source": {
    "sourceId": "src_...",
    "sourceType": "whatsapp_group",
    "externalId": "group-jid"
  },
  "item": {
    "externalItemId": "provider-message-id",
    "title": null,
    "text": "Original announcement text",
    "url": null,
    "publishedAt": null,
    "collectedAt": "2026-12-27T10:00:00.000Z",
    "contentHash": "sha256:..."
  },
  "provenance": {
    "provider": "baileys",
    "providerVersion": "pinned-version"
  }
}
```

Allowed `sourceType` values initially:
`whatsapp_group`, `whatsapp_channel`, `web_search`, `web_page`, `rss_feed`, `manual`.

## 5. Queue event envelope

```json
{
  "schemaVersion": 1,
  "eventId": "evt_...",
  "jobId": "job_...",
  "eventType": "source.item.received",
  "occurredAt": "2026-12-27T10:00:00.000Z",
  "entityId": "source_item_id",
  "correlationId": "corr_...",
  "attempt": 0
}
```

Do not put full raw message bodies, API keys or authentication state into queue payloads. Fetch canonical data from D1 by ID.

## 6. Publication job contract

A publication job must reference:
- `publicationJobId`
- `approvalId`
- `draftVersionId`
- `destinationId`
- `idempotencyKey`
- `approvedAt`

WhatsApp service must reject a job if approval is missing, revoked, stale or does not include the destination. Prefer a server-issued signed short-lived authorization token or internal job claim endpoint rather than trusting arbitrary job JSON.

## 7. Status and error codes

Suggested codes:
- `AUTH_REQUIRED`
- `FORBIDDEN`
- `VALIDATION_ERROR`
- `NOT_FOUND`
- `SOURCE_DISABLED`
- `INTEGRATION_DISCONNECTED`
- `APPROVAL_REQUIRED`
- `APPROVAL_STALE`
- `DESTINATION_DISABLED`
- `DUPLICATE_EVENT`
- `RATE_LIMITED`
- `PROVIDER_UNAVAILABLE`
- `DELIVERY_UNKNOWN`
- `INTERNAL_ERROR`

## 8. Realtime dashboard updates

MVP may use polling (e.g. 15–30 seconds) for connection status and review counts. Do not add WebSockets until the UX needs justify it. If live updates are added later, use a Cloudflare-supported persistent coordination design and keep database state canonical.
