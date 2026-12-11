# Business Automation Commander

![Business processes flowing into an automation with a human decision point](assets/automation-illustration.png)

**From a business process to an automation you can understand, build, and operate.**

An open skill and plugin by Neelakanta Labs for businesses improving their own operations and agencies delivering automation for clients.

## How it works

```mermaid
flowchart LR
 A[Understand the process] --> B[Design the workflow]
 B --> C[Build and verify]
 C --> D[Operate and hand over]
 B --> H[Human decisions]
 H --> C
```

Describe the process and its goal. The skill helps identify triggers, exceptions, people, tools, and measurements; compare implementation options; build with tools available in your environment; and prepare practical operating instructions.

### Try a prompt

> Customers send booking enquiries by WhatsApp and we copy details into a spreadsheet. Map the process and recommend an automation with human review before confirming bookings.

> We are an agency. Help us design and hand over a lead-triage workflow for a client, including test cases and access boundaries.

## Install as a skill

Copy `skills/business-automation-commander` to your agent's skills directory. For Codex this can be `.agents/skills/` in your project; for Claude Code it can be `.claude/skills/`. Start a new session and ask the agent to use the skill. Paths and installation features may change; consult your agent's documentation.

The root `plugin.json` also packages the same skill as an Agent Plugins format plugin. Plugin installation depends on your host's supported marketplace or upload flow.

## What it does and does not do

The skill is a set of instructions, not a hosted automation platform. Live actions require a compatible agent, integrations, credentials, permissions, and appropriate testing. It does not guarantee savings, security, or production readiness. Review recommendations and verify integrations for your environment.

## License

MIT. See [LICENSE](LICENSE).
