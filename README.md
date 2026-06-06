# Engineering Management AI Toolkit - EM Skills 

---

## Motivation

Engineering management is full of signal — standup messages, Jira updates, Slack threads, calendar invites, MRs, offhand comments in meetings. The problem is never a lack of data. It's that the data is scattered, time-consuming to collect, and easy to misread when you're already in the middle of five other things.

Most EMs rely on memory and gut feel for the things that matter most: who's burning out, whose work is going unrecognized, which ticket has been "in progress" for two weeks without anyone saying anything. These gaps don't show up in dashboards. They show up in attrition, in missed deadlines, in a 1:1 where someone tells you they've been struggling for a month.

This toolkit exists to close that gap — not by replacing judgment, but by doing the signal collection so you don't have to. Each skill is a specific question an EM needs to answer regularly, automated into a single command that reads the real sources (Slack, Jira, calendar) and produces an actionable brief.

The goal is to give back the time that reactive work consumes — so the energy you do spend on your team is focused, deliberate, and informed.

---

## EM Skills — Engineering Management AI Toolkit

Claude Code slash commands for engineering managers. Covers the full EM operating loop: daily focus, team health, 1:1s, performance reviews, recognition, and technical delivery.

All skills auto-load `CLAUDE.md` for team configuration — no need to re-enter team members, Jira board, or Slack channels each time.

> "Most engineering managers don't lack judgment — they lack clean, timely signal."

Without tooling, an Engineering Manager spends 20–30 minutes every morning acting as a **human ETL pipeline**: manually pulling data from Slack, Jira, GitLab, and observability tools just to answer the question *"what is the state of my team right now?"* That time belongs to coaching, unblocking, and deciding. The skills in this toolkit reclaim it.

---

## Screenshots

### `/people:ai-team-health` — Team Health Dashboard
Green / Amber / Red per engineer, ticket load, after-hours signals, and manager action prompts — all in one view.

![Team Health Dashboard](docs/screenshots/team-health-screenshot.png)

### `/people:ai-recognition-nudge` — Recognition Nudge
Unacknowledged wins surfaced from Slack and Jira, with ready-to-post draft messages per engineer.

![Recognition Nudge](docs/screenshots/recognition-nudge-screenshot.png)

---

## How Engineering Managers Benefit

**Less time on information gathering, more time on actual management.**
The average EM spends 30–60 minutes before a 1:1 piecing together context from Jira, Slack history, and memory. Skills like `/people:ai-1on1-prep` and `/people:ai-energy-check` do that in seconds, letting you walk in prepared instead of catching up.

**Early warning before problems become incidents.**
Burnout, disengagement, and ticket drift are invisible in standups. `/people:ai-team-health` measures after-hours Slack activity and ticket load before someone is at breaking point. `/process:ai-standup-intel` surfaces stale tasks and implicit blockers that team members may not surface themselves.

**Recognition that actually happens.**
Most EMs intend to recognize good work more often. In practice, wins get lost in the noise of the week. `/people:ai-recognition-nudge` runs every Friday, identifies unacknowledged wins with specific evidence, and drafts ready-to-post messages — removing the friction between intention and action.

**Consistent performance and promotion quality.**
Writing a strong performance review or promo case from scratch under deadline pressure leads to recency bias and missed evidence. `/people:ai-perf-evaluation` and `/people:ai-promo-readiness` draw on a full sprint or quarter of signals, not just what you happened to remember last week.

**Team dynamics made visible.**
Silos, over-reliance on a single IC, participation gaps in meetings — these patterns take weeks to form and are easy to miss day-to-day. `/people:ai-collab-map` and `/people:ai-psych-safety` run monthly and surface these trends before they become cultural problems.

**A forcing function for good EM habits.**
The run commands (`/run-daily`, `/run-weekly`, `/run-biweekly`, `/run-monthly`) turn sporadic attention into a reliable cadence. The habits that make a great EM — consistent 1:1 prep, regular team health checks, weekly recognition — become the default, not the aspiration.

---

## Framework: People, Process, Technology

Skills are organized across three dimensions that every EM must operate in every day. When one is neglected, the others degrade: ignored people problems become process failures; broken processes create technology instability; technology fires consume time that should go to people and process.

```
┌─────────────────────────────────────────────────────────────────────┐
│               MAXIMUM LEVERAGE FRAMEWORK FOR EMs                    │
│                                                                     │
│   PEOPLE            PROCESS              TECHNOLOGY                 │
│   ───────────       ────────────         ───────────────            │
│   Who needs         What is blocked      What is broken             │
│   unblocking?       or at risk?          or at risk?                │
│                                                                     │
│   Who is ready      What needs           What needs                 │
│   to grow?          deciding?            reviewing?                 │
│                                                                     │
│   Who am I          What are we          What is shipping           │
│   under-investing   over-investing       that shouldn't?            │
│   in this week?     time into?                                      │
│                                                                     │
│         ↓                  ↓                    ↓                   │
│    Lead & Coach      Decide & Unblock      Maintain & Ship          │
└─────────────────────────────────────────────────────────────────────┘
```

**The daily allocation target** (adjust based on your context):

| Segment | Time Target | Signal you're over-indexed |
|---|---|---|
| People | 30–40% | You have no time for process or tech context |
| Process | 25–35% | Every day feels like admin; team is blocked waiting on you |
| Technology | 25–35% | You are the de-facto tech lead, not the manager |

Skill folders mirror this framework:

| Group | Folder | Focus |
|---|---|---|
| People | `.claude/commands/people/` | Individual health, growth, motivation, 1:1s, performance |
| Process | `.claude/commands/process/` | Team rituals — standups, meetings, weekly cadence |
| Technology | `.claude/commands/technology/` | Technical delivery, defect triage, quality |

---

## Skill Frequency Guide

### Daily

| Skill | Command | When to run |
|---|---|---|
| Morning Focus | `/process:ai-morning-focus` | First thing — before standup |
| Standup Intel | `/process:ai-standup-intel` | After standup — cross-ref Slack vs Jira reality |
| Meeting Debrief | `/process:ai-meeting-debrief` | After key meetings — capture decisions and actions |

### Weekly

| Skill | Command | When | Why |
|---|---|---|---|
| Energy Check | `/people:ai-energy-check` | Monday morning | Tells you who to prioritize in 1:1s that week |
| Recognition Nudge | `/people:ai-recognition-nudge` | Friday EOD | Surfaces unacknowledged wins before the week closes |
| 1:1 Prep | `/people:ai-1on1-prep` | Before each 1:1 | Run per IC you're meeting — personalized coaching brief |
| Weekly Reflect | `/process:ai-weekly-reflect` | Friday | Velocity + health scores + opinionated week-in-review |
| Defect Triage | `/technology:ai-defect-triage` | Monday or Wednesday | Keeps P1/P2 backlog visible; aligned to sprint cadence |

### Bi-weekly (each sprint)

| Skill | Command | When | Why |
|---|---|---|---|
| Team Health | `/people:ai-team-health` | Alternating Fridays | Burnout signal — after-hours + ticket load + meeting load |
| Team Patterns | `/process:ai-team-patterns` | Mid-sprint | Org-level signals — silos, overload, morale trends |
| Motivation Scan | `/people:ai-motivation-scan` | Mid-sprint | Language energy scoring vs 4-week baseline |

### Monthly

| Skill | Command | Why monthly |
|---|---|---|
| Collab Map | `/people:ai-collab-map` | Silo and over-reliance patterns take weeks to form |
| Psych Safety | `/people:ai-psych-safety` | Participation trends need a 30-day window to be meaningful |

### On demand

| Skill | Command | When to use |
|---|---|---|
| Promo Readiness | `/people:ai-promo-readiness` | IC approaching promotion eligibility or ahead of calibration |
| Perf Evaluation | `/people:ai-perf-evaluation` | Review cycle — run per person you're writing a review for |

---

## Aggregate Run Commands

Four commands that bundle all skills for each cadence into a single invocation. Each produces a combined HTML report for that period — one document instead of separate files per skill.

| Command | When | Skills bundled | Output file |
|---|---|---|---|
| `/run-daily` | Every weekday morning | Morning Focus → Standup Intel → Meeting Debrief | `DD-MM-YYYY-daily.html` |
| `/run-weekly` | Every Friday | Energy Check → Recognition Nudge → Motivation Scan → Weekly Reflect → Defect Triage | `DD-MM-YYYY-weekly.html` |
| `/run-biweekly` | Sprint-end Fridays | Team Health → Team Patterns | `DD-MM-YYYY-sprint-health.html` |
| `/run-monthly` | First Monday of month | Collab Map → Psych Safety | `DD-MM-YYYY-monthly.html` |

**Usage:** type the command and all skills run in sequence automatically using config from `CLAUDE.md` — no inputs needed.

```
# Typical Friday (sprint end)
/run-weekly        ← energy, recognition, motivation, reflect, defect triage
/run-biweekly      ← team health, team patterns

# Typical Monday
/run-daily         ← morning focus, standup intel, meeting debrief (also run EOD)

# First Monday of month
/run-monthly       ← collab map, psych safety
```

---

## Recommended Daily Sequence

```
START OF DAY
  /run-daily                     →  runs morning focus + standup intel in one go

PEOPLE block (Mondays)
  /people:ai-energy-check        →  who to prioritize in 1:1s this week
  /people:ai-1on1-prep           →  per-IC prep brief 10 min before each 1:1

ON DEMAND
  /people:ai-perf-evaluation     →  performance review evidence (review cycle)
  /people:ai-promo-readiness     →  promotion case preparation

END OF DAY
  /process:ai-meeting-debrief    →  decisions and actions from today's meetings
```

**The rule:** if your day has more than two hours of unplanned Technology work, check whether People or Process gaps are the root cause. Most technology fires are downstream of a process or people problem that went unaddressed.

---

## Skill Reference

### Process Skills

---

#### `/process:ai-morning-focus` — Agentic Daily Focus Agent
**Trigger:** Daily before standup

Fetches your calendar, reads last 24hrs of key Slack channels, queries open Jira tickets with recent activity, and synthesizes a structured focus brief: where to invest today, what to delegate, key risks, meeting prep.

**Before (manual):** Paste your calendar + priorities + context into AI chat every morning
**After (agentic):** Structured brief ready before standup with zero input from you

| MCP Tool | Purpose |
|---|---|
| `mcp__outlook__outlook_list_events` | Fetch today's calendar |
| `mcp__slack__slack_conversation_history` | Read last 24hrs of key channels |
| `mcp__atlassian__searchJiraIssuesUsingJql` | Query open tickets with recent activity |
| `mcp__slack__slack_post` | Deliver the brief as a DM to yourself |

---

#### `/process:ai-standup-intel` — Blockers & Drift Detection Agent
**Trigger:** Daily, 30 minutes after standup window closes

Reads all standup messages, detects implicit blockers (vague language, same task 3+ days running, "couldn't run X" patterns), cross-references Jira tickets marked In Progress with no activity in 3+ days, and posts a manager-level synthesis with named drift risks and suggested interventions.

**Before (manual):** Count participation manually; real blockers stay hidden
**After (agentic):** Named drift risks and intervention suggestions in your DM

| MCP Tool | Purpose |
|---|---|
| `mcp__slack__slack_conversation_history` | Read standup channel messages |
| `mcp__slack__slack_resolve_user_id` | Map handles to names |
| `mcp__atlassian__searchJiraIssuesUsingJql` | Check ticket last-activity timestamps |
| `mcp__slack__slack_post` | DM the synthesis to you |

---

#### `/process:ai-meeting-debrief` — EOD Auto-Action Extractor
**Trigger:** After key meetings, or scheduled EOD

Scans your calendar for meetings that completed today, reads linked Confluence/SharePoint notes and Slack threads active during the meeting window, and auto-drafts: decisions made, actions with owners, risks raised, follow-ups needed.

**Before (manual):** Paste raw meeting notes — a step you skip because you're in the next meeting
**After (agentic):** Draft debrief ready for 2-minute review every evening

| MCP Tool | Purpose |
|---|---|
| `mcp__outlook__outlook_list_events` | Fetch today's completed meetings |
| `mcp__slack__slack_search` | Find Slack threads active during each meeting window |
| `mcp__sharepoint__sharepoint_read_document` | Read linked meeting notes docs |
| `mcp__slack__slack_post` | Post draft debrief to you |

---

#### `/process:ai-team-patterns` — Pattern Synthesis Agent
**Trigger:** Weekly (Friday) or after your 1:1 block

Reads standup history across all ICs for the past 2 weeks and identifies cross-cutting patterns: silos, overloaded individuals, recurring blockers appearing in multiple people's updates, morale language trends. Surfaces org-level insight that no single 1:1 would reveal.

| MCP Tool | Purpose |
|---|---|
| `mcp__slack__slack_conversation_history` | Read standup channel history (2 weeks) |
| `mcp__slack__slack_resolve_user_id` | Map messages to team members |
| `mcp__atlassian__searchJiraIssuesUsingJql` | Correlate patterns with ticket ownership |
| `mcp__slack__slack_post` | DM synthesis to you |

---

#### `/process:ai-weekly-reflect` — EM Health Score Agent
**Trigger:** Friday

Auto-synthesizes the week from standup participation trends, Slack message tone, 1:1 signals, and Jira velocity delta. Scores team health across morale signals, execution drift, hidden blockers, and retention risk. Generates a data-grounded weekly reflection with one leadership gap and one adjustment for next week — opinionated, no hedging.

| MCP Tool | Purpose |
|---|---|
| `mcp__slack__slack_conversation_history` | Read standup + key channels for the week |
| `mcp__atlassian__searchJiraIssuesUsingJql` | Sprint velocity, ticket movement, carryover |
| `mcp__outlook__outlook_list_events` | Count meeting load vs. maker time |
| `mcp__slack__slack_post` | Deliver health score report to you |

---

### People Skills

---

#### `/people:ai-1on1-prep` — Relationship Memory Agent
**Trigger:** Before each 1:1

Reads your DM thread with the IC (last 2–3 weeks), pulls their standup updates, fetches their Jira tickets (what shipped, what stalled), and generates: 3 coaching questions, 1 avoided topic to revisit, 1 risk signal to watch, any recognition due.

**Before (manual):** Paste last 1:1 notes manually before each meeting
**After (agentic):** Full prep brief in your DM before the meeting starts

| MCP Tool | Purpose |
|---|---|
| `mcp__outlook__outlook_list_events` | Identify upcoming 1:1s and attendees |
| `mcp__slack__slack_list_ims` | Find DM thread with the IC |
| `mcp__slack__slack_conversation_history` | Read recent DM and standup history |
| `mcp__atlassian__searchJiraIssuesUsingJql` | Fetch IC's tickets and recent activity |
| `mcp__slack__slack_post` | Deliver prep brief to you |

---

#### `/people:ai-energy-check` — Individual Energy & Thriving Monitor
**Trigger:** Monday morning, or on demand before a 1:1

Scores each IC across four energy signals — **output** (shipping vs. baseline), **initiative** (volunteering vs. waiting), **social** (engaging teammates vs. standup-only), and **language** (specific/forward-looking vs. vague/past-tense) — and maps the team into a Thriving / Cruising / Coasting / At Risk quadrant.

Different energy states need different manager responses. A "Coasting" engineer needs curiosity, not pressure. An "At Risk" engineer may need a direct conversation, not another goal-setting session.

| MCP Tool | Purpose |
|---|---|
| `mcp__slack__slack_conversation_history` | Read standup + channel activity per person |
| `mcp__slack__slack_resolve_user_id` | Attribute all signals to individuals |
| `mcp__atlassian__searchJiraIssuesUsingJql` | Output velocity per person vs. baseline |
| `mcp__slack__slack_post` | Deliver energy map to you |

---

#### `/people:ai-team-health` — Burnout Risk & Sustainable Pace Monitor
**Trigger:** Bi-weekly (alternating Fridays)

Measures meeting load per person, scans Slack for after-hours message activity, checks Jira for ticket-load imbalances, and cross-references GitLab for sustained high commit volume. Delivers a health dashboard — green/amber/red per person — before burnout becomes a team incident.

**Why it matters:** Burnout is invisible in standups. Engineers performing at 110% look great until they don't.

| MCP Tool | Purpose |
|---|---|
| `mcp__outlook__outlook_get_schedule` | Pull per-person calendar load |
| `mcp__slack__slack_conversation_history` | Detect after-hours Slack activity timestamps |
| `mcp__atlassian__searchJiraIssuesUsingJql` | Ticket load per person, sprint assignments |
| `mcp__slack__slack_post` | Deliver health dashboard to you |

![Team Health Dashboard — sample output](docs/screenshots/team-health-screenshot.png)

---

#### `/people:ai-motivation-scan` — Weekly Engagement Drift Detector
**Trigger:** Monday morning, before your week starts

Reads standup updates and Slack activity for each IC across the past week, scores language energy (specificity, initiative phrases vs. low-engagement markers), and compares against each person's own 4-week baseline — flags deviation, not just low absolute score.

**Why it matters:** Motivation drops 2–4 weeks before a resignation or a performance conversation. This catches the signal while there's still time to act.

| MCP Tool | Purpose |
|---|---|
| `mcp__slack__slack_conversation_history` | Read standup updates by individual |
| `mcp__slack__slack_resolve_user_id` | Map handles to names |
| `mcp__slack__slack_user_presence` | Detect unusual absence or disengagement |
| `mcp__slack__slack_post` | Deliver private scan to you |

---

#### `/people:ai-recognition-nudge` — Unacknowledged Wins Surfacer
**Trigger:** Every Friday before EOD

Scans the week's standup and Slack for shipped work, resolved blockers, and cross-team help. Identifies wins never acknowledged publicly. Drafts 2–3 specific, evidence-based recognition messages — ready to post or personalize in 30 seconds. Flags who has gone 2+ weeks without any public recognition.

**Why it matters:** Engineers leave managers, not companies. The most common reason is feeling invisible.

**Sample output:**
```
→ @alice: closed ENG-2847 (P1 escalation, 3-day investigation) — no public ack
  Draft: "Big shoutout to @alice for closing ENG-2847 this week. That was a gnarly
  investigation and the customer impact would have been significant. Well done."

→ @bob: unblocked @charlie on the pipeline issue Tuesday — no visibility beyond DM
  Draft: "Thanks @bob for jumping in to help @charlie on the pipeline issue Tuesday
  — that kind of immediate support is exactly what makes this team work."
```

| MCP Tool | Purpose |
|---|---|
| `mcp__slack__slack_conversation_history` | Read standup and key channels for wins |
| `mcp__slack__slack_search` | Find positive feedback and cross-team help moments |
| `mcp__atlassian__searchJiraIssuesUsingJql` | Identify closed high-value tickets |
| `mcp__slack__slack_post` | Deliver recognition drafts to you |

![Recognition Nudge — sample output](docs/screenshots/recognition-nudge-screenshot.png)

---

#### `/people:ai-collab-map` — Team Collaboration & Silo Detector
**Trigger:** Monthly (first Monday of the month)

Maps @-mention, DM, and Jira co-assignment patterns across the team. Identifies silos, over-reliance (single points of contact), and cross-functional gaps. Delivers a collaboration map with 2–3 specific actions to improve connectivity.

**Why it matters:** Silos don't announce themselves. They accumulate quietly and surface as knowledge bus factors when someone leaves.

| MCP Tool | Purpose |
|---|---|
| `mcp__slack__slack_conversation_history` | Read @-mention and thread patterns |
| `mcp__slack__slack_list_mpims` | Find group DM clusters |
| `mcp__atlassian__searchJiraIssuesUsingJql` | Co-assignment and comment patterns |
| `mcp__slack__slack_post` | Deliver collaboration map to you |

---

#### `/people:ai-psych-safety` — Voice & Participation Health Monitor
**Trigger:** Monthly

Measures participation distribution in standup and team discussions, detects topic avoidance patterns (issues raised once then never followed up), and flags meeting dynamics risk. Delivers a safety signal with named gaps and 2–3 specific actions.

**Why it matters:** Psychological safety is the number-one predictor of high-performing teams (Google Project Aristotle). You can't feel it from inside the room — you need the data to see it clearly.

| MCP Tool | Purpose |
|---|---|
| `mcp__slack__slack_conversation_history` | Read standup and channel participation patterns |
| `mcp__slack__slack_resolve_user_id` | Attribute participation to individuals |
| `mcp__slack__slack_channel_info` | Get membership count for participation rate calculation |
| `mcp__outlook__outlook_list_events` | Identify who is and isn't in key decision meetings |
| `mcp__slack__slack_post` | Deliver safety signal to you privately |

---

#### `/people:ai-promo-readiness` — Evidence Gathering Agent
**Trigger:** On demand (when preparing a promotion case)

Queries Jira for the engineer's ticket history (scope, complexity, ownership, cross-team impact), scans Slack for cross-functional collaboration and technical leadership signals, maps evidence to your engineering level rubric, and identifies gaps with suggested development actions.

**Before (manual):** Manually compile evidence from memory and scattered notes
**After (agentic):** Structured evidence brief with rubric mapping — ready to drop into the promo doc

| MCP Tool | Purpose |
|---|---|
| `mcp__atlassian__searchJiraIssuesUsingJql` | Ticket history, ownership, cross-team work |
| `mcp__slack__slack_search` | Find collaboration and leadership signals by user |
| `mcp__slack__slack_conversation_history` | Read relevant threads for context |
| `mcp__sharepoint__sharepoint_read_document` | Read engineering level rubric doc (if on SharePoint) |

---

#### `/people:ai-perf-evaluation` — Performance Evaluation Evidence Gatherer
**Trigger:** On demand during a review cycle

Gathers concrete evidence across Jira, Slack, and GitLab, evaluates against your engineering rubric, and produces a structured evaluation brief with per-dimension assessments (Strong / Meets / Development Area / Insufficient Evidence) and a recommended rating.

| MCP Tool | Purpose |
|---|---|
| `mcp__atlassian__searchJiraIssuesUsingJql` | Ticket history for the review period |
| `mcp__slack__slack_search` | Behavioral evidence — helping, cross-team work, feedback received |
| `mcp__sharepoint__sharepoint_read_document` | Read engineering level rubric (if on SharePoint) |
| `mcp__atlassian__getConfluencePage` | Read rubric from Confluence |

---

### Technology Skills

---

#### `/technology:ai-defect-triage` — Jira-Native Clustering Agent
**Trigger:** Daily before your triage block, or on demand

Queries Jira for your team's open P1/P2 bugs and tickets with no assignee movement in 3+ days, cross-references standup updates to find tickets "In Progress" with no standup mentions, clusters by root cause area, flags ownership gaps, and delivers a pre-populated triage agenda.

**Before (manual):** Export Jira CSV, paste into a triage prompt
**After (agentic):** Triage agenda ready each morning

| MCP Tool | Purpose |
|---|---|
| `mcp__atlassian__searchJiraIssuesUsingJql` | Query P1/P2 tickets, filter by last activity |
| `mcp__slack__slack_conversation_history` | Cross-ref standup channel for ticket mentions |
| `mcp__slack__slack_post` | Deliver triage agenda to you |

---

## Setup

### Step 1 — MCP Connections

Before skills can run, connect and authenticate the required MCP servers:

| MCP Server | Skills that depend on it | How to connect |
|---|---|---|
| **Slack** (`mcp__slack__*`) | All skills | `ghost mcp all` — verify with `ghost doctor mcp` |
| **Atlassian / Jira** (`mcp__atlassian__*`) | All skills | `mcp__atlassian__authenticate` — needs Jira base URL and API token |
| **Outlook / Calendar** (`mcp__outlook__*`) | Morning Focus, 1:1 Prep, Meeting Debrief, Weekly Reflect, Team Health | `mcp__outlook__outlook_authenticate` — needs Microsoft 365 OAuth |
| **SharePoint** (`mcp__sharepoint__*`) | Meeting Debrief, Promo Readiness, Perf Evaluation | `mcp__sharepoint__sharepoint_authenticate` — same M365 OAuth session |

**Verify all servers are healthy:**
```
ghost doctor mcp
```

After any authentication change, restart your IDE or Claude Code session for MCP config to take effect.

---

### Step 2 — Configure `CLAUDE.md`

Create a `CLAUDE.md` file at the root of this directory. It is automatically loaded into every Claude Code session and every skill run — you never need to re-enter team configuration.

**Minimum required content:**

```markdown
## Team Members

| Name | Slack Handle | Jira Email |
|---|---|---|
| Alice Smith | @asmith | asmith@yourcompany.com |
| Bob Jones | @bjones | bjones@yourcompany.com |

**Manager:** Your Name — Slack: @yourhandle — Jira: you@yourcompany.com

## Slack Workspace

**Workspace:** `yourworkspace`

**Channels:**

| Channel | Purpose |
|---|---|
| `team-daily-standup` | Primary standup channel |
| `team-engineering` | General engineering discussion |

## Jira Configuration

**Cloud ID:** `your-cloud-id`
**Project Key:** ENG
**Sprint ID:** 12345 (update when sprint rolls over)

**JQL — active sprint (this team):**
`project = ENG AND sprint = 12345 AND assignee in (asmith, bjones)`
```

**What to configure:**

| Information | Where used | Notes |
|---|---|---|
| Team members (name, Slack handle, Jira username) | All skills | Used to filter Jira and attribute Slack messages |
| Standup channel name | All skills | The channel where daily standups are posted |
| Additional team channels | Morning Focus, Defect Triage, Team Health | Feature channels, incident channels |
| Jira Cloud ID | All Jira queries | Find in your Atlassian admin settings |
| Jira project key(s) | All Jira queries | e.g. `ENG`, `PLATFORM` |
| Sprint ID (current) | All sprint-scoped JQL | Update each sprint rollover |
| Recognition channel | Recognition Nudge | Where public shoutouts are posted |
| Local timezone per IC | Team Health, After-hours detection | Needed for distributed teams |
| Engineering level rubric URL | Promo Readiness, Perf Evaluation | SharePoint or Confluence URL |
| Partner team Slack channels | Collab Map | Where cross-team collaboration should be visible |

**To update an existing `CLAUDE.md`:**
- **New team member**: add a row to the Team Members table and update the JQL assignee lists
- **Sprint rollover**: update the sprint ID in the JQL patterns and the Board table
- **New Slack channel**: add a row to the Channels table
- **Recognition channel**: add it to the Channels table so `/people:ai-recognition-nudge` can track recognition gaps

---

## File Structure

```
engineering-management/
├── CLAUDE.md                     # Team config — auto-loaded into every skill
├── README.md                     # This file
└── .claude/
    └── commands/
        ├── run-daily.md          # Aggregate: Morning Focus + Standup Intel + Meeting Debrief
        ├── run-weekly.md         # Aggregate: Energy Check + Recognition + Motivation + Reflect + Defect Triage
        ├── run-biweekly.md       # Aggregate: Team Health + Team Patterns
        ├── run-monthly.md        # Aggregate: Collab Map + Psych Safety
        ├── people/
        │   ├── ai-1on1-prep.md
        │   ├── ai-collab-map.md
        │   ├── ai-energy-check.md
        │   ├── ai-motivation-scan.md
        │   ├── ai-perf-evaluation.md
        │   ├── ai-promo-readiness.md
        │   ├── ai-psych-safety.md
        │   ├── ai-recognition-nudge.md
        │   └── ai-team-health.md
        ├── process/
        │   ├── ai-meeting-debrief.md
        │   ├── ai-morning-focus.md
        │   ├── ai-standup-intel.md
        │   ├── ai-team-patterns.md
        │   └── ai-weekly-reflect.md
        └── technology/
            └── ai-defect-triage.md
```

---

## Skill Summary Table

| Skill | Group | Frequency | Primary Signal |
|---|---|---|---|
| `/process:ai-morning-focus` | Process | Daily | Calendar + Slack + Jira |
| `/process:ai-standup-intel` | Process | Daily | Standup channel + Jira |
| `/process:ai-meeting-debrief` | Process | Daily (post-meeting) | Calendar + Slack + SharePoint |
| `/process:ai-team-patterns` | Process | Weekly (Friday) | Standup cross-IC synthesis |
| `/process:ai-weekly-reflect` | Process | Weekly (Friday) | Standup + Jira + Calendar |
| `/people:ai-energy-check` | People | Weekly (Monday) | Standup + Jira + Slack |
| `/people:ai-1on1-prep` | People | Weekly (per 1:1) | DM history + standup + Jira |
| `/people:ai-recognition-nudge` | People | Weekly (Friday) | Standup wins + Jira closed |
| `/people:ai-motivation-scan` | People | Bi-weekly | Standup language + Slack |
| `/people:ai-team-health` | People | Bi-weekly | Calendar + after-hours Slack + Jira |
| `/people:ai-collab-map` | People | Monthly | Slack @-mentions + Jira co-assignment |
| `/people:ai-psych-safety` | People | Monthly | Participation rates + topic recurrence |
| `/people:ai-promo-readiness` | People | On demand | Jira + GitLab + Slack |
| `/people:ai-perf-evaluation` | People | On demand (review cycle) | Jira + Slack + rubric |
| `/technology:ai-defect-triage` | Technology | Weekly (Mon/Wed) | Jira P1/P2 + standup |

---

## Automated Scheduling via macOS Cron

`ghost webhook` does not exist in Ghost CLI v1.110.6. The correct automation approach is macOS `cron` calling `claude -p` directly. The `-p` flag runs Claude Code non-interactively — skills execute, MCP tools fire, and results are DM'd to you in Slack via the `mcp__slack__slack_post` step already built into every skill. No IDE needs to be open.

### How it works

```
macOS cron fires on schedule
        ↓
claude -p "/run-daily" runs in your project directory
        ↓
CLAUDE.md loaded, MCP tools execute (Slack + Jira + Outlook)
        ↓
Results DM'd to @ktadikonda in Slack (channel D090NTBCPV0)
HTML report saved to .claude/commands/
```

### Setup (one-time)

**Step 1 — Test the command manually first:**
```bash
cd /Users/ktadikon/projects/claude-code/engineering-management
claude -p "/run-daily"
```
Confirm results arrive in your Slack DM before scheduling.

**Step 2 — Open your crontab:**
```bash
crontab -e
```

**Step 3 — Add the schedule lines:**

All times are UTC. IST = UTC+5:30, PST = UTC-7.

```cron
# EM Skills — automated briefings
# Daily brief: weekdays 8:45 AM IST (3:15 AM UTC)
15 3 * * 1-5 cd /Users/ktadikon/projects/claude-code/engineering-management && claude -p "/run-daily" >> /tmp/em-daily.log 2>&1

# Weekly report: every Friday 4:30 PM IST (11:00 AM UTC)
0 11 * * 5 cd /Users/ktadikon/projects/claude-code/engineering-management && claude -p "/run-weekly" >> /tmp/em-weekly.log 2>&1

# Sprint health: alternating Fridays 5:00 PM IST (11:30 AM UTC)
# Run manually for now — toggle by uncommenting on sprint-end weeks
# 30 11 * * 5 cd /Users/ktadikon/projects/claude-code/engineering-management && claude -p "/run-biweekly" >> /tmp/em-sprint.log 2>&1

# Monthly: first Monday of month 9:00 AM IST (3:30 AM UTC)
30 3 * * 1 [ "$(date +\%d)" -le 7 ] && cd /Users/ktadikon/projects/claude-code/engineering-management && claude -p "/run-monthly" >> /tmp/em-monthly.log 2>&1
```

**Step 4 — Save and verify:**
```bash
crontab -l    # confirm lines are saved
```

**Step 5 — Check logs if a run doesn't deliver:**
```bash
tail -50 /tmp/em-daily.log
tail -50 /tmp/em-weekly.log
```

### Running on-demand from Terminal

Any skill can be triggered at any time without opening the IDE:

```bash
cd /Users/ktadikon/projects/claude-code/engineering-management

claude -p "/run-daily"                      # full morning brief
claude -p "/run-weekly"                     # full Friday report
claude -p "/run-biweekly"                   # sprint health
claude -p "/run-monthly"                    # monthly culture
claude -p "/people:ai-team-health"          # team health only
claude -p "/people:ai-recognition-nudge"    # recognition nudge
claude -p "/technology:ai-defect-triage"    # defect triage
claude -p "/people:ai-energy-check"         # energy check
```

### Complete command reference

| Command | Runs | Best time |
|---|---|---|
| `claude -p "/run-daily"` | Morning Focus + Standup Intel + Meeting Debrief | Every weekday morning |
| `claude -p "/run-weekly"` | Energy + Recognition + Motivation + Reflect + Triage | Every Friday |
| `claude -p "/run-biweekly"` | Team Health + Team Patterns | Sprint-end Fridays |
| `claude -p "/run-monthly"` | Collab Map + Psych Safety | First Monday of month |
| `claude -p "/people:ai-team-health"` | Health dashboard only | Spot check anytime |
| `claude -p "/people:ai-recognition-nudge"` | Recognition nudge only | Fridays EOD |
| `claude -p "/technology:ai-defect-triage"` | Defect triage only | Mon/Wed before triage call |
| `claude -p "/people:ai-energy-check"` | Energy check only | Monday mornings |

---

## Known Limitations

- **Jira sprint rollover**: when a sprint ends, update the sprint ID in `CLAUDE.md` — the JQL patterns return empty results otherwise. Use `sprint in openSprints()` as a fallback.
- **Calendar data cross-domain**: Outlook calendar access requires the same Active Directory domain as the authenticated user. If your team is on a different M365 domain than you, the meeting load dimension in `/people:ai-team-health` will be unavailable.
- **Slack private channel search**: private channels are accessible by ID via `slack_conversation_history`; the `slack_search` tool may not index them. Add private channel IDs to `CLAUDE.md` where possible.
- **GitLab intensity**: GitLab commit/MR data requires a GitLab MCP connection. Use `/gitlab-skills:mr-deep-review` separately and merge those findings into health and performance outputs.
- **Slack handle inference**: if Slack handles don't match Jira usernames, map them explicitly in `CLAUDE.md`. Mismatches cause skills to miss data for those individuals.
