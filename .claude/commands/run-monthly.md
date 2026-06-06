# /run-monthly — Monthly EM Skills Runner

**Trigger:** First Monday of the month

## What This Does

Runs the two monthly skills that need a 30-day data window. Produces a combined monthly team culture HTML report.

## Sequence

Run these two skills in order:

1. `/people:ai-collab-map` — collaboration map: @-mention density, silo signals, over-reliance patterns, cross-functional gaps
2. `/people:ai-psych-safety` — psychological safety signal: participation distribution, topic avoidance, meeting inclusion gaps

## Instructions

Execute each skill in sequence using the config from CLAUDE.md. Do not ask for inputs — all required values are in CLAUDE.md.

After both skills complete, produce a single combined HTML file named `[DD-MM-YYYY]-monthly.html` in `.claude/commands/` with two clearly separated sections using the consistent HTML style (score bars for psych safety, connection density indicators for collab map).

## Quick Invocation

```
/run-monthly
```

Run on the first Monday of each month, before your team sync or 1:1 week.
