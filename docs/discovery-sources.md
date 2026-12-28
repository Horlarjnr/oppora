# Discovery Sources and Provider Strategy — Oppora

## 1. Source strategy

Oppora must not depend on one source provider. Use a mix of:
- Context.dev for search, scrape/read and source-grounded research.
- Official websites and portals.
- RSS/Atom feeds.
- Selected WhatsApp groups.
- Selected WhatsApp channels, only after capability validation.
- Manual URL submission.

Every source type produces the same normalized `SourceItem` contract.

## 2. Context.dev integration

Use Context.dev as a replaceable provider adapter, not as the product's database or source of truth.

Initial capabilities:
- Search: discover candidate pages from natural-language queries.
- Scrape: retrieve a selected public page as structured content/Markdown.
- Answers: research a question and return an answer with source evidence.
- Crawl: later, map relevant sections of a permitted public site.
- Monitor: later, monitor selected pages/sites/searches after validating current API details, pricing, polling/webhook behavior and notification semantics.
- Batch: later, use for large URL collections only when volume justifies it.

Do not assume every feature has identical endpoint parameters or immediate webhook delivery. Check the current official API reference during implementation.

### Search query examples
- `undergraduate scholarships open to Nigerian students 2027 official application`
- `online hackathons accepting global participants deadline 2027`
- `fully funded fellowships for African graduates 2027`
- `Nigerian university admission application portal 2027`
- `remote software engineering internships open to students Africa`

Queries must include region and audience context where possible. Search broadly enough to find opportunities but use explicit eligibility checks before marking an item relevant.

### Scrape policy
- Search first; scrape only likely relevant candidates.
- Normalize URL and remove tracking parameters.
- Avoid repeat scraping when content hash has not changed.
- Prefer official source pages.
- Capture fetched timestamp, URL, title and concise evidence excerpts.
- Do not bypass access controls or copy entire pages into the product.

### Research/Answers policy
Ask for structured facts and source URLs. The model/provider answer is a research aid, not final verification. Independently fetch important official source pages and assess claims separately.

## 3. Official-source registry

Allow the administrator to maintain source domains and source classes:
- Government and public agencies.
- Universities and education institutions.
- Scholarship foundations and organizers.
- Official hackathon/competition organizers.
- Employers and internship providers.
- Established opportunity aggregators.
- Community sources.

A domain can be marked as official only after manual review. Do not infer that a domain is official from its name alone.

## 4. RSS/Atom

- Support RSS and Atom.
- Validate feed URL and redirects.
- Use conditional requests (`ETag`, `Last-Modified`) where available.
- Store GUID/link and content hash.
- Respect fetch intervals and publisher terms.
- Parse feed content as untrusted input.
- Route items into the shared pipeline.

## 5. WhatsApp

- Use Baileys as an unofficial WhatsApp Web linked-device library.
- Require manual account pairing.
- Explicitly select source chats.
- Do not auto-join groups.
- Handle message event types carefully; history append events should not be treated as fresh live messages without deduplication.
- Validate channels on a real test account before committing to channel ingestion.
- Do not promise complete historical group/channel access.

## 6. Opportunity search configuration

Each discovery query should have:
- Name.
- Query instruction.
- Category.
- Region focus.
- Audience focus.
- Language.
- Frequency.
- Enabled state.
- Maximum candidates per run.
- Optional domain allowlist/denylist.
- Last-run result and provider usage.

## 7. Relevance scoring

Relevance is a ranking aid, not verification. Consider:
- Category match.
- Audience eligibility.
- Region eligibility.
- Application still open.
- Quality of source.
- Completeness of required facts.
- User-defined priority.

Keep the reasons behind the score visible to the administrator.

## 8. Source freshness and expiration

- Store `published_at`, `collected_at`, `fetched_at` and `last_checked_at` separately.
- Recheck deadlines before publication when feasible.
- Mark stale opportunities and expired links.
- Do not silently extend deadlines.
- If a source page disappears, preserve the historical source reference and mark it unavailable rather than inventing a replacement.
