---
name: crm-setup
description: "Connects Claude Code to AutomateNexus CRM for the agent pack and checks it is safe to run: signs in to the crm connector, picks the business, and makes sure the connection is set to Propose so every change waits for approval. Use the first time, when an agent says the connection is not in Propose, or when the sign-in ran out."
---

# Set up the AutomateNexus CRM agents

Walk the person through these steps, one at a time, and check each before going on.

1. **Who can do this.** They need a paid AutomateNexus CRM plan and must be an owner or admin of the workspace. Their Claude plan must include Claude Code.
2. **Sign in.** Run `/mcp`, choose `plugin:automatenexus-crm-agents:crm`, and sign in. A browser page opens on app.automatenexuscrm.com: they sign in to the CRM there, choose the business, and allow. The Claude sign-in itself is never shared with the CRM.
3. **Set the connection to Propose (required).** In the CRM: AI team → Outside agents. Name this Claude Code connection (for example "Claude Code agents") and set its role to **Propose**. With Propose, the agents read on their own, and every change or message waits in AI → Approvals until a person approves it. Without it, a connection acts as the person, and messages would go out at once: do not run the agents until this is done.
   - A connection limited to chosen workspaces cannot propose changes. Use one business per connection.
4. **Check.** Call a read tool (for example list the pipelines) to confirm the business, and tell the person which business the agents will work in.
5. **Try one.** Suggest the daily brief first (it only reads), then the follow-up chaser.

Agents in this pack: `follow-up-chaser`, `daily-brief`, `stale-deal-review`, `after-meeting`, `meeting-prep`. Ask for them by name, for example "use the follow-up chaser for deals quiet for 10 days".
