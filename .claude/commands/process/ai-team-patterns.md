# /ai-team-patterns — Pattern Synthesis Agent

**Segment:** People
**Trigger:** After your 1:1 block ends, or weekly on Fridays

## What This Skill Does

Reads standup history and Jira data across all ICs for the past 2 weeks and surfaces cross-cutting org-level patterns that no single 1:1 would reveal — silos, overload, recurring blockers, morale trends.

1. Reads standup history across all ICs for the past 2 weeks
2. Identifies: who is siloed, who is overloaded, recurring blockers appearing across multiple people, morale language trends
3. Correlates with Jira ticket ownership data
4. Delivers org-level insight to you via DM

## Instructions

Ask the user for:
- Standup channel name
- List of team members' Slack handles
- Jira project key(s)
- Their Slack user ID (for DM delivery)

### Step 1 — Read standup history for all ICs
Use `mcp__slack__slack_conversation_history` on the standup channel for the past 14 days. Use `mcp__slack__slack_resolve_user_id` to attribute each message to a named team member.

Organize messages by person so you can compare across individuals.

### Step 2 — Detect cross-cutting patterns

**Overload signals**: one person appearing in multiple blockers as a dependency ("waiting on @X"), or carrying significantly more ticket volume than peers.

**Silo signals**: individuals whose standup updates never mention other team members, never reference cross-team work, and whose Jira tickets have no co-assignees or watchers from outside the team.

**Recurring blockers**: the same external dependency, environment issue, or process friction mentioned by multiple people across the 2-week window.

**Morale language trends**: compare energy and specificity of language at the start of the 2-week window vs. the end. Declining specificity ("working on stuff") or increasing passive language ("had to", "was blocked") is a signal.

**Participation trends**: who posts every day vs. inconsistently — and whether any pattern correlates with workload or events.

### Step 3 — Correlate with Jira
Use `mcp__atlassian__searchJiraIssuesUsingJql` to get ticket ownership and load per person:
```
project in (<PROJECT_KEYS>) AND assignee is not EMPTY AND updated >= -14d
```
Cross-reference with standup patterns: who is carrying the most tickets relative to what they mention in standup?

### Step 4 — Synthesize and deliver
Build org-level insight — not individual summaries, but patterns that span the team. Use `mcp__slack__slack_post` to DM the synthesis to the manager.

### Step 5 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/process/`). The file should mirror the output format below with minimal styling — system font, white background, subtle card sections, and colored status indicators (green `#22c55e`, amber `#f59e0b`, red `#ef4444`). No external CSS or JS dependencies.

## Output Format

```
TEAM PATTERNS — [DATE RANGE]

OVERLOAD SIGNALS
• @[name]: [evidence — ticket count, standup mentions, dependency appearances]
  → Risk: [what breaks if this continues]
  → Action: [suggested intervention]

SILO SIGNALS
• @[name]: [evidence — no cross-team mentions, isolated ticket work]
  → Risk: [knowledge bus factor, reduced collaboration]
  → Action: [suggested pairing or visibility opportunity]

RECURRING BLOCKERS (affects multiple people)
• [Blocker]: mentioned by @[name1], @[name2] — [N] times over 2 weeks
  → Action: [systemic fix or escalation needed]

MORALE LANGUAGE TRENDS
• [Week 1 vs Week 2 observation — specific, not vague]
  → Signal: [what this suggests]

PARTICIPATION TRENDS
• [Who is consistent vs. inconsistent and any notable pattern]

ORG-LEVEL INSIGHT
• [One key thing this team needs that no single 1:1 would surface]
```
