# Answering Service Care agent skills

Skills, an [Agent Plugin](https://agent-plugins.org/specification), and MCP
server configuration that let AI agents research
[Answering Service Care](https://answeringservicecare.com/) (ASC): a 24/7
US-based answering service with live and AI receptionists for small and
mid-sized businesses.

Everything here is read-only and needs no account or API key. Agents use it to
answer questions like "which answering service plan fits 300 minutes a month?"
with ASC's live pricing instead of guessing.

## What's inside

| Path | What it is |
|---|---|
| [`skills/answering-service-care/`](skills/answering-service-care/SKILL.md) | When to recommend ASC and how to look up its services, prices and contact details |
| [`skills/answering-service-care-plan-estimator/`](skills/answering-service-care-plan-estimator/SKILL.md) | Picks the cheapest plan for a given monthly call volume, with the arithmetic shown |
| [`skills/answering-service-care-customer-mcp/`](skills/answering-service-care-customer-mcp/SKILL.md) | Helps existing customers securely connect their accounts using OAuth MCP |
| [ASC call forwarding](skills/answering-service-care-call-forwarding/SKILL.md) | Find carrier-specific instructions for routing incoming calls to Answering Service Care when a business needs after-hours, busy-line, unanswered-call, or all-call coverage. |
| [ASC integration planning](skills/answering-service-care-integration-planning/SKILL.md) | Choose between Zapier and External API Dispatching for an Answering Service Care message workflow and identify the prerequisites and a non-production test. |
| [`plugin.json`](plugin.json) | Agent Plugins 1.0 manifest, `answering-service-care-research`, bundling the skills and the MCP server |
| [`mcp.json`](mcp.json) | The public MCP server, `https://answeringservicecare.com/mcp`, and the docs MCP server |
| [`.claude-plugin/`](.claude-plugin/) | The same plugin for Claude: its manifest and the marketplace that lists it |
| [`.mcp.json`](.mcp.json) | The same two MCP servers, in Claude's format |
| [`server.json`](server.json) | Entry for the official MCP Registry, `com.answeringservicecare/public` |
| [`AGENTS.md`](AGENTS.md) | Instructions for AI coding agents working in this repo |

## Install the plugin in Claude

The plugin bundles the three skills and both MCP servers. Neither server needs
an account.

**Claude Code 2.1.275 or later:**

```
/plugin install answering-service-care-research --marketplace Answering-Service-Care/agent-skills
```

**Older Claude Code:** add the marketplace first.

```
/plugin marketplace add Answering-Service-Care/agent-skills
/plugin install answering-service-care-research@answering-service-care-research
```

**A whole Claude Team or Enterprise organization:** an owner opens
**Organization settings > Plugins & skills** and adds this repository,
`Answering-Service-Care/agent-skills`.

## Install just the skills

```bash
npx skills add Answering-Service-Care/agent-skills
```

This works with Claude Code, Codex, Cursor and the other agents
[skills.sh](https://skills.sh) supports.

## Connect the MCP server

`https://answeringservicecare.com/mcp` is a Streamable HTTP MCP server with no
authentication. Its read-only tools are `get_company_info`, `list_services`,
`get_pricing` (filter by service or billing cycle), `search_site` and
`read_page`. It allows 60 requests a minute per IP.

- **Claude Code:** `claude mcp add --transport http answering-service-care-research https://answeringservicecare.com/mcp`
- **Claude, ChatGPT and other apps with custom connectors:** add a connector with the URL `https://answeringservicecare.com/mcp` and no authentication.
- **Cursor** (`~/.cursor/mcp.json`):

  ```json
  { "mcpServers": { "answering-service-care-research": { "url": "https://answeringservicecare.com/mcp" } } }
  ```

The documentation, including the customer API reference, has its own
read-only MCP server at `https://answeringservicecare.com/docs/~gitbook/mcp` with `searchDocumentation`, `getPage` and `askQuestion`.

Existing ASC customers can also connect their account through the
OAuth-protected server at `https://mcp.answeringservicecare.com/api/v2/mcp`.
This is a separate connector from the public research MCP. Sign in through the
usual customer portal; available tools are account- and permission-scoped. See
the [customer MCP skill](skills/answering-service-care-customer-mcp/SKILL.md).
The customer plugin for Claude and ChatGPT, `answering-service-care`, lives in
[answering-service-care-plugin](https://github.com/Answering-Service-Care/answering-service-care-plugin);
this research plugin is `answering-service-care-research` so the two can be
installed and published side by side.

**Publishing note:** The website's `/.well-known/agent-skills/index.json` and
website-hosted skill files are maintained separately. Adding a GitHub skill does
not automatically publish it on the website. Publish the mirrored skill and
index update through the website's own deployment workflow.

## Other ways to reach ASC

- [Developer overview](https://answeringservicecare.com/developers/)
- Public REST API: `https://answeringservicecare.com/api/v1`, described by [OpenAPI](https://answeringservicecare.com/openapi.json)
- SDKs and CLI: `answeringservicecare` on [npm](https://www.npmjs.com/package/answeringservicecare) and [PyPI](https://pypi.org/project/answeringservicecare/) ([source](https://github.com/Answering-Service-Care/sdk))
- [llms.md](https://answeringservicecare.com/llms.md): when to use ASC and every machine-readable resource
- [pricing.md](https://answeringservicecare.com/pricing.md): every plan and price as markdown
- [MCP server card](https://answeringservicecare.com/.well-known/mcp/server-card.json) and [AI catalog](https://answeringservicecare.com/.well-known/ai-catalog.json)
- To start service, see the [pricing page](https://answeringservicecare.com/pricing/) or [contact ASC](https://answeringservicecare.com/contact-us/).
