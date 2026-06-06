# /ai-defect-triage — Jira-Native Clustering Agent

**Segment:** Technology
**Trigger:** Daily before triage block, or on demand

## What This Skill Does

Queries Jira directly for your team's open P1/P2 bugs and stale in-progress tickets, cross-references with standup updates to surface invisible drift, clusters by root cause area, and delivers a pre-populated triage agenda.

1. Queries Jira for open P1/P2 bugs and tickets with no assignee movement in 3+ days
2. Cross-references standup updates to find tickets "In Progress" but never mentioned
3. Clusters by root cause area, flags ownership gaps, ranks by customer impact
4. Delivers a triage agenda — no CSV, no paste

## Instructions

Ask the user for:
- Jira project key(s)
- What P1/P2 looks like in their project (e.g. `Priority = Critical`, label `P1`, or a custom field)
- Component or label filters for their product area (if needed)
- Standup channel name (for cross-referencing)
- Whether Salesforce cases are relevant (optional enrichment)
- Their Slack user ID (for DM delivery)

### Step 1 — Query P1/P2 open bugs
Use `mcp__atlassian__searchJiraIssuesUsingJql`:
```
project in (<PROJECT_KEYS>) AND issuetype = Bug AND priority in (Critical, High) AND status not in (Done, Resolved, Closed) ORDER BY priority ASC, updated ASC
```
Adjust the priority values to match what the user provided.

### Step 2 — Query stale in-progress tickets
```
project in (<PROJECT_KEYS>) AND status = "In Progress" AND updated <= -3d ORDER BY updated ASC
```

### Step 3 — Cross-reference with standup
Use `mcp__slack__slack_conversation_history` on the standup channel for the last 5 days. For each stale ticket found in Step 2, check whether its ticket ID or topic appears in any standup message. Flag tickets that are invisible in standup — these represent the highest ownership risk.

### Step 4 — Optionally enrich with Salesforce
If the user has Salesforce connected and uses it for customer cases, use `mcp__salesforce__salesforce_search_tickets` to find open customer cases that correlate with the P1/P2 Jira tickets. Add customer impact context to the triage agenda.

### Step 5 — Cluster and rank
Group the tickets by root cause area (component, label, or theme). Within each cluster:
- Rank by: severity + customer impact + days stale + ownership clarity
- Flag ownership gaps: tickets assigned to someone who hasn't touched them in 3+ days with no standup mention

### Step 6 — Deliver the triage agenda
Use `mcp__slack__slack_post` to DM the triage agenda to the user.

### Step 7 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/technology/`). The file should mirror the output format below with minimal styling — system font, white background, one section per cluster, ticket rows with priority badges (P1 `#ef4444`, P2 `#f59e0b`), and an ownership gaps section. No external CSS or JS dependencies.

## Output Format

```
DEFECT TRIAGE — [DATE]

CLUSTER: [Root Cause Area / Component]
  🔴 [TICKET-ID] [Title] — P[priority] — [N] days open — Assignee: @[name]
     Customer impact: [if Salesforce data available]
     Standup visibility: [last mentioned / INVISIBLE]
     → Action: [escalate / reassign / unblock]

  🟡 [TICKET-ID] [Title] — P[priority] — [N] days open — Assignee: @[name]
     → Action: [check in / needs estimate]

CLUSTER: [Next Area]
  ...

OWNERSHIP GAPS
• [TICKET-ID]: assigned to @[name], no movement in [N] days, zero standup mentions
  → Action: reassign or explicit check-in today

SUMMARY
• Total P1/P2 open: [N]
• Stale in-progress: [N]
• Invisible in standup: [N]
• Clusters requiring immediate attention: [list]
```
