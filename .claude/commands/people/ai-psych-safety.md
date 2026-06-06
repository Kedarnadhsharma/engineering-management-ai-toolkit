# /ai-psych-safety — Voice & Participation Health Monitor

**Segment:** Team Culture → Psychological Safety
**Trigger:** Monthly

## What This Skill Does

Measures participation distribution in standups and team discussions, detects topic avoidance patterns, and flags meeting dynamics risk. Delivers a safety signal with named gaps and 2–3 specific actions.

Psychological safety is the number-one predictor of high-performing teams (Google Project Aristotle). You can't feel it from inside the room — you need the data to see it clearly.

## Instructions

Ask the user for:
- Standup channel name and other key team discussion channels
- List of team members' Slack handles
- Key decision-making meeting titles (recurring meetings where architectural or roadmap decisions are made)
- Their Slack user ID (for DM delivery)

### Step 1 — Measure standup participation distribution
Use `mcp__slack__slack_conversation_history` on the standup channel for the past 30 days. Use `mcp__slack__slack_resolve_user_id` to attribute posts. For each team member, calculate:
- Total standup posts (out of possible posts for the month)
- Average message length
- Frequency of questions asked vs. statements only
- Participation consistency (steady vs. clustered around certain days)

Use `mcp__slack__slack_channel_info` to get the total channel membership count and calculate participation rates.

### Step 2 — Scan team channels for participation inequality
Use `mcp__slack__slack_conversation_history` on key team discussion channels for 30 days. For each channel, identify:
- What percentage of messages come from the top 2–3 contributors?
- Who never initiates threads or raises topics but only responds?
- Who reacts with emoji but rarely writes text responses?

Flag channels where >60% of substantive discussion comes from ≤30% of members — a participation inequality signal.

### Step 3 — Detect topic avoidance
Look for recurring topics that appear once in discussion then disappear:
- A concern raised in standup that was never followed up on
- A question asked in a thread that received no response
- A topic raised in multiple 1-on-1 DMs but never in the group channel (requires user to share this context if applicable)

Also look for: topics that clearly affect the team (incidents, process failures, workload) that are discussed only via DM or not at all in group channels.

### Step 4 — Flag meeting dynamics risk
Use `mcp__outlook__outlook_list_events` to find recurring decision-making meetings (by the titles the user provided). For each meeting, check the attendee list. Flag:
- Recurring "optional" attendees who are actually affected by decisions made
- Consistent absence of specific team members from key decision meetings
- Meetings where all ICs are present but historically one or two people dominate (note this as a manual observation prompt, not something measurable from Outlook alone)

### Step 5 — Score overall psychological safety
Score 1–5 across three dimensions:
- **Voice distribution**: are multiple people contributing ideas and concerns, or just a few?
- **Topic coverage**: are difficult topics (process failures, workload, disagreements) surfaced openly?
- **Meeting inclusion**: is relevant input being gathered from the people closest to the work?

### Step 6 — Deliver the safety signal
Use `mcp__slack__slack_post` to DM the safety signal to the manager privately.

### Step 7 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/people/`). The file should mirror the output format below with minimal styling — system font, white background, score bars for the three dimensions (color-coded 1–5: red below 3, amber at 3, green 4–5), and card sections for participation and topic avoidance signals. No external CSS or JS dependencies.

## Output Format

```
PSYCHOLOGICAL SAFETY SIGNAL — [MONTH]

OVERALL SCORE: [N]/5
Voice Distribution: [N]/5 | Topic Coverage: [N]/5 | Meeting Inclusion: [N]/5

PARTICIPATION DISTRIBUTION — STANDUP
• @[name]: [N]/[N] posts ([%]) — [Consistent / Irregular / Silent]
• @[name]: ...
Inequality flag: [Yes — top 2 people account for [%] of content / No]

PARTICIPATION INEQUALITY — DISCUSSION CHANNELS
• #[channel]: top 3 contributors = [%] of messages
  Silent members: @[name], @[name]
  → Risk: important perspectives not being heard

TOPIC AVOIDANCE SIGNALS
• [Topic]: raised on [date] by @[name] — no follow-up in [N] days
  → Risk: [name] may have learned it's not safe to raise this again
  → Action: explicitly revisit in a 1:1 or team retro

MEETING INCLUSION GAPS
• [Meeting name]: @[name] is not on the invite but is directly affected by [decision type]
  → Action: add as optional or establish a feedback loop

2–3 ACTIONS
1. [Specific action — e.g., "Explicitly call on @name in next team discussion to surface their perspective"]
2. [Specific action]
3. [Specific action]
```
