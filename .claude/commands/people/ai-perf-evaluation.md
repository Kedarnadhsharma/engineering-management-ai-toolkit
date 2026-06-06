# /ai-perf-evaluation — Performance Evaluation Evidence Gatherer

**Segment:** People
**Trigger:** On demand during a review cycle

## What This Skill Does

Gathers concrete evidence for a performance evaluation across Jira, Slack, and GitLab. Evaluates the evidence against your engineering rubric so the review is grounded in facts, not recency bias or memory.

1. Gathers evidence across Jira, GitLab (via skill reference), and Slack
2. Evaluates against your engineering level rubric
3. Produces a structured evaluation brief — ready to draft the review from

## Instructions

Ask the user for:
- The engineer's name, Slack handle, and Jira username
- Current level and whether this is a standard review or a leveling review
- Engineering level rubric URL (SharePoint or Confluence) — if not available, use standard dimensions
- Review period (default: last 6 months)
- Jira project key(s)

### Step 1 — Read the rubric
If a SharePoint URL was provided, use `mcp__sharepoint__sharepoint_read_document`. If a Confluence URL, use `mcp__atlassian__getConfluencePage`. Extract the performance criteria for the engineer's current level.

Default dimensions if no rubric is provided:
- **Delivery**: Did they ship what they committed to, on time, at quality?
- **Technical quality**: Code quality, review contributions, architectural judgment
- **Collaboration**: Cross-team work, helping peers, communication
- **Ownership**: End-to-end accountability, proactive risk identification
- **Growth**: Skill development, feedback incorporation, initiative

### Step 2 — Query Jira for the review period
Use `mcp__atlassian__searchJiraIssuesUsingJql`:
```
project in (<PROJECT_KEYS>) AND assignee = "<JIRA_USERNAME>" AND created >= -180d ORDER BY created DESC
```
Categorize: tickets completed vs. started-but-not-closed, average time to resolution, complexity distribution (story points or ticket type), P1/P2 contributions.

### Step 3 — Scan Slack for behavioral evidence
Use `mcp__slack__slack_search` to find:
- The engineer's contributions in technical discussion threads
- Instances of helping or unblocking teammates
- Cross-team collaboration signals
- Incidents where they contributed
- Feedback received from others (positive mentions, thank-yous)

Use `mcp__slack__slack_conversation_history` on relevant threads for full context.

### Step 4 — Reference GitLab MR data
Note in the output: run `/gitlab-skills:mr-deep-review` for this engineer's GitLab handle to gather code review quality, complexity of changes, and mentoring signals in MR comments. This data should be merged into the evaluation brief.

### Step 5 — Evaluate against rubric dimensions
For each rubric dimension, list the evidence found and provide an honest assessment:
- **Strong**: clear evidence consistently demonstrating this criterion
- **Meets expectations**: adequate evidence, performing at level
- **Development area**: partial evidence or gaps — specific improvement needed
- **Insufficient evidence**: not enough data to evaluate — flag for manager follow-up

### Step 6 — Draft the evaluation summary
Synthesize into an evaluation brief. Be specific and direct — name the evidence, name the gaps. Do not hedge or soften observations that are grounded in data.

### Step 7 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/people/`). The file should mirror the output format below with minimal styling — system font, white background, one card per rubric dimension with assessment badges (STRONG `#22c55e`, MEETS `#3b82f6`, DEVELOPMENT AREA `#f59e0b`, INSUFFICIENT `#94a3b8`), and a summary section with the overall rating. No external CSS or JS dependencies.

## Output Format

```
PERFORMANCE EVALUATION — @[name] — [Level] — [Review Period]

RUBRIC EVALUATION

[Dimension: Delivery]
  Evidence:
  • Closed [N] tickets, [N] P1/P2 — [% on-time vs. estimate]
  • [Specific example of strong delivery or missed commitment]
  Assessment: STRONG / MEETS / DEVELOPMENT AREA
  Notes: [specific observation]

[Dimension: Collaboration]
  Evidence:
  • [Slack evidence — specific threads, dates]
  • [Cross-team contributions]
  Assessment: STRONG / MEETS / DEVELOPMENT AREA

[Continue for each rubric dimension]

DEVELOPMENT AREAS
• [Area]: [specific evidence of gap] — [suggested development action]

STRENGTHS
• [Area]: [specific evidence of strength worth recognizing in the review]

EVIDENCE GAPS
• [Dimension]: insufficient data — recommend: [how to fill the gap before finalizing]

OVERALL ASSESSMENT
• Performance level: [Exceeds / Meets / Below expectations]
• Key narrative: [2–3 sentences that capture the core of this person's performance this period]
• Recommended rating (if applicable): [based on rubric]

---
NOTE: Add GitLab MR evidence by running /gitlab-skills:mr-deep-review for @[gitlab_handle].
```
