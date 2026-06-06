# /ai-motivation-scan — Weekly Engagement Drift Detector

**Segment:** Team Culture → Motivation
**Trigger:** Monday morning before your week starts

## What This Skill Does

Reads standup updates and Slack activity for each IC across the past week, scores language energy against each person's 4-week baseline, and delivers a private named signal: who is energized, who is coasting, who may need a check-in.

Motivation drops 2–4 weeks before a resignation or a performance conversation. This skill catches the signal while there's still time to act.

## Instructions

Ask the user for:
- Standup channel name
- List of team members' Slack handles
- Their Slack user ID (for DM delivery)

### Step 1 — Read standup updates for the past week
Use `mcp__slack__slack_conversation_history` on the standup channel for the past 7 days. Use `mcp__slack__slack_resolve_user_id` to attribute each message to a named team member.

### Step 2 — Read the 4-week baseline
Fetch the prior 4 weeks of standup history from the same channel. Build a per-person baseline: average message length, frequency of initiative phrases, frequency of vague/passive phrases.

### Step 3 — Score language energy for this week
For each person, score the past week's standup updates across two dimensions:

**High-energy markers** (score +1 each):
- Specific task descriptions ("implemented X", "shipped Y", "reviewed Z with @name")
- Initiative phrases ("I'll pick up", "I noticed", "I'm proposing", "I reached out")
- Completion language ("closed", "merged", "deployed", "resolved")
- Positive cross-team signals ("helping @name with", "unblocked by")

**Low-energy markers** (score -1 each):
- Vague progress ("still working on", "making progress", "working on bugs")
- Passive/blocked language ("couldn't", "was blocked", "waiting on", "had to")
- Repetition: same task description as prior days with no movement language
- Absence: missing standup post(s) this week

Compare this week's score against their 4-week average. A deviation of more than 20% is a meaningful signal.

### Step 4 — Check presence signals
Use `mcp__slack__slack_user_presence` to check if any team member shows unusual absence or has significantly reduced message activity across all channels this week (not just standup).

### Step 5 — Synthesize and deliver
Categorize each person:
- **Energized**: above baseline, initiative markers present
- **Steady**: on baseline, no concerning signals
- **Coasting**: below baseline, vague language, repetition
- **Check-in needed**: significant drop from baseline, absence signals, passive language throughout

Use `mcp__slack__slack_post` to DM the scan results to the manager privately.

### Step 6 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/people/`). The file should mirror the output format below with minimal styling — system font, white background, subtle card sections, and colored status indicators (green `#22c55e`, amber `#f59e0b`, red `#ef4444`). No external CSS or JS dependencies.

## Output Format

```
MOTIVATION SCAN — Week of [DATE]

ENERGIZED
• @[name]: [specific evidence — e.g., "shipped 3 tickets, proactively picked up X"]

STEADY
• @[name]: on baseline — no action needed

COASTING (below baseline)
• @[name]: [evidence — e.g., "same task in standup 4 days running, vague language"]
  → Suggested: [curiosity-first check-in, not pressure]

CHECK-IN NEEDED
• @[name]: [evidence — e.g., "significant language shift mid-week, two missed standups"]
  → Suggested: [direct check-in this week, private conversation]

BASELINE NOTES
• Scan covers [N] standup posts across [N] team members
• Baseline window: [date range]
```
