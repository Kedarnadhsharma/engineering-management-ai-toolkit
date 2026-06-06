# /ai-weekly-reflect — EM Health Score Agent

**Segment:** People + Process
**Trigger:** Friday 4:30 PM (or run on demand at week's end)

## What This Skill Does

Auto-synthesizes the week from standup participation, Slack tone, Jira velocity, and calendar load. Scores team health across four dimensions and generates an opinionated reflection — one leadership gap, one adjustment for next week — with no hedging.

1. Reads standup participation trends, Slack tone in key channels, Jira velocity delta, calendar data
2. Scores team health: Morale, Execution Drift, Hidden Blockers, Retention Risk
3. Generates the weekly reflection: missed patterns, leadership gap, next-week adjustment

## Instructions

Ask the user for:
- Standup channel name
- Key channels to monitor beyond standup
- Jira project key(s) and sprint cadence (2-week or 3-week)
- Their Slack user ID (for DM delivery)
- Their Microsoft 365 email (for calendar data)

### Step 1 — Read standup and key channel activity for the week
Use `mcp__slack__slack_conversation_history` for the standup channel and each key channel, covering the past 7 days. Use `mcp__slack__slack_resolve_user_id` to attribute messages to named individuals.

### Step 2 — Pull Jira velocity
Use `mcp__atlassian__searchJiraIssuesUsingJql` to find:
- Tickets closed this week: `status changed to Done during (startOfWeek(), endOfWeek())`
- Tickets added to in-progress this week: `status changed to "In Progress" during (startOfWeek(), endOfWeek())`
- Carryover candidates: `status not in (Done, Resolved) AND sprint in openSprints() AND created <= -7d`

Compare closed count against prior week if possible to get a velocity trend.

### Step 3 — Pull calendar load
Use `mcp__outlook__outlook_list_events` for the week. Count: total meeting hours, number of meetings per day, ratio of meeting time to available work time. Flag any day with >4 hours of meetings as a maker-time risk day.

### Step 4 — Score team health across 4 dimensions

**Morale signals** (0–10):
- High: specific language, initiative phrases, positive reactions to others' work
- Low: vague updates, passive language, declining participation, silence in channels

**Execution drift** (0–10):
- High: tickets closing, sprint on track, low carryover
- Low: same tickets in standup all week, growing carryover, velocity declining

**Hidden blockers** (0–10):
- High: blockers surfaced early in standup and resolved quickly
- Low: Jira shows "In Progress" tickets with no standup mention, blockers appearing late in the week

**Retention risk** (0–10, lower = higher risk):
- Signals: reduced participation volume, morale language shift, absence from channels, after-hours drop-off

### Step 5 — Generate the reflection
Based on the scores, write an opinionated reflection. Name one pattern you missed this week. Name one leadership gap (something you should have done but didn't). Name one specific adjustment for next week. No hedging.

Use `mcp__slack__slack_post` to DM the reflection to the user.

### Step 6 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/process/`). The file should mirror the output format below with minimal styling — system font, white background, subtle card sections, score bars for the health dimensions, and colored status indicators (green `#22c55e`, amber `#f59e0b`, red `#ef4444`). No external CSS or JS dependencies.

## Output Format

```
WEEKLY REFLECTION — [DATE RANGE]

TEAM HEALTH SCORES
• Morale:           [score]/10 — [one-line rationale]
• Execution Drift:  [score]/10 — [one-line rationale]
• Hidden Blockers:  [score]/10 — [one-line rationale]
• Retention Risk:   [score]/10 — [one-line rationale]

VELOCITY
• Tickets closed: [N] (vs. [N] last week — [up/down/same])
• Carryover candidates: [N]
• Sprint health: [on track / at risk / off track]

PATTERN YOU MISSED
• [Specific observation grounded in data]

LEADERSHIP GAP THIS WEEK
• [Specific thing you should have done — direct, no softening]

ONE ADJUSTMENT FOR NEXT WEEK
• [Concrete, actionable change — not a vague intention]

CALENDAR HEALTH
• Meeting load: [N] hours — [assessment]
• Maker-time days: [N of 5]
```
