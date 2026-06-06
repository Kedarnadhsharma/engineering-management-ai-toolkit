# /run-weekly — Weekly EM Skills Runner

**Trigger:** Every Friday (run before EOD)

## What This Does

Runs all five weekly skills in sequence and produces a single combined HTML report for the week. One command to close out the week with full team visibility.

## Sequence

Run these five skills in order:

1. `/people:ai-energy-check` — who is thriving, cruising, coasting, or at risk this week
2. `/people:ai-recognition-nudge` — unacknowledged wins from this week → draft recognition messages
3. `/people:ai-motivation-scan` — language energy scoring vs 4-week baseline
4. `/process:ai-weekly-reflect` — velocity + health scores + opinionated reflection
5. `/technology:ai-defect-triage` — P1/P2 open bugs and stale tickets → triage agenda

## Instructions

Execute each skill in sequence using the config from CLAUDE.md. Do not ask for inputs — all required values are in CLAUDE.md.

After all five skills complete, produce a single combined HTML file named `[DD-MM-YYYY]-weekly.html` in `.claude/commands/` with five clearly separated sections — one per skill — using the consistent HTML style (system font, white background, card sections, green/amber/red indicators, quadrant sections for energy check).

## Quick Invocation

```
/run-weekly
```

Run this every Friday before EOD. For Monday morning, run `/run-weekly` and additionally `/people:ai-energy-check` to set the week's priorities.
