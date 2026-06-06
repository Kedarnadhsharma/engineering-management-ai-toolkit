# EM Skills — Team Configuration

This file is automatically loaded into every Claude Code session and every skill run from this directory.
All skills should read this config first and use these values instead of asking the user.

---

## Team Members

Source: ITSI Board 999, Sprint 72095. Only these 19 people are treated as team members by all skills.

| Name | Slack Handle | Jira Email |
|---|---|---|
| Abdul Ahad Siddiqui | @abdulahads | abdulahads@splunk.com |
| Ankit Khowal | @akhowal | akhowal@splunk.com |
| Aravind Reddy Parapatakam | @aparapatakam | aparapatakam@splunk.com |
| Bhanu Veepuri | @bveepuri | bveepuri@splunk.com |
| Bhargav Anand Illinda | @billinda | billinda@splunk.com |
| Harkirat Singh Randhawa | @hrandhawa | hrandhawa@splunk.com |
| Lokakit Bhattacharya | @lokakitb | lokakitb@splunk.com |
| Meghana Kakarla | @mekakarl | mekakarl@splunk.com |
| Nirav Chotaliya | @nchotaliya | nchotaliya@splunk.com |
| Parth Jain | @partjain | partjain@splunk.com |
| Prabhat Pal | @ppal | ppal@splunk.com |
| Rudra Dupam | @rdupam | rdupam@splunk.com |
| Srikanth Enuguru | @senuguru | senuguru@splunk.com |
| SriVikas Nallamilli | @snallamilli | snallamilli@splunk.com |
| Kartik Kumar | @kartikk | kartikk@splunk.com |
| Sudheer Tupakula | @stupakula | stupakula@splunk.com |
| Saheb Ali | @saheba | saheba@splunk.com |
| Harsha Muddapu | @smuddapu | smuddapu@splunk.com |
| Sai Charan | @skatikala | skatikala@splunk.com |

> **Note:** Slack handles for the 7 India-based members above are inferred from their Jira email prefix — confirm and correct if different.

**Manager:** Kedarnadh Tadikonda — Slack: @ktadikonda — Jira: ktadikonda@splunk.com

---

## Slack Workspace

**Workspace:** `splunk` (splunk.enterprise.slack.com)

**Channels to use for all skills:**

| Channel | Purpose | Skills that use it |
|---|---|---|
| `itsi-service-insights-engg` | Primary team engineering channel — standup updates, general team discussion | All skills (standup intel, team patterns, pulse, 1:1 prep) |
| `itsi-service-insights` | Public-facing alias / mirror of the team channel | Standup intel, team patterns |
| `diamond-recurring-maintenance-windows-phase2` | Maintenance window feature work — MW create/edit modal, multi-day MW | Defect triage, morning focus, meeting debrief |
| `itsi-service-kpi-tagging` | KPI tagging feature work | Defect triage, morning focus |
| `itsi-rbac-ea-scopesi-ai-engg-teamsi-teams-rbac-engg-internal` | RBAC / EA scoping / AI engineering internal | Defect triage, incident triage |
| `itsi-kvservice-certification` | KV Service certification work | Defect triage, pipeline ops |
| `itsi-service-collection-split` | Service collection split feature | Defect triage, morning focus |
| `si-ai-engg-team` | SI AI engineering team discussions | Defect triage, team patterns |
| `si-ai-team` | SI AI team — broader AI team channel | Team patterns, standup intel |
| `aiops-ci-cd` | AIOps CI/CD pipeline and build discussions | Pipeline ops, defect triage |
| `o11y-itsi-eng-internal` | O11y ITSI engineering internal | Defect triage, incident triage |
| `o11y-vs-aiops-itsi-ea` | O11y vs AIOps ITSI EA cross-team | Defect triage, team patterns |
| `si-teams-rbac-engg-internal` | SI Teams RBAC engineering internal | Defect triage, incident triage |
| `itsi-quality-collaboration` | ITSI quality and test collaboration | Defect triage, morning focus |
| `itsi-basics-india` | ITSI India team basics and coordination | Standup intel, team patterns |
| `tmp-aimodel-itsi-services-discovery` | AI model ITSI services discovery (temp channel) | Morning focus, defect triage |

**Standup channel (primary):** `itsi-service-insights-engg`
**Key channels for morning focus and overnight scan:** all channels listed above.

---

## Jira Configuration

**Cloud ID:** `db16805d-eccf-473e-abd4-5c291f63e55d`
**Jira Site:** `splunk.atlassian.net`

**Project Keys:**

| Project Key | Description |
|---|---|
| ITSI | Primary team project |

**Board:**

| Name | Board ID | Sprint ID | URL |
|---|---|---|---|
| ITSI Team Board | 999 | 72095 (current) | https://splunk.atlassian.net/jira/software/c/projects/ITSI/boards/999?sprints=72095 |

**JQL patterns to use for all skills:**

- Active sprint tickets (this team only): `project = ITSI AND sprint = 72095 AND assignee in (abdulahads, akhowal, aparapatakam, bveepuri, billinda, hrandhawa, lokakitb, mekakarl, nchotaliya, partjain, ppal, rdupam, senuguru, snallamilli, kartikk, stupakula, saheba, smuddapu, skatikala)`
- Open bugs: `project = ITSI AND sprint = 72095 AND issuetype = Bug AND status not in (Done, Closed, Resolved) AND assignee in (abdulahads, akhowal, aparapatakam, bveepuri, billinda, hrandhawa, lokakitb, mekakarl, nchotaliya, partjain, ppal, rdupam, senuguru, snallamilli, kartikk, stupakula, saheba, smuddapu, skatikala)`
- Stale in-progress: `project = ITSI AND sprint = 72095 AND status = "In Progress" AND updated <= -3d AND assignee in (abdulahads, akhowal, aparapatakam, bveepuri, billinda, hrandhawa, lokakitb, mekakarl, nchotaliya, partjain, ppal, rdupam, senuguru, snallamilli, kartikk, stupakula, saheba, smuddapu, skatikala)`

> When sprint rolls over, update the sprint ID (72095) to the new sprint ID.

**Priority field labels in this project:**

| Label | Meaning |
|---|---|
| P1-Critical | Highest severity |
| P2-High | High severity |
| P3-Medium | Medium severity |

**Sprint cadence:** 2 weeks
**Sprint start day:** Wednesday

---

## Skill Behavior Defaults

- **Delivery:** Print results in session. DM to @ktadikonda on Slack only when explicitly requested.
- **Lookback window:** 14 days unless a skill specifies otherwise.
- **Standup detection:** Look for updates posted by team members listed above.
- **After-hours threshold:** Messages outside 9 AM–6 PM in the sender's local timezone.
- **Stale ticket threshold:** No Jira update in 3+ days = stale.
- **Overload threshold:** More than 150% of team average open tickets.
