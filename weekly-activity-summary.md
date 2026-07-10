---
name: biweekly-activity-summary
description: >-
  Generates a self-contained HTML infographic summarizing the user's work since
  their last manager check-in (typically two weeks), for a 1:1 with their boss.
  Use when the user says "build my bi-weekly summary", "activity summary for my
  boss/manager meeting", "infographic for my 1:1", "summarize what I've done for
  my manager", "manager update infographic", or pastes their fortnight notes and
  asks for a visual summary. The user usually provides a structured brief of
  customers, sessions, hours, and accreditations; this skill corroborates that
  brief against calendar/email/Teams, confirms ambiguous totals, and produces the
  infographic. Do NOT use for: outbound stakeholder/leadership emails (use
  stakeholder-comms), daily briefings (use daily-briefing), or meeting transcript
  recaps (use meeting-intel).
cowork:
  category: productivity
  icon: DataPie
---

# Bi-Weekly Manager Activity Summary

Produces a polished, single-file HTML infographic of the user's activity since
their last manager meeting (default window: 2 weeks). The user's pasted notes are
the **authoritative source of truth**; tool data corroborates and enriches.

## When to Use
Triggered when the user wants a visual activity summary for a manager 1:1 — usually
pasting a structured brief (closing/closed customers, active customers, ATU/STU
activity, hours, trainings, accreditations).

## When NOT to Use
- Outbound leadership emails or announcements → `stakeholder-comms`
- "What's on my plate today" / daily overview → `daily-briefing`
- Summarizing a specific meeting's transcript → `meeting-intel`

## Workflow

### 1. Resolve the window
Default to the last 14 days ending today. If the user names their last 1:1 date,
use that as the start. Convert relative dates to absolute (the user's local TZ).

### 2. Gather corroborating data (in parallel)
Create tasks via `TaskCreate`, then run:
- `ListCalendarView` (start/end = window) — verify delivered sessions, customer
  meetings, internal syncs, trainings. Output can be large; extract subject/start/
  organizer with a short Python script rather than reading the raw JSON.
- `ListMessages` (received_after/before = window) — corroborate hand-offs,
  read-outs, and surface customers not in the user's notes (e.g. email-only threads).
- `SearchM365(sources=["teams"])` — corroborate internal coordination.
The pasted brief wins on conflicts; tool data fills gaps and flags extras.

### 3. Confirm ambiguous headline numbers (ask once, batched)
Never fabricate counts. Use `AskUserQuestion` for any metric not derivable from the
brief. Known ambiguities for this user:
- **VBD count** — not usually in the notes. Ask for the number; if the user says to
  skip it, replace the tile with "Engagements Closed" (count of closed engagements).
- **Trainings** — default to showing TWO figures separately: customer sessions
  *delivered* vs. personal *accreditations*.
- **Accreditations vs. skilling** — these are distinct. Count guided accreditations
  separately from skilling/training requirements (e.g. Q4 Skilling Challenge).
- **Customer scope** — default count spans active + closed + ATU3 activities.
  Customers appearing only in email (e.g. Finastra) are footnoted, not counted,
  unless the user says otherwise.

### 4. Build the infographic
Write ONE self-contained HTML file (inline CSS, no external fonts/CDN/JS) to
`output/activity-summary-<start>_to_<end>.html`. Required sections:
- **Header** — title, user name/role/org, period, "Prepared for: <manager>".
- **KPI tiles** — Customers Worked With, Trainings Delivered, Accreditations·Skilling,
  Unified Hours, Engagements Closed.
- **Customer breakdown** — grouped chips: Closed / Active / ATU3, with counts.
- **Enablement & effort** — trainings split (delivered vs. accreditations) and a
  Unified-hours bar (e.g. Copilot vs. Endpoint split).
- **Key Activities — two columns**: Completed (bulleted) and Working On (bulleted).
- **Footnote** — data sources, window, and any scope caveats (e.g. omitted VBD,
  email-only customers).
Use a clean Microsoft-style palette (blues/teal/violet/amber), responsive grid,
and `@media print` so it presents/screenshots cleanly. Verify any arithmetic
(e.g. hours split sums to total) before embedding.

### 5. Deliver
`Glob output/**/*` to confirm the file exists before telling the user it's ready.
Summarize the headline numbers in chat and offer to adjust figures or export to
PDF/slide.

## Guardrails
- The pasted brief is authoritative — never overwrite the user's stated facts.
- Never fabricate names, counts, dates, or hours. Confirm or footnote instead.
- Keep the HTML fully self-contained so it opens offline.