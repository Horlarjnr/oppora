# Server and Infrastructure Requirements — Oppora

## 1. Deployment model

The application has two main runtime environments:
1. Cloudflare-managed frontend/API/data/background services.
2. One persistent Node.js service for Baileys.

The Node.js service is deliberately separated because the WhatsApp connection is long-lived and Baileys expects a Node.js runtime with durable authentication state. Cloudflare Workers' growing Node.js compatibility does not make a Worker equivalent to a continuously running VM/container.

## 2. Minimum development machine

For local development:
- 4 CPU cores recommended; 2 cores minimum.
- 8 GB RAM minimum; 16 GB recommended if running dashboard, Worker emulator, database tools and WhatsApp service together.
- 10 GB free disk minimum; 20 GB recommended.
- Node.js 20+ (use a currently supported LTS release compatible with the pinned Baileys version).
- pnpm or npm (choose one package manager and commit its lockfile).
- Git.
- Cloudflare Wrangler CLI.
- Modern Chromium-based browser.
- Stable internet connection.

## 3. WhatsApp Node.js service — MVP production sizing

For one WhatsApp account and low/moderate traffic:
- 1 vCPU minimum; 2 vCPU recommended.
- 512 MB RAM may run a minimal service, but 1 GB RAM is the practical starting recommendation.
- 2 GB RAM recommended if media handling, larger message bursts or extra diagnostics are enabled.
- 10–20 GB SSD storage if using a local encrypted session store and logs; persistent volume required.
- Linux x86_64 or ARM64 supported by the chosen host/runtime and dependencies.
- Node.js 20+.
- Outbound HTTPS and WebSocket connectivity.
- Inbound network access is not required if the service polls the API or makes outbound HTTPS requests. If a health endpoint is exposed, restrict it.
- Process supervisor/container restart policy.
- Persistent disk or database-backed auth store.
- Automated backups of encrypted session state.
- NTP/time synchronization.

Do not use a sleep/scale-to-zero plan. The process must remain running. Confirm provider support for persistent volumes and long-lived outbound WebSockets before choosing a host.

## 4. Recommended initial server

Start with one small always-on container/VPS:
- 1 vCPU / 1 GB RAM.
- 20 GB persistent SSD.
- Docker or systemd-managed Node.js process.
- Automatic restart on failure.
- Health check every 30–60 seconds.
- Log rotation.
- Encrypted backups of the Baileys auth database.
- No public database port.

Upgrade to 2 vCPU / 2 GB RAM if memory pressure, reconnect churn or media processing warrants it. Actual resource usage must be measured during a soak test; these are starting estimates, not vendor guarantees.

## 5. Cloudflare resources

### Pages
Static dashboard hosting. No persistent compute required.

### Workers
API and orchestration. Use environment-specific configuration and secrets.

### D1
Main relational database. Free plan may be adequate for development/prototype; verify current plan limits and usage before production. D1 databases are single-threaded per database, so use indexes, batch related writes and avoid excessive tiny queries.

### R2
Store images, PDFs and other media. Do not store application records or raw SQL data as objects.

### Queues
Use for asynchronous enrichment and publication jobs. Configure retry limits and a dead-letter queue. Assume at-least-once delivery and implement idempotency.

### Cron
Schedule discovery runs and cleanup. Cron invocations have execution limits; enqueue bounded work instead of doing an unbounded crawl in one invocation.

### Optional Durable Objects
Add only if there is a concrete need for cross-instance coordination, live status or a lease/lock. Not required for the first release.

## 6. Third-party services

- Context.dev API key and credit allowance.
- AI provider API key and budget limit.
- Optional email/alert provider if notifications are added.
- Domain name and DNS.
- Error monitoring/logging service (optional for MVP; structured platform logs are mandatory).

## 7. Network and security requirements

- TLS for all service-to-service requests.
- Dedicated service token between Node.js and Worker API.
- Restrict API routes to expected origins and service identities.
- Do not expose D1, R2 or session storage directly.
- No inbound SSH open to the world; use key-based access and firewall restrictions.
- Keep operating system and Node.js patched.
- Restrict outbound URL fetches from discovery services to public internet destinations and block private/link-local targets.

## 8. Cost-control practices

- Start with one WhatsApp account and one Node.js service.
- Schedule web discovery at moderate intervals.
- Deduplicate URLs before scraping.
- Use Context.dev Search to shortlist candidates; scrape only relevant candidates.
- Cache fetched pages using URL + content hash and a reasonable freshness window.
- Avoid repeated AI calls on unchanged content.
- Use small/cheap models for classification and extraction; reserve stronger models for ambiguous verification and final editorial review.
- Store large binaries in R2.
- Apply retention and lifecycle policies.
- Monitor Context.dev credits, AI token usage, D1 storage/queries, queue backlog and server uptime.
- Add hard daily/monthly spending limits where providers support them.

## 9. Capacity assumptions

Initial planning assumptions:
- One organization.
- One WhatsApp account.
- Up to a few dozen selected source groups/channels.
- A few hundred candidate source items per day.
- A few dozen final opportunities per day.
- One or two publishing destinations.
- One administrator.

These are planning assumptions only. Load test before materially increasing them.
