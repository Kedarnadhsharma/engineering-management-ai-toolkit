# /ai-energy-check — Individual Energy & Thriving Monitor

**Segment:** Team Culture → Motivation + Health
**Trigger:** Monday morning, or on demand before a 1:1

## What This Skill Does

Scores each IC across four energy signals — output, initiative, social, and language — and maps the team into a Thriving / Cruising / Coasting / At Risk quadrant. Tells you who to prioritize and what kind of conversation to have with each person.

Different energy states need different responses. A "Coasting" engineer needs curiosity, not pressure. An "At Risk" engineer may need a direct conversation, not another goal-setting session.

## Instructions

Ask the user for:
- List of team members' Slack handles
- Standup channel name
- Jira project key(s)
- Their Slack user ID (for DM delivery)
- Whether to run for the full team or a specific person (default: full team)

### Step 1 — Read standup and channel activity for the past week
Use `mcp__slack__slack_conversation_history` on the standup channel and key team channels for the past 7 days. Use `mcp__slack__slack_resolve_user_id` to attribute all messages to named individuals.

Also fetch the prior 4 weeks for baseline comparison.

### Step 2 — Pull Jira velocity per person
Use `mcp__atlassian__searchJiraIssuesUsingJql`:
```
project in (<PROJECT_KEYS>) AND assignee = "<JIRA_USERNAME>" AND status changed to Done during (startOfWeek(-1w), endOfWeek())
```
Run for each team member. Compare this week's closed count against their 4-week average.

### Step 3 — Score each IC across 4 energy dimensions

**Output energy** (are they shipping more or less than their 4-week average?):
- High: ticket close rate above baseline, features or PRs shipped
- Low: ticket close rate below baseline, nothing shipped this week

**Initiative energy** (are they volunteering and proposing — or waiting to be asked?):
- High: "I'll take this", "I noticed X and propose Y", asking questions proactively, picking up unassigned work
- Low: only responding to direct asks, no self-directed work mentioned in standup

**Social energy** (are they engaging teammates, reacting, showing up in discussions?):
- High: @-mentioning peers, reacting to others' messages, participating in discussions beyond standup
- Low: minimal interaction, standup-only presence, no reactions or thread participation

**Language energy** (is their language specific and forward-looking, or vague and past-tense?):
- High: "I'm building X to solve Y", "by Thursday I'll have Z", specific technical language
- Low: "working on it", "had some issues", "still investigating", past-tense only

### Step 4 — Map to quadrant
Combine the four scores:

| Quadrant | Pattern |
|---|---|
| **Thriving** | All four signals above baseline |
| **Cruising** | 2–3 signals at or above baseline, no red flags |
| **Coasting** | 1–2 signals below baseline, declining initiative or language energy |
| **At Risk** | 3–4 signals significantly below baseline, or a sharp drop from prior week |

### Step 5 — Suggest the right conversation type
Each quadrant needs a different response:
- **Thriving**: recognition + stretch opportunity
- **Cruising**: maintain, light check-in, look for growth edge
- **Coasting**: curiosity-first conversation — what's absorbing their energy outside of work?
- **At Risk**: direct, private conversation this week — not a performance conversation, but a genuine check-in

### Step 6 — Deliver the energy map
Use `mcp__slack__slack_post` to DM the energy map to the manager.

### Step 7 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/people/`). The file should mirror the output format below with minimal styling — system font, white background, four quadrant sections (Thriving, Cruising, Coasting, At Risk) each with a distinct header color (green `#22c55e`, blue `#3b82f6`, amber `#f59e0b`, red `#ef4444`), and one card per person. No external CSS or JS dependencies.

## Output Format

```
ENERGY CHECK — Week of [DATE]

THRIVING
• @[name]: [evidence across dimensions — specific]
  → Action: recognize publicly + offer stretch opportunity

CRUISING
• @[name]: [evidence — steady but not exceptional]
  → Action: light check-in, look for growth edge

COASTING
• @[name]: [evidence — below baseline signals]
  Signals: Output [↓/↑] | Initiative [↓/↑] | Social [↓/↑] | Language [↓/↑]
  → Action: curiosity-first 1:1 — ask what's going on, not why aren't you performing

AT RISK
• @[name]: [evidence — sharp drop or sustained low signals]
  Signals: [specific observations]
  → Action: direct private conversation THIS WEEK

PRIORITY THIS WEEK
1. @[name] — [why they're the priority and what kind of conversation to have]
2. @[name]
```
