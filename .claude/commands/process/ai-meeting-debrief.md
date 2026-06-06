# /ai-meeting-debrief — EOD Auto-Action Extractor

**Segment:** Process
**Trigger:** Run on demand at EOD, or schedule at 5:45 PM Mon–Fri

## What This Skill Does

Scans your calendar for today's completed meetings, reads related Slack threads and notes, and auto-drafts a debrief for each — decisions made, actions with owners, risks raised, follow-ups needed.

1. Fetches today's completed calendar meetings
2. For each meeting: reads linked notes (SharePoint/Confluence), Slack threads active during the meeting window, and messages mentioning the meeting
3. Drafts the debrief: decisions, actions, risks, follow-ups
4. Posts the draft to you for a 2-minute review before sending

## Instructions

Ask the user for:
- Their Microsoft 365 email (for Outlook access)
- Their Slack user ID (for DM delivery)
- Any meetings to exclude (e.g. coffee chats, skip-levels that don't produce actions)
- Their SharePoint or Confluence space (for reading linked notes)

### Step 1 — Fetch today's completed meetings
Use `mcp__outlook__outlook_list_events` to get today's calendar. Filter to meetings that have already ended (end time < now). Exclude any meetings the user flagged as non-action-producing.

For each meeting, use `mcp__outlook__outlook_get_event` to get: title, attendees, description, and any linked notes URL.

### Step 2 — Read linked notes
If the meeting description contains a SharePoint or Confluence link:
- Use `mcp__sharepoint__sharepoint_read_document` for SharePoint links
- Use `mcp__atlassian__getConfluencePage` for Confluence links

### Step 3 — Find relevant Slack threads
Use `mcp__slack__slack_search` to find Slack threads:
- Mentioning the meeting title
- Active during the meeting's time window (start time to end time + 30 min)

Read relevant threads with `mcp__slack__slack_conversation_replies`.

### Step 4 — Draft the debrief for each meeting
For each meeting, synthesize all evidence into a structured debrief. Be specific: name the decisions, name the action owners, name the risks. Do not produce generic summaries.

If there is no evidence (no notes, no Slack activity), mark it as "No debrief content found — add notes manually."

### Step 5 — Deliver the draft
Compile all meeting debriefs into a single message. Use `mcp__slack__slack_post` to DM to the user. Indicate this is a draft for their review before sending to attendees.

### Step 6 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/process/`). The file should mirror the output format below with minimal styling — system font, white background, subtle card sections, and colored status indicators (green `#22c55e`, amber `#f59e0b`, red `#ef4444`). No external CSS or JS dependencies.

## Output Format

```
MEETING DEBRIEFS — [DATE]
Draft for your review — edit before sending to attendees.

---
[MEETING TITLE] — [TIME] — [ATTENDEES]

DECISIONS MADE
• [Decision with owner if applicable]

ACTIONS
• @[owner]: [action] — due [date if mentioned]

RISKS RAISED
• [Risk] — [who raised it]

FOLLOW-UPS NEEDED
• [Item that needs a follow-up meeting or async thread]

Sources: [notes link / Slack thread links]

---
[NEXT MEETING]
...
```
