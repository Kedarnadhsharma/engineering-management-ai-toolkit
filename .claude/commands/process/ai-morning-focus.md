# /ai-morning-focus — Agentic Daily Focus Agent

**Segment:** Before Everything
**Trigger:** Run on demand, or schedule at 8:45 AM Mon–Fri

## What This Skill Does

Pulls your calendar, overnight Slack activity, and Jira ticket changes into a single structured focus brief — delivered to you before reactive work takes over.

1. Fetches your calendar events for today
2. Reads the last 24 hours of messages in your key Slack channels
3. Queries Jira for open tickets assigned to your team with status changes in the last 24 hours
4. Synthesizes all three into a focus brief: where to invest today, what to delegate, key risks, meeting prep

## Instructions

Ask the user for any missing Tier 1 config before proceeding:
- Their Slack user ID (e.g. `U01ABC123`)
- Their key Slack channel names (standup, on-call, engineering)
- Their Jira project key(s)
- Their timezone

Then execute the following steps:

### Step 1 — Fetch today's calendar
Use `mcp__outlook__outlook_list_events` to get today's meetings. For each meeting, use `mcp__outlook__outlook_get_event` to read attendees, description, and any linked notes.

### Step 2 — Read overnight Slack activity
Use `mcp__slack__slack_list_conversations` to resolve the channel IDs for the user's key channels. Then use `mcp__slack__slack_conversation_history` for each channel, filtered to the last 24 hours. Look for: unresolved questions, escalations, blockers mentioned, incidents.

### Step 3 — Query Jira for overnight changes
Use `mcp__atlassian__searchJiraIssuesUsingJql` with a JQL query like:
```
project in (<PROJECT_KEYS>) AND assignee in membersOf("<TEAM>") AND updated >= -24h ORDER BY updated DESC
```
Surface: newly created tickets, status transitions, tickets that moved to blocked.

### Step 4 — Synthesize the focus brief
Produce a structured output with these sections:

**Today's Schedule** — list meetings with time, attendees, and any prep needed
**Overnight Signal** — key Slack threads and Jira changes that need attention
**Where to Focus** — top 2–3 highest-leverage investments for the day
**What to Delegate or Defer** — items that don't require your direct involvement today
**Key Risks** — anything that could blow up today if not addressed
**Meeting Prep** — specific prep needed before any meeting on the calendar

### Step 5 — Deliver the brief
Use `mcp__slack__slack_post` to DM the brief to the user's Slack ID. Format it cleanly with sections. Also print it in the session.

### Step 6 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/process/`). The file should mirror the output format below with minimal styling — system font, white background, subtle card sections, and colored status indicators (green `#22c55e`, amber `#f59e0b`, red `#ef4444`). No external CSS or JS dependencies.

## Output Format

```
MORNING FOCUS — [DATE]

TODAY'S SCHEDULE
• [time] [Meeting name] — [attendees] — Prep: [what to do beforehand]
...

OVERNIGHT SIGNAL
• [Slack/Jira item] — [why it matters]
...

WHERE TO FOCUS
1. [highest leverage action]
2. [second]
3. [third]

WHAT TO DELEGATE OR DEFER
• [item] → [who or when]

KEY RISKS
• [risk] — [mitigation]

MEETING PREP
• [meeting]: [specific prep]
```
