Require a multi-search task to find relevant info from my emails, chat messages, meetings, and meeting transcripts. This will require multiple search calls.

## Search Queries (execute all)

1. Emails I received since Monday of this week
2. Chat messages I received since Monday of this week
3. Meetings scheduled for today from 8 AM to 7 PM
4. RSVP status for the meetings scheduled today
5. Meetings scheduled for the rest of this week
6. Meeting transcripts from meetings I attended since Monday of this week

From the retrieved data, generate **"Your Day & Week at a Glance"** following the rules below exactly.

---

## Non-negotiable rules

### A) Meetings — today

- List **EVERY** meeting that is scheduled **today between 8:00 AM and 7:00 PM** with at least one other attendee.
- Do not omit meetings for brevity. No "top meetings" filtering.
- Exclude only meetings I declined, were cancelled, or have no other attendees.
- For each meeting show: time, title, attendees (first names), and any prep needed based on recent threads.

### B) Task extraction — hard constraints

**Sources:** emails, Teams chat messages, and meeting transcripts from Monday of this week through now.

**Assignment enforcement — an item qualifies ONLY if I am the assignee:**
- Explicit mention of me by name, alias, username, or email
- Direct message or email sent only to me with a clear action verb ("please review", "can you update", "need you to")
- In a meeting transcript: a task verbally assigned to me by name

**Exclusions — do NOT surface:**
- FYI-only messages, newsletters, automated alerts, monitoring notifications
- Meeting invites with no specific request
- Items I have already completed, acknowledged as done, or that were cancelled/superseded
- Ambiguous group asks or team-wide requests unless I am specifically tagged as responsible
- Items where I am only CC'd with no direct ask

**De-duplication:** If the same task appears in multiple sources (email + chat + transcript), keep only the latest version and note all sources.

### C) Prioritization — apply to every task

Score each task using these three factors and sort by combined priority (highest first):

| Factor | Weight | Scoring |
|--------|--------|---------|
| **Who is asking** | High | Manager or skip-level = 🔴 Critical · Senior peer/stakeholder = 🟡 High · Peer = 🟢 Normal |
| **Deadline** | High | Overdue or today = 🔴 · This week = 🟡 · No deadline stated = 🟢 |
| **Estimated effort** | Medium | Quick win <30 min = ⚡ · Medium 30 min–2 hrs = ⏱️ · Large 2+ hrs = 🕐 |

Tie-breaker: overdue items first, then by seniority of requester, then oldest request first.

### D) Week ahead

- List all meetings and known deadlines for the rest of the work week (tomorrow through Friday).
- Flag any day with 5+ hours of meetings as a "heavy meeting day" with limited deep-work time.
- Highlight deadlines approaching this week that have tasks not yet started.

---

## Output Format

### ☀️ Summary of Your Day
> 2–3 line personalized summary: meeting load, key deadlines, deep-work windows, and any conflicts.

### 📅 Today's Meetings
| Time | Meeting | Attendees | Prep needed |
|------|---------|-----------|-------------|

### ✅ Action Items (prioritized)
For each item:
- **[🔴/🟡/🟢] Task description** — ⚡/⏱️/🕐 effort
  - Source: Email from [Name] / Chat from [Name] / Transcript of [Meeting] — [Date]
  - Deadline: [date or "none stated"]

### 📆 Week Ahead
| Day | Meetings (count/hours) | Deadlines |
|-----|----------------------|-----------|
| [Day] | [count] meetings ([X] hrs) | [deadlines if any] |

Flag: 🔥 = heavy meeting day, ⚠️ = approaching deadline with unstarted work

---

## Final checks before output
1. Did I list every qualifying meeting for today? (No omissions for brevity)
2. Did every action item pass the assignment enforcement rules?
3. Are items sorted by priority (Critical → High → Normal, overdue first)?
4. Did I de-duplicate cross-source tasks?
5. Did I scan meeting transcripts for verbally assigned tasks?
