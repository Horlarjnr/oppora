# SignalNest --- UX and Visual Design Specification

**Document status:** MVP design direction\
**Version:** 1.0\
**Date:** 18 December 2026

## 1. Design objective

Design a calm, efficient workspace for collecting, reviewing and
preparing community information. The interface should make it easy to
understand what arrived, what the AI found, what needs attention and
what is ready to publish.

SignalNest is a productivity dashboard, not a social network and not a
WhatsApp clone.

## 2. Brand direction

**Name:** SignalNest\
**Tagline:** Good information. Clearly delivered.

### Brand personality

-   Clear and trustworthy
-   Helpful, not overly playful
-   Modern and focused
-   Organized and dependable
-   Human-controlled, AI-assisted

### Visual metaphor

A "signal" represents useful information among noise. A "nest"
represents a place where information is gathered, organized and prepared
before it is shared.

### Logo direction

Use a simple abstract mark combining: - A signal/wave or small spark to
represent discovery. - A contained shape or rounded frame to represent
curation and organization.

Avoid WhatsApp's official logo, green speech-bubble imitation or any
visual treatment that implies SignalNest is owned by or officially
affiliated with Meta or WhatsApp.

## 3. Color system

Recommended palette:

  Token     Hex         Usage
  --------- ----------- ---------------------------------------
  Ink       `#14231F`   Primary text and dark surfaces
  Forest    `#174C3C`   Primary brand action
  Emerald   `#247A5A`   Active states and accents
  Mint      `#DDF3E7`   Soft highlights and selected surfaces
  Canvas    `#F6F8F6`   Main application background
  Surface   `#FFFFFF`   Cards and panels
  Border    `#E2E9E3`   Dividers and outlines
  Muted     `#69766E`   Secondary text
  Warning   `#A96812`   Warnings and review-needed states
  Danger    `#B33B36`   Errors and rejection states
  Success   `#247A5A`   Confirmed successful states

Use semantic color tokens rather than hardcoding colors in components.
Maintain accessible contrast, especially for small text and status
labels.

## 4. Typography

-   Primary font: Inter or Geist Sans.
-   Use a clear type scale with restrained heading sizes.
-   Body text should be comfortable for long announcement previews.
-   Use tabular numerals for dates, counts and analytics.
-   Avoid excessive uppercase labels and decorative display fonts.

## 5. Layout and navigation

### Desktop shell

-   Left sidebar: approximately 240--260 px.
-   Top bar: page title, global search or quick action,
    profile/settings.
-   Main content: responsive centered workspace with a comfortable
    maximum width.
-   Use a consistent spacing scale based on 4 px increments.
-   Cards should have subtle borders and restrained shadows.

### Primary navigation

1.  Overview
2.  Inbox
3.  Review queue
4.  Published
5.  Sources
6.  Writing style
7.  Analytics
8.  Settings

The primary action **Add content** should be consistently accessible.

### Mobile

-   Sidebar becomes a compact drawer or bottom navigation for key
    sections.
-   Keep review actions reachable without horizontal scrolling.
-   Stack original and edited content vertically.
-   Use full-width primary actions.
-   Ensure dialogs fit small screens and remain scrollable.

## 6. Information architecture and screen specifications

### 6.1 Login

-   Product mark and name.
-   Short statement explaining the workspace.
-   Email and password fields.
-   Clear error and loading states.
-   No unnecessary registration flow for the initial personal-use MVP; a
    secure first-user setup may be used.

### 6.2 Overview dashboard

Purpose: show the current state at a glance.

Suggested components: - Greeting and date. - "Add content" primary
action. - Metric cards: received, needs review, ready to publish,
published this week. - Recent submissions list. - Review queue
preview. - Category distribution or recent activity. - Empty state with
a clear first action.

Do not show invented analytics. Empty or unavailable metrics should have
honest zero/empty states.

### 6.3 Add content

A focused submission form: - Large text area for pasted message. -
Optional source name. - Source type selector (WhatsApp group, WhatsApp
Channel, website, RSS, other). - Optional source URL. - Optional date
received. - Attachment uploader with accepted types and size guidance. -
Optional notes. - Submit and process action.

Show a privacy note: submitted content is sent to the configured AI
provider for processing when AI processing is enabled.

### 6.4 Inbox

-   Search input.
-   Filters for category, status, source and date.
-   Sort by newest or oldest.
-   Each row/card shows title or first-line preview, category, source,
    received date and status.
-   Clear indication of duplicate or review flags.
-   Bulk actions should be deferred unless their behavior is safe and
    obvious.

### 6.5 Content review/detail

This is the most important screen.

Recommended layout: - Header with category, status and source. - Warning
strip for unresolved issues. - Two-column desktop comparison: - Original
submission. - AI-generated draft. - Mobile: stacked original then
draft. - Extracted facts panel with evidence/source context. - Checks
panel: deadline, URL, missing facts, possible duplicate, verification
status. - Actions: edit, regenerate, approve, reject. - Regenerate
controls: tone and optional instruction. - Show that "unverified" does
not mean false and "AI confidence" does not prove authenticity.

The user must be able to inspect the original before approving.

### 6.6 Review queue

-   Prioritized list of items requiring attention.
-   Show reason for review.
-   Quick open action.
-   Do not make a risky item appear safe solely because it has a high
    model confidence score.

### 6.7 Published history

-   List approved drafts and their destinations.
-   Separate per-destination states for WhatsApp Channel and Group.
-   Status vocabulary: Ready to copy, Copied, Published (confirmed by
    you), Not published.
-   Allow the user to record date/time and notes.
-   Never infer successful publication from copying text.

### 6.8 Sources

For MVP, this is a lightweight source directory: - Source name and
type. - Optional URL and notes. - Active/inactive state for future feed
integrations. - Count of submissions from each source. - No automatic
WhatsApp group scanning controls.

### 6.9 Writing style

-   Tone selector: Balanced, Professional & concise, Engaging.
-   Message structure preferences.
-   Emoji preference: none, minimal, moderate.
-   Attribution preference.
-   Preferred call-to-action behavior.
-   Saved examples: original message and user's preferred rewrite.
-   Explain that examples guide generation; they do not train or
    fine-tune Gemini.

### 6.10 Settings

-   Account and security.
-   AI provider/model configuration status (never reveal secret key).
-   Data and retention controls.
-   Notification/reminder preferences.
-   Export/delete data.
-   About and integration limitations.

### 6.11 Activity log

-   Timestamp, item, action, stage and outcome.
-   Filter by event type.
-   Show user-facing errors and safe diagnostic identifiers.
-   Never display secrets or raw authorization tokens.

## 7. Components and interaction patterns

### Status chips

Use restrained semantic badges: - Submitted - Processing - Needs
review - Ready for approval - Approved - Rejected - Failed - Published
(user-confirmed)

Do not use color as the only indicator; include text labels and
accessible semantics.

### Cards and tables

-   Prefer clear typography and spacing over heavy shadows.
-   Use tables on desktop for dense lists; switch to stacked cards on
    mobile.
-   Keep important source and status information visible.

### Buttons

-   Primary: one clear primary action per view.
-   Secondary: neutral outline or subtle surface.
-   Destructive: visually distinct and require confirmation where
    appropriate.
-   Disabled states must explain why an action is unavailable.

### Toasts and feedback

-   Confirm saved edits, copied text and status changes.
-   Copy confirmation means text was copied, not published.
-   Errors should explain what the user can do next.

### Dialogs

Use confirmation dialogs for rejection, deletion and destructive
operations. Avoid confirmation prompts for routine navigation.

## 8. Content presentation rules

-   Preserve source URLs as visible, clickable links.
-   Make deadlines and eligibility easy to scan.
-   Use headings and bullets in generated WhatsApp drafts when useful.
-   Avoid excessive emoji, all-caps, fake urgency and clickbait.
-   Keep the draft copyable as plain text with intentional line breaks.
-   Display warnings outside the copyable draft unless the user
    explicitly chooses to include them.
-   Preserve original message separately from the rewritten draft.

## 9. Accessibility and responsive behavior

-   Aim for WCAG 2.2 AA contrast and keyboard accessibility.
-   Every input has a visible label.
-   Focus indicators must be visible.
-   Dialogs manage focus and support keyboard dismissal where
    appropriate.
-   Do not rely on hover-only interactions.
-   Support narrow mobile widths from approximately 360 px.
-   Respect reduced-motion preferences.
-   Use semantic landmarks and accessible status announcements.

## 10. Motion

Use subtle, purposeful transitions: - Short fade/slide for panels. -
Clear processing indicator during AI jobs. - No continuous decorative
animation. - Respect reduced-motion preferences. - Avoid animation that
delays access to content.

## 11. Design acceptance criteria

-   A user can understand the status of each item without opening it.
-   Original and edited text are easy to compare.
-   Warnings and missing facts are clearly visible.
-   The user can edit and approve a draft without hunting for actions.
-   Copying and publication confirmation are clearly distinct.
-   Mobile users can complete the core review workflow.
-   The interface does not imply official WhatsApp affiliation or direct
    account automation.
-   Color, typography, spacing and components are consistent across all
    screens.
