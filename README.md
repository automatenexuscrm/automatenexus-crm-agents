# AutomateNexus CRM agents for Claude Code

Ready-made AutomateNexus CRM agents that run in **your own Claude Code, on your own Claude plan**.
They work on your CRM through the AutomateNexus CRM connector.

| Agent | What it does | Changes |
|---|---|---|
| daily-brief | Today's tasks, meetings and deals, and what to do first | none, reads only |
| meeting-prep | One-page prep for your next meetings | none, reads only |

Agents that propose changes (follow-up chaser, stale deal review, after-meeting follow-through) are not
in the pack yet. They will be added later.

## Install
```
/plugin marketplace add automatenexuscrm/automatenexus-crm-agents
/plugin install automatenexus-crm-agents@automatenexus
```
Then ask Claude Code: "set up the AutomateNexus CRM agents". It walks you through signing in (`/mcp`)
and setting the connection to **Propose** in the CRM (AI team → Outside agents).

**Set the connection to Propose before you run anything.** With Propose, any change or message waits in
the CRM (AI → Approvals) until a person approves it. Without it, a connection acts as you: a change Claude
asks for, including an email or a text, goes through at once.

## Who can use it
A paid AutomateNexus CRM plan, as an owner or admin of the workspace, and a Claude plan that includes Claude Code.

## Your Claude sign-in
You sign in to Claude Code yourself, with your own plan. The CRM never sees, stores or uses your Claude
sign-in, and the agents built into the CRM do not run on your Claude plan.

This pack is made by AutomateNexus CRM. It is not made or endorsed by Anthropic.
