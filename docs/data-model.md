# Data Model — Oppora

## 1. Data design principles

- D1 is the canonical relational store.
- Use generated UUID/ULID identifiers; do not expose sequential internal IDs unnecessarily.
- Store timestamps in UTC ISO-8601.
- Keep raw source content separate from normalized opportunity facts.
- Preserve multiple source references for one opportunity.
- Keep claim-level evidence rather than one opaque verification score.
- Version drafts and bind approval to an exact version.
- Record all consequential administrative actions in an audit log.
- Store binary files in R2 and only object metadata/keys in D1.

## 2. Core entities

### `source_connections`
Represents a provider account/session, e.g. WhatsApp account or Context.dev connection metadata.
Fields: `id`, `provider`, `display_name`, `status`, `last_connected_at`, `last_heartbeat_at`, `created_at`, `updated_at`.
Never store raw credentials in this table.

### `sources`
An individual input source.
Fields: `id`, `connection_id` nullable, `source_type`, `external_id`, `name`, `url` nullable, `enabled`, `source_confidence`, `category_filters_json`, `region_filters_json`, `last_checked_at`, `created_at`, `updated_at`.
Unique key should prevent duplicate provider/source registrations.

### `source_items`
A normalized raw item collected from a source.
Fields: `id`, `source_id`, `external_item_id`, `canonical_url` nullable, `title` nullable, `raw_text`, `raw_payload_json` optional/minimized, `source_published_at` nullable, `collected_at`, `content_hash`, `processing_status`, `retention_expires_at` nullable.
Unique key: `(source_id, external_item_id)` where possible. For WhatsApp use remote JID + message ID in a stable unique key.

### `opportunities`
Canonical opportunity.
Fields: `id`, `title`, `slug`, `summary`, `category_id`, `organizer_name`, `opportunity_type`, `geographic_scope`, `eligible_regions_json`, `audience_json`, `benefits_json`, `eligibility_json`, `requirements_json`, `application_steps_json`, `application_url`, `deadline_at` nullable, `deadline_timezone` nullable, `start_at` nullable, `end_at` nullable, `status`, `created_at`, `updated_at`, `last_verified_at` nullable.
Do not force unknown fields into fabricated values; allow nullable/unknown values.

### `opportunity_sources`
Join table connecting opportunities to source items.
Fields: `id`, `opportunity_id`, `source_item_id`, `relationship_type`, `created_at`.
Unique key: `(opportunity_id, source_item_id)`.

### `claims`
Atomic factual claims about an opportunity.
Fields: `id`, `opportunity_id`, `claim_type`, `claim_text`, `normalized_value_json`, `claim_status`, `created_at`, `updated_at`.
Examples: application deadline, eligible country, award amount, official application URL.

### `evidence_items`
Evidence supporting or contradicting claims.
Fields: `id`, `claim_id`, `source_item_id` nullable, `source_url`, `source_title`, `source_classification`, `evidence_excerpt`, `assessment`, `retrieved_at`, `created_at`.
Do not store long copyrighted page content unnecessarily; store a short relevant excerpt and source reference.

### `drafts`
Logical draft container for an opportunity and destination-ready message.
Fields: `id`, `opportunity_id`, `status`, `created_at`, `updated_at`.

### `draft_versions`
Immutable message versions.
Fields: `id`, `draft_id`, `version_number`, `body_text`, `language`, `editorial_notes`, `created_by`, `created_at`.
Unique key: `(draft_id, version_number)`.

### `destinations`
Explicitly configured outbound WhatsApp group/channel destinations.
Fields: `id`, `provider`, `external_id`, `name`, `destination_type`, `enabled`, `created_at`, `updated_at`.
A source and a destination are different concepts even if they point to the same WhatsApp group.

### `approvals`
Approval of an exact draft version for an exact destination set.
Fields: `id`, `draft_version_id`, `approved_by`, `approved_at`, `destination_snapshot_json`, `status`, `revoked_at` nullable.
Approval cannot be reused after the draft version changes.

### `publication_jobs`
Fields: `id`, `draft_version_id`, `approval_id`, `destination_id`, `status`, `idempotency_key`, `scheduled_at` nullable, `created_at`, `updated_at`.
Unique key: `idempotency_key`.

### `publication_attempts`
Fields: `id`, `publication_job_id`, `attempt_number`, `started_at`, `finished_at` nullable, `status`, `provider_message_id` nullable, `error_code` nullable, `error_message_safe` nullable, `result_json` minimized.
A `delivery_unknown` status must not automatically retry.

### `discovery_queries`
Fields: `id`, `name`, `query_text`, `category_id` nullable, `region_scope_json`, `audience_json`, `frequency_minutes`, `enabled`, `last_run_at`, `created_at`, `updated_at`.

### `audit_events`
Fields: `id`, `actor_type`, `actor_id` nullable, `action`, `entity_type`, `entity_id`, `before_json` nullable, `after_json` nullable, `ip_hash` nullable, `created_at`.
Do not put secrets or full private messages into audit payloads.

### `integration_jobs`
Fields: `id`, `provider`, `job_type`, `status`, `attempts`, `idempotency_key`, `payload_ref_json`, `last_error_safe`, `created_at`, `updated_at`.
Useful for operations and job reconciliation.

## 3. Lifecycle states

Source item processing:
`received -> filtered | queued -> processing -> processed | failed | needs_review`

Opportunity status:
`candidate -> active -> expired | withdrawn | archived`

Editorial status:
`draft -> needs_review -> approved -> published`
Alternative transitions: `needs_review -> rejected`, `approved -> revoked`, `published -> archived`.

Publication status:
`queued -> sending -> sent | failed | delivery_unknown`
Only known-safe transient failures may transition from `failed` back to `queued`.

## 4. Relationship overview

```mermaid
erDiagram
  SOURCES ||--o{ SOURCE_ITEMS : produces
  SOURCE_ITEMS ||--o{ OPPORTUNITY_SOURCES : references
  OPPORTUNITIES ||--o{ OPPORTUNITY_SOURCES : aggregates
  OPPORTUNITIES ||--o{ CLAIMS : contains
  CLAIMS ||--o{ EVIDENCE_ITEMS : supported_by
  OPPORTUNITIES ||--o{ DRAFTS : prepares
  DRAFTS ||--o{ DRAFT_VERSIONS : versions
  DRAFT_VERSIONS ||--o{ APPROVALS : approved_as
  DESTINATIONS ||--o{ PUBLICATION_JOBS : receives
  APPROVALS ||--o{ PUBLICATION_JOBS : authorizes
  PUBLICATION_JOBS ||--o{ PUBLICATION_ATTEMPTS : attempts
```

## 5. Deduplication strategy

First use deterministic signals:
- Provider item ID.
- Canonicalized URL (remove tracking parameters, normalize host/path).
- Feed GUID.
- WhatsApp message ID + chat JID.
- Normalized title + organizer + deadline where reliable.

Then use semantic similarity as a candidate suggestion. Do not automatically merge two opportunities solely because their titles are similar. Store merge decisions and allow manual unmerge.

## 6. Indexing

Add indexes for:
- `sources(enabled, source_type)`
- `source_items(source_id, collected_at)`
- `source_items(content_hash)`
- `opportunities(category_id, status, deadline_at)`
- `opportunity_sources(opportunity_id)`
- `claims(opportunity_id, claim_type)`
- `evidence_items(claim_id, retrieved_at)`
- `drafts(status, updated_at)`
- `draft_versions(draft_id, version_number)`
- `publication_jobs(status, scheduled_at)`
- `publication_jobs(idempotency_key)` unique
- `audit_events(entity_type, entity_id, created_at)`

Tune indexes based on actual query plans and usage.

## 7. Retention

Define configurable retention before launch:
- Raw WhatsApp message bodies: retain only as long as needed for editorial provenance and agreed policy.
- Public web source excerpts: store short relevant excerpts and source URLs; avoid mirroring entire websites.
- Published drafts and audit records: retain for operational history.
- R2 media: lifecycle and deletion policy must be explicit.
- Deleting a source must not silently delete published content history; preserve a minimal source tombstone where needed.
