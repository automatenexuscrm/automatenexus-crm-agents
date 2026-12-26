# AutomateNexus CRM agents for Claude Code

Ready-made AutomateNexus CRM agents that run in **your own Claude Code, on your own Claude plan**.
They work on your CRM through the AutomateNexus CRM connector, and every change or message they
want to make waits for your approval in the CRM (AI → Approvals).

| Agent | What it does | Changes |
|---|---|---|
| follow-up-chaser | Finds who is waiting on a follow-up and proposes tasks, and if you ask, emails or texts | proposed only |
| daily-brief | Today's tasks, meetings and deals, and what to do first | none |
| stale-deal-review | Finds stalled deals and proposes a next step or a corrected close date | proposed only |
| after-meeting | Turns meeting notes into tasks, a summary note and, if you ask, a recap email | proposed only |
| meeting-prep | One-page prep for your next meetings | none |

## Install
```
/plugin marketplace add automatenexuscrm/automatenexus-crm-agents
/plugin install automatenexus-crm-agents@automatenexus
```
Then ask Claude Code: "set up the AutomateNexus CRM agents". It walks you through signing in (`/mcp`)
and setting the connection to **Propose** in the CRM (AI team → Outside agents). Do that step before
running any agent.

## Who can use it
A paid AutomateNexus CRM plan, as an owner or admin of the workspace, and a Claude plan that includes Claude Code.

## Your Claude sign-in
You sign in to Claude Code yourself, with your own plan. The CRM never sees, stores or uses your Claude
sign-in, and the agents built into the CRM do not run on your Claude plan.

This pack is made by AutomateNexus CRM. It is not made or endorsed by Anthropic.
