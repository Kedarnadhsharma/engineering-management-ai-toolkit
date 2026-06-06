# /ai-promo-readiness — Evidence Gathering Agent

**Segment:** People
**Trigger:** On demand when preparing a promotion case

## What This Skill Does

Gathers concrete evidence for a promotion case across Jira, GitLab (via skills), and Slack. Maps evidence to your engineering level rubric and identifies gaps with suggested development actions — ready to drop into the promo doc.

1. Queries Jira for the engineer's ticket history — scope, complexity, ownership, cross-team impact
2. Scans Slack for cross-functional collaboration, technical leadership, initiative signals
3. Maps evidence to your level rubric and identifies gaps
4. Produces a structured evidence brief

## Instructions

Ask the user for:
- The engineer's name, Slack handle, and Jira username
- Their GitLab username (for referencing MR history via `gitlab-skills:mr-deep-review`)
- Current level and target level
- Engineering level rubric URL (SharePoint or Confluence)
- Jira project key(s)
- Time window to cover (default: last 6 months)

### Step 1 — Read the level rubric
If a SharePoint URL was provided, use `mcp__sharepoint__sharepoint_read_document` to read the rubric. If a Confluence URL was provided, use `mcp__atlassian__getConfluencePage`. Extract the criteria for the target level.

If no rubric URL is provided, use these standard dimensions:
- **Technical scope**: complexity and ambiguity of work undertaken
- **Ownership**: end-to-end ownership vs. execution of defined tasks
- **Influence**: impact on team direction, architecture, or process
- **Cross-team collaboration**: working across team boundaries
- **Mentoring**: supporting or unblocking peers
- **Initiative**: self-directed work, proposals, improvements without being asked

### Step 2 — Query Jira ticket history
Use `mcp__atlassian__searchJiraIssuesUsingJql`:
```
project in (<PROJECT_KEYS>) AND assignee = "<JIRA_USERNAME>" AND created >= -180d ORDER BY created DESC
```
For each ticket, note: complexity indicators (story points, epic size, cross-team dependencies), scope (feature vs. bug vs. tech debt), and outcome (resolved, shipped, abandoned).

Look specifically for:
- High-complexity tickets (large story points or multi-sprint work)
- Cross-team tickets (components outside the team's primary area)
- Tickets where the engineer was the primary owner with no handholding
- Tickets the engineer created themselves (initiative signal)

### Step 3 — Scan Slack for leadership signals
Use `mcp__slack__slack_search` to search for the engineer's handle in:
- Technical decision threads (architecture, design, approach discussions)
- Cross-team channels
- Help/support threads (where they assisted others)
- Incidents channels (where they contributed during incidents)

Use `mcp__slack__slack_conversation_history` to read relevant threads for full context.

Look for:
- Technical opinions shared in group discussions
- Unblocking teammates (DMs or threads where they helped)
- Proactive communication (raising risks, surfacing issues before asked)
- Cross-team collaboration (engaging with partner team members)

### Step 4 — Map evidence to rubric
For each rubric criterion at the target level, list the concrete evidence found. Be specific — ticket IDs, Slack thread dates, quotes. If a criterion has no evidence, flag it as a gap.

### Step 5 — Identify gaps and suggest development actions
For each gap, suggest a concrete development action with a realistic timeline.

### Step 6 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/people/`). The file should mirror the output format below with minimal styling — system font, white background, one card per rubric criterion, and colored verdict badges: STRONG `#22c55e`, PARTIAL `#f59e0b`, GAP `#ef4444`. No external CSS or JS dependencies.

## Output Format

```
PROMO READINESS — @[name] — [Current Level] → [Target Level]
Evidence window: [date range]

RUBRIC EVIDENCE

[Criterion: e.g. Technical Scope]
  Evidence:
  • [TICKET-ID] [Title] — [why this demonstrates the criterion]
  • [Slack thread, date] — "[quote or summary]"
  Verdict: STRONG / PARTIAL / GAP

[Criterion: e.g. Cross-Team Collaboration]
  Evidence:
  • [specific example]
  Verdict: STRONG / PARTIAL / GAP

GAPS TO ADDRESS
• [Criterion]: No evidence found
  → Development action: [specific, time-bound suggestion]
  → Timeline: [realistic estimate]

OVERALL READINESS
• Ready to submit: YES / NOT YET
• Strongest evidence: [criterion]
• Critical gap: [criterion]
• Recommended next step: [one concrete action]

---
NOTE: GitLab MR history — run /gitlab-skills:mr-deep-review for @[gitlab_username] to add
code review quality and complexity evidence to this brief.
```
