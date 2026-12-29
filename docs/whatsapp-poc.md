# Oppora — WhatsApp Baileys Proof-of-Concept Plan

## Objective
Validate the dedicated WhatsApp Business account and the exact Baileys capabilities Oppora needs before building the full product around them.

## Account arrangement
- Existing personal WhatsApp account: remains the current owner of the business group/channel.
- Separate existing WhatsApp Business account: dedicated Oppora connection.
- Add the Business account to the selected groups and channel as appropriate.
- Do not use the personal account as the automation session.

## Test matrix

| Test | Procedure | Pass condition |
|---|---|---|
| Link session | Pair the Business account with the Baileys service | Session connects and reports authenticated state |
| Persistence | Restart service after pairing | Reconnects without requiring a new QR scan, unless WhatsApp invalidated the session |
| Group receive | Send new text to one selected test group | Service receives the new message once after deduplication |
| Group media | Send an image/document to the test group | Event and media metadata are received; media download is handled safely |
| Channel receive | Publish a new channel update | Service receives the update and can identify its channel/source |
| Channel receive continuity | Publish several consecutive updates, then reconnect | No unexplained missing updates in the test window |
| Channel text publish | Publish a test text update | Update appears in the intended channel |
| Channel media publish | Publish a test image/media update | Media appears correctly; errors are recorded |
| Reconnect | Temporarily interrupt network/service | Service reconnects with bounded backoff and no duplicate processing |
| Logout/replaced session | Invalidate or replace linked session in a controlled test | Service detects terminal session state and alerts operator |
| Source allowlist | Send a message from an unselected chat | Message content is not ingested or persisted |
| Duplicate/history events | Trigger reconnect/history sync | Old/history events are not mistaken for fresh announcements |

## Safety requirements
- Use a test group/channel first.
- Never log QR codes, auth keys, full session credentials or message bodies by default.
- Persist credential/key updates promptly.
- Keep auth state outside Git and encrypt it at rest where feasible.
- Use a production-grade auth-state store; `useMultiFileAuthState` is for local development/simple testing, not the production persistence design.
- Handle each message in a `messages.upsert` batch and deduplicate by stable message identity.
- Never automatically retry a send when delivery outcome is uncertain. Mark it `unknown` and reconcile before retrying.
- Respect source allowlists and do not ingest unrelated private chats.

## Result report
The agent must return:
1. Node and Baileys versions tested.
2. Account type and linked-device arrangement.
3. Test date and duration.
4. Pass/fail for every test above.
5. Relevant redacted logs (no secrets or private message text).
6. Known limitations and fallback plan.
7. A clear recommendation: group ingestion ready/not ready; channel ingestion ready/not ready; channel publishing ready/not ready.

A successful group test does not imply channel support has passed.
