# /ai-1on1-prep — Relationship Memory Agent

**Segment:** People
**Trigger:** 10 minutes before each scheduled 1:1 (or run on demand)

## What This Skill Does

Pulls recent activity for a specific direct report — their DM history with you, standup updates, and Jira tickets — and generates a concrete 1:1 prep brief so the conversation is grounded in data, not vague impressions.

1. Reads your recent DM thread with the IC (last 2–3 weeks)
2. Pulls their standup updates from the team standup channel for the same period
3. Fetches their assigned Jira tickets — what shipped, what stalled
4. Generates: 3 coaching questions, 1 avoided topic to revisit, 1 risk signal to watch, any recognition due

## Instructions

Ask the user for:
- The direct report's name and Slack handle
- Standup channel name
- Jira project key(s)
- Their own Slack user ID (for DM delivery)

If not specified, default to covering the last 14 days.

### Step 1 — Find the 1:1 from the calendar (optional)
If the user wants calendar-driven triggering, use `mcp__outlook__outlook_list_events` to find upcoming 1:1s. Use `mcp__outlook__outlook_get_event` to get the attendee list and match to the IC.

### Step 2 — Read DM history
Use `mcp__slack__slack_list_ims` to find the DM thread with the IC. Use `mcp__slack__slack_conversation_history` to read the last 2–3 weeks. Note: topics raised, follow-ups promised, concerns mentioned, tone shifts.

### Step 3 — Read standup history
Use `mcp__slack__slack_conversation_history` on the standup channel, filtered to messages from the IC's user ID. Cover the same 2–3 week window. Note: what they've been working on, any repeated blockers, language patterns.

### Step 4 — Fetch Jira activity
Use `mcp__atlassian__searchJiraIssuesUsingJql`:
```
project in (<PROJECT_KEYS>) AND assignee = "<IC_JIRA_USERNAME>" AND updated >= -14d ORDER BY updated DESC
```
Categorize: tickets closed (wins), tickets stalled (risk), tickets newly assigned (scope).

### Step 5 — Generate the prep brief
Synthesize all three data sources into a structured brief:

**Wins to acknowledge**: shipped tickets, resolved blockers, cross-team contributions
**What they've been working on**: themes from standup + Jira
**Risk signals**: stalled tickets, repeated blockers, tone changes in DMs
**3 coaching questions**: grounded in what you found — not generic questions
**1 avoided topic**: something raised in a previous DM or standup that never got followed up
**Recognition due**: specific, evidence-based — don't make it up

Use `mcp__slack__slack_post` to DM the brief to the manager's Slack ID 10 minutes before the meeting.

### Step 6 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/people/`). The file should mirror the output format below with minimal styling — system font, white background, subtle card sections, and colored status indicators (green `#22c55e`, amber `#f59e0b`, red `#ef4444`). No external CSS or JS dependencies.

## Output Format

```
1:1 PREP — @[name] — [DATE]

WINS TO ACKNOWLEDGE
• [Specific achievement with evidence — TICKET-ID or Slack reference]

WHAT THEY'VE BEEN WORKING ON
• [Theme 1 from standup/Jira]
• [Theme 2]

RISK SIGNALS
• [Signal] — [Source: standup/Jira/DM] — [Why it matters]

3 COACHING QUESTIONS
1. "[Question grounded in what you observed]"
2. "[Question about growth or next level]"
3. "[Question about a risk or avoided topic]"

TOPIC TO REVISIT
• "[Topic from prior DM/meeting that was dropped]" — raised [N] weeks ago

RECOGNITION DUE
• [Specific thing they did that deserves acknowledgment]
```
