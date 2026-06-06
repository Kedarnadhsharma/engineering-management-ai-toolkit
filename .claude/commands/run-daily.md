# /run-daily — Daily EM Skills Runner

**Trigger:** Every weekday morning (run before standup)

## What This Does

Runs all three daily skills in sequence and produces a single combined HTML briefing for the day. Designed to be your one command to start the day — no decisions needed.

## Sequence

Run these three skills in order. Each produces its own section in the combined output.

1. `/process:ai-morning-focus` — calendar + overnight Slack + Jira changes → where to focus today
2. `/process:ai-standup-intel` — after standup: blockers, drift, invisible tickets
3. `/process:ai-meeting-debrief` — run at EOD: decisions and actions from today's meetings

## Instructions

Execute each skill in sequence using the config from CLAUDE.md. Do not ask for inputs — all required values are in CLAUDE.md.

After all three skills complete, produce a single combined HTML file named `[DD-MM-YYYY]-daily.html` in `.claude/commands/` with three clearly separated sections — one per skill — using the HTML style from the individual skill outputs (system font, white background, card sections, green/amber/red indicators).

## Quick Invocation

```
/run-daily
```

Run this every weekday. For EOD meeting debrief only, use `/process:ai-meeting-debrief` directly.
