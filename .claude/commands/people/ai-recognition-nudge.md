# /ai-recognition-nudge — Unacknowledged Wins Surfacer

**Segment:** Team Culture → Recognition
**Trigger:** Every Friday before EOD

## What This Skill Does

Scans the week's standup updates and Slack for shipped work, resolved blockers, and cross-team help. Identifies wins that were never acknowledged publicly. Drafts 2–3 specific, evidence-based recognition messages — ready for you to post or personalize in 30 seconds.

Engineers leave managers, not companies. The most common reason is feeling invisible.

## Instructions

Ask the user for:
- Standup channel name
- Recognition channel name (where public shoutouts are posted, e.g. `#team-wins`)
- List of team members' Slack handles
- Their Slack user ID (for DM delivery)
- Jira project key(s)

### Step 1 — Scan standup and Slack for this week's wins
Use `mcp__slack__slack_conversation_history` on the standup channel for the past 7 days. Identify:
- Completed tickets or shipped features mentioned
- Blockers resolved (especially ones that had been stuck)
- Help given to teammates ("helped @X", "unblocked @Y", "reviewed Z for @name")
- Positive external feedback received (customer mention, cross-team praise)

Use `mcp__slack__slack_search` to search for:
- Messages from external stakeholders thanking a team member
- Messages in cross-team channels where a team member helped
- Incidents resolved with a team member's contribution named

### Step 2 — Check Jira for closed high-value tickets
Use `mcp__atlassian__searchJiraIssuesUsingJql`:
```
project in (<PROJECT_KEYS>) AND status changed to Done during (startOfWeek(), endOfWeek()) ORDER BY priority ASC
```
Focus on P1/P2 resolutions, large story-point completions, and long-running tickets finally closed (created more than 2 weeks ago).

### Step 3 — Check the recognition channel for gaps
Use `mcp__slack__slack_conversation_history` on the recognition channel for the past 14 days. Identify which team members have NOT received public recognition in the past 2 weeks — these are the priority candidates for this week's nudge regardless of win size.

### Step 4 — Identify unacknowledged wins
Cross-reference the wins found in Steps 1 and 2 against the recognition channel history in Step 3. Flag wins that:
- Were significant (P1/P2 closure, complex investigation, cross-team contribution)
- Were never acknowledged publicly in the recognition channel or standup channel

### Step 5 — Draft recognition messages
For the top 2–3 unacknowledged wins, draft specific recognition messages. Each draft should:
- Name the specific achievement (not generic praise)
- Reference the evidence (ticket ID, situation, or impact)
- Be ready to post with minimal editing

### Step 6 — Flag the longest gap
Identify who has gone the longest without any public recognition from the manager. Flag this person separately.

Use `mcp__slack__slack_post` to DM the recognition brief to the manager.

### Step 7 — Save HTML output
Write a clean, self-contained HTML file named `[DD-MM-YYYY].html` (today's date, e.g. `06-06-2026.html`) in the same folder as this skill file (`.claude/commands/people/`). The file should mirror the output format below with minimal styling — system font, white background, one card per unacknowledged win with the draft message in a copyable text block, and a highlighted recognition gap section. No external CSS or JS dependencies.

## Output Format

```
RECOGNITION NUDGE — Week of [DATE]

THIS WEEK'S UNACKNOWLEDGED WINS

→ @[name]: [what they did — specific]
  Evidence: [TICKET-ID / Slack thread / situation]
  Draft: "[Ready-to-post message — specific, warm, not generic]"
  Post to: [#recognition-channel]

→ @[name]: [what they did]
  Evidence: [source]
  Draft: "[Message]"

→ @[name]: [what they did]
  Evidence: [source]
  Draft: "[Message]"

RECOGNITION GAP
• @[name] has not received public recognition in [N] days
  → Even a small win this week: [suggestion based on their recent activity]

ALREADY ACKNOWLEDGED THIS WEEK
• @[name]: recognized on [day] for [brief description] — no action needed
```
