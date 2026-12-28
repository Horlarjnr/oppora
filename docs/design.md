# Product Design Specification — Oppora

## 1. Design direction

Oppora should feel like a focused editorial and operations workspace, not a generic chatbot dashboard.

The interface should help one administrator answer four questions quickly:
1. What new opportunities have been discovered?
2. Which ones are relevant and supported by evidence?
3. Which drafts need my attention?
4. What has actually been published?

Brand owner: Horlar Jnr Academic Edge. The visual direction should align with the owner's established green-and-white education brand, while remaining restrained and readable. Treat the exact palette and logo asset as configurable brand tokens until final assets are supplied.

## 2. Visual principles

- Clean, modern, calm and trustworthy.
- Strong information hierarchy; avoid excessive cards and borders.
- Use whitespace and typography before decoration.
- Green is the primary brand accent, not a background for every panel.
- Neutral surfaces for most content.
- Status colors are semantic and consistent.
- No decorative gradients, oversized hero illustrations or unnecessary charts in the admin workspace.
- Desktop-first operational density with responsive tablet/mobile layouts.
- Accessible contrast, keyboard navigation and visible focus states.
- Use icons consistently; pair unfamiliar icons with labels.

## 3. Design tokens (provisional)

```css
:root {
  --color-brand: #167A52;
  --color-brand-strong: #105C3D;
  --color-brand-soft: #EAF5EF;
  --color-text: #17211C;
  --color-text-muted: #66736B;
  --color-surface: #FFFFFF;
  --color-surface-subtle: #F6F8F6;
  --color-border: #E3E9E4;
  --color-success: #16834A;
  --color-warning: #A96A00;
  --color-danger: #C03935;
  --color-info: #2865A8;
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 14px;
  --shadow-panel: 0 2px 12px rgb(20 40 28 / 5%);
}
```

These are initial tokens, not immutable brand standards. Verify against the approved logo and brand assets before final visual implementation. Dark mode is optional and not an MVP blocker.

Typography:
- Use a highly readable sans-serif such as Inter or a system font stack.
- Use tabular numerals for dates, counts and deadlines.
- Avoid tiny text for important metadata.

## 4. Information architecture

Primary navigation:
- Overview
- Discoveries
- Opportunities
- Review queue
- Published
- Sources
  - WhatsApp
  - Websites & RSS
  - Discovery queries
- Categories
- Settings
  - Brand & publishing
  - Integrations
  - Security
  - Operations

Do not add separate review queues for WhatsApp and web discoveries. Source filters belong inside the unified Discoveries and Opportunities views.

## 5. Main screens

### Overview
Purpose: operational summary, not a vanity analytics page.

Show:
- WhatsApp connection status.
- Last successful discovery run.
- New opportunities today/this week.
- Items awaiting review.
- Failed jobs requiring attention.
- Recent publication outcomes.
- Quick actions: run discovery, add source, review queue.

Avoid invented data. Empty states must explain what action creates data.

### Discoveries
A unified incoming feed with filters:
- Source type.
- Category.
- Collected date.
- Relevance.
- Processing status.
- Geographic relevance.
- Duplicate/new.

Each row/card shows:
- Opportunity headline or extracted title.
- Source label and source link.
- Category.
- Deadline if extracted.
- Processing/verification status.
- Duplicate indicator.
- Collected timestamp.

### Opportunity detail
Use a two-column layout on desktop:
- Main column: title, summary, eligibility, benefits, requirements, deadline, application steps, target audience, geographic scope.
- Side panel: sources, evidence, claim assessments, source reputation, processing history and actions.

Clearly distinguish extracted facts from AI-generated summaries.

### Review queue
This is the most important screen.

Show one opportunity at a time or a compact review list. For each item:
- Exact draft preview.
- Structured opportunity facts.
- Original source links.
- Evidence and conflicting information.
- Missing/uncertain facts.
- Editable message body.
- Destination selection.
- Approve and publish, reject, or return for editing.

The approval action must clearly state which exact version and destinations are being approved. Editing after approval invalidates the approval.

### Published
Show:
- Post content.
- Destination.
- Published timestamp.
- Delivery status.
- External message reference where available.
- Source opportunity.
- Attempts and errors.

Do not label a post as published merely because a job was queued.

### Sources
WhatsApp:
- Connection status and paired account label (mask sensitive identifiers).
- QR/pairing state.
- Available groups/channels.
- Explicit monitoring toggle per source.
- Category filters.
- Last message received and last successful sync.
- Pause/resume source.
- Clear warning that adding a connection does not automatically enable every chat.

Websites & RSS:
- Add feed URL/site URL.
- Display validation result.
- Enable/disable.
- Last checked and last successful fetch.
- Category and region preferences.
- Respect robots.txt, terms and access controls; do not bypass access restrictions.

Discovery queries:
- Query name and natural-language instruction.
- Categories.
- Region and audience.
- Schedule.
- Enabled state.
- Last run and result count.
- Estimated provider usage if available.

### Settings
- Brand name and tagline.
- Default post signature.
- Default publishing destinations.
- Time zone (default Africa/Lagos, configurable).
- AI provider and model configuration.
- Context.dev key status (never display the secret).
- Retention settings.
- Admin authentication and service tokens.
- Audit log and system health.

## 6. Status language

Use distinct labels:
- Source confidence: Official / Recognized / Community / Unknown.
- Claim assessment: Supported / Conflicting / Unconfirmed / Expired / Disputed.
- Processing state: New / Processing / Needs review / Ready for review / Failed.
- Editorial state: Draft / Approved / Rejected / Published / Archived.
- Delivery state: Queued / Sending / Sent / Failed / Delivery unknown.

Do not collapse these into one ambiguous “Verified” badge.

## 7. Interaction rules

- Dangerous actions (disconnect, delete source, revoke token) require confirmation.
- Approval requires explicit destination selection and preview.
- Publishing button is disabled when no destination is selected or draft is empty.
- Show unsaved changes.
- Show errors next to the affected operation with a recovery action.
- Long-running discovery jobs show progress/state and can be safely revisited.
- Never show a success toast before the server confirms success.
- Use optimistic updates only for reversible UI state, never for publication outcomes.
- Support pagination or cursor-based loading for long lists.
- Search should be debounced and server-side for large datasets.

## 8. Responsive behavior

Desktop:
- Persistent left navigation.
- Main content with readable max width.
- Opportunity detail uses two columns.

Tablet:
- Collapsible navigation.
- Two-column detail may collapse when space is limited.

Mobile:
- Navigation becomes a drawer.
- Review workflow remains fully functional.
- Approval preview and destination selection must be accessible without horizontal scrolling.
- Tables become stacked list rows or horizontally scrollable only when unavoidable.

## 9. Accessibility

- Meet WCAG 2.2 AA as a target.
- Use semantic HTML and labels.
- All actions keyboard-accessible.
- Focus must remain visible.
- Status must not rely on color alone.
- Respect reduced-motion preference.
- Dialogs must trap focus and restore focus on close.
- Form errors must be programmatically associated with fields.

## 10. Content design and brand voice

Voice: helpful, clear, professional, encouraging and concise.

Post structure:
1. Clear opportunity headline.
2. One- or two-sentence summary.
3. Who can apply / eligibility.
4. Key benefits or prize/funding.
5. Deadline with timezone if known.
6. Application instructions.
7. Official application/source link.
8. Short Horlar Jnr Academic Edge sign-off.

Do not use exaggerated claims, fake urgency, excessive emojis or all-caps paragraphs. Keep original official terms intact. Include “details not confirmed” when relevant rather than inventing facts.
