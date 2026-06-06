# /ai-team-health — Burnout Risk & Sustainable Pace Monitor

**Segment:** Team Culture → Team Health
**Trigger:** Bi-weekly (alternating Fridays)

## What This Skill Does

Measures meeting load, after-hours Slack activity, Jira ticket distribution, and GitLab commit intensity per person. Delivers a health dashboard — green/amber/red per person — before burnout becomes a team incident.

Burnout is invisible in standups. Engineers performing at 110% look great until they don't.

## Instructions

Ask the user for:
- List of team members' names, Slack handles, and email addresses (for calendar access)
- Their timezone and each IC's local timezone
- Maker time windows (e.g., "no meetings 9 AM–12 PM")
- Jira project key(s)
- Their Slack user ID (for DM delivery)

### Step 1 — Measure meeting load per person
Use `mcp__outlook__outlook_get_schedule` for each IC's email to pull their calendar for the past 2 weeks. Calculate:
- Total meeting hours per week
- Meetings during defined maker-time windows (a violation of protected focus time)
- Days with >4 hours of meetings (high-interruption days)
- Back-to-back meeting blocks (no buffer time)

### Step 2 — Detect after-hours Slack activity
Use `mcp__slack__slack_conversation_history` across standup and key channels for the past 2 weeks. For each IC, identify messages sent outside their local 9 AM–6 PM window. Use `mcp__slack__slack_resolve_user_id` to attribute messages.

Flag: any person with >3 after-hours messages per week on average, or a spike in after-hours activity in the most recent week.

### Step 3 — Assess Jira ticket load
Use `mcp__atlassian__searchJiraIssuesUsingJql`:
```
project in (<PROJECT_KEYS>) AND assignee is not EMPTY AND sprint in openSprints()
```
Count tickets and story points per person. Flag anyone carrying more than 150% of the team average — this is a disproportionate load signal.

### Step 4 — Check GitLab commit intensity (via skill reference)
Note in the output: for GitLab commit frequency data, run `/gitlab-skills:mr-review` or `/gitlab-skills:mr-deep-review` for the relevant team members to identify "hero contributor" risk (sustained high commit volume with no breaks or review lag).

### Step 5 — Score each person
For each IC, assign a color per dimension:
- **Green**: within normal range
- **Amber**: elevated — worth monitoring
- **Red**: at risk — requires action this week

Dimensions: Meeting Load | After-Hours Activity | Ticket Load | (GitLab Intensity — manual)

### Step 6 — Deliver the dashboard
Use `mcp__slack__slack_post` to DM the health dashboard to the manager.

### Step 7 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/people/`). The file should mirror the output format below with minimal styling — system font, white background, one card per team member, and colored status badges (green `#22c55e`, amber `#f59e0b`, red `#ef4444`) for each health dimension. No external CSS or JS dependencies.

## Output Format

```
TEAM HEALTH DASHBOARD — [DATE RANGE]

@[name] — [overall: GREEN / AMBER / RED]
  Meeting Load:       [color] — [N] hrs/week, [N] maker-time violations
  After-Hours:        [color] — [N] messages outside 9-6 window
  Ticket Load:        [color] — [N] tickets / [N] pts ([+/-N%] vs team avg)
  GitLab Intensity:   [check manually via /gitlab-skills:mr-deep-review]
  → Action: [none / monitor / direct conversation needed]

@[name] — [overall]
  ...

TEAM SUMMARY
• At risk: @[names]
• Monitoring: @[names]
• Healthy: @[names]

TOP RISK
• @[name]: [specific risk and recommended action]
```
