# /ai-standup-intel — Blockers & Drift Detection Agent

**Segment:** Process
**Trigger:** Daily, 30 minutes after standup window closes

## What This Skill Does

Reads all standup updates from the team's standup channel, detects implicit blockers and ticket drift, and delivers a private manager-level synthesis — not a summary for the team, but signal for you.

1. Reads all standup messages posted today in the standup channel
2. Detects implicit blockers: vague language, same task repeated 3+ days, "couldn't run X" patterns
3. Cross-references Jira: tickets marked "In Progress" with no activity in 3+ days
4. Posts a named drift risk report with suggested interventions to you via DM

## Instructions

Ask the user for any missing config before proceeding:
- Standup channel name
- Jira project key(s)
- Their Slack user ID (for DM delivery)
- Team members' Slack handles (to attribute updates)

### Step 1 — Read today's standup updates
Use `mcp__slack__slack_list_conversations` to resolve the standup channel ID. Use `mcp__slack__slack_conversation_history` to fetch today's messages. Filter to only messages posted by team members.

Use `mcp__slack__slack_resolve_user_id` to map each Slack handle to a real name.

### Step 2 — Detect implicit blockers
For each team member's standup update, flag:
- **Vague progress**: "working on it", "still investigating", "making progress" with no specifics
- **Stale task**: same task mentioned 3+ consecutive days with no movement language
- **Explicit blockers**: any "blocked", "waiting on", "can't proceed until" language
- **Absence**: team members who did not post a standup update today

### Step 3 — Cross-reference Jira
Use `mcp__atlassian__searchJiraIssuesUsingJql` to find:
```
project in (<PROJECT_KEYS>) AND status = "In Progress" AND updated <= -3d
```
For each stale ticket, check whether the assignee mentioned it in standup. Flag tickets that are "In Progress" in Jira but invisible in standup — these are the highest-risk drift signals.

### Step 4 — Synthesize and deliver
Build a private synthesis for the manager with:
- Named drift risks (person + ticket + how long)
- Implicit blockers detected (person + what was said + why it's a signal)
- Missing standup participants
- Suggested interventions for each flagged item

Use `mcp__slack__slack_post` to DM the synthesis to the user's Slack ID.

### Step 5 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/process/`). The file should mirror the output format below with minimal styling — system font, white background, subtle card sections, and colored status indicators (green `#22c55e`, amber `#f59e0b`, red `#ef4444`). No external CSS or JS dependencies.

## Output Format

```
STANDUP INTEL — [DATE]

DRIFT RISKS
• @[name]: [TICKET-ID] — In Progress for [N] days, last standup mention: "[quote]"
  → Suggested: Check in directly before EOD

IMPLICIT BLOCKERS
• @[name]: "[exact quote from standup]"
  → Signal: [why this is a blocker pattern]
  → Suggested: [intervention]

MISSING STANDUPS
• @[name] — no update posted today

CLEAN SIGNAL
• @[name]: on track — [ticket] moving, no blockers detected
```
