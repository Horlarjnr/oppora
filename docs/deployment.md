# Deployment and Environment Guide — Oppora

## 1. Environments

Maintain:
- `local`: developer machine and test WhatsApp account.
- `staging`: separate Cloudflare resources and a dedicated test WhatsApp account/destination.
- `production`: real Horlar Jnr Academic Edge account and destinations.

Never reuse production WhatsApp credentials in local development or staging.

## 2. Configuration

Non-secret configuration may be stored in version-controlled Wrangler config:
- environment name
- API base URL
- allowed dashboard origin
- feature flags
- non-sensitive schedules

Secrets must be stored in platform secret managers:
- `CONTEXT_DEV_API_KEY`
- `AI_PROVIDER_API_KEY`
- `ADMIN_SESSION_SECRET` or identity-provider credentials
- `WHATSAPP_SERVICE_TOKEN`
- `WHATSAPP_AUTH_ENCRYPTION_KEY`
- any optional webhook signing secrets

Do not place secret values in `wrangler.toml`, frontend `.env` values with a public prefix, source files, CI logs or documentation.

## 3. Deployment sequence

1. Create Cloudflare account/project and domain.
2. Create D1 database for each environment.
3. Create R2 bucket(s) for each environment.
4. Create Queues and DLQs.
5. Configure Worker bindings and secrets.
6. Apply D1 migrations.
7. Deploy API Worker.
8. Deploy static dashboard to Pages.
9. Deploy persistent Node.js WhatsApp service.
10. Configure service-to-service authentication.
11. Pair a dedicated WhatsApp account in staging.
12. Add one test source group and one test publishing destination.
13. Run smoke tests.
14. Enable production sources only after all acceptance gates pass.

## 4. Database migrations

- Migrations are SQL files committed to version control.
- Never make production schema changes manually in the dashboard.
- Apply migrations to staging first.
- Verify data compatibility and rollback strategy.
- D1 migration commands and current procedure must be checked against the official Cloudflare docs at implementation time.
- Do not assume every schema migration is automatically reversible; write forward-fix or backup/restore plans.

## 5. WhatsApp service deployment

- Build a minimal production container.
- Run as a non-root user.
- Mount encrypted persistent storage or connect to the approved auth database.
- Use a process supervisor with restart-on-failure.
- Add health check and heartbeat reporting.
- Redact logs.
- Ensure only one active socket owner per WhatsApp account to avoid session conflicts.
- Deploy new versions with controlled restart and connection revalidation.
- Back up auth state before upgrades.
- Keep the Baileys version pinned and test upgrades against staging first.

## 6. CI pipeline

On pull request:
- install from lockfile
- format check
- lint
- typecheck
- unit tests
- contract/schema tests
- build dashboard and Worker
- dependency audit

On main branch:
- deploy to staging after checks.
- run migrations and smoke tests.
- require manual approval for production deployment.

Production:
- deploy API and dashboard.
- apply reviewed migration.
- deploy WhatsApp service.
- run health and send/receive smoke checks using a test destination.
- enable sources gradually.

## 7. Backups and recovery

- Schedule D1 backups/export and test restore.
- Back up encrypted WhatsApp auth state separately.
- Version R2 object keys where appropriate or maintain backup/export policy.
- Document recovery procedure for a lost WhatsApp session.
- Keep a manual export of opportunities, sources, drafts and publication history.
- Recovery tests should be performed before public launch.

## 8. Rollback

- Frontend: redeploy previous known-good build.
- Worker: deploy previous version.
- Database: prefer forward fix; restore only with explicit data-loss assessment.
- WhatsApp service: roll back to previous image/package version; preserve auth state.
- Disable outbound publishing immediately if delivery state becomes unreliable.
