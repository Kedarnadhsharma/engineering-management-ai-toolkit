# /run-biweekly — Sprint Cadence EM Skills Runner

**Trigger:** Every alternating Friday (runs on sprint boundary weeks — same day as /run-weekly)

## What This Does

Runs the three bi-weekly skills that need a full sprint window of data. Produces a combined sprint health HTML report. Run this on the same Friday as `/run-weekly` at sprint end.

## Sequence

Run these three skills in order:

1. `/people:ai-team-health` — burnout risk dashboard: after-hours Slack + Jira load + (calendar if available)
2. `/people:ai-team-patterns` — cross-IC org-level patterns: silos, overload, recurring blockers, morale trends
3. `/process:ai-team-patterns` — standup participation trends and language drift across the sprint

## Instructions

Execute each skill in sequence using the config from CLAUDE.md. Do not ask for inputs — all required values are in CLAUDE.md.

After all three skills complete, produce a single combined HTML file named `[DD-MM-YYYY]-sprint-health.html` in `.claude/commands/` with three clearly separated sections using the consistent HTML style.

## Quick Invocation

```
/run-biweekly
```

Run on sprint-end Fridays alongside `/run-weekly`. Typically alternates: one Friday run both, next Friday run only `/run-weekly`.
