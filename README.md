# Tagmaps AI Platform Plugins

Official plugins and marketplace manifests for connecting AI assistants and coding agents to **Tagmaps** (`https://mcp.tagmaps.io/mcp`) for automated website privacy compliance testing, cookie and third-party tag discovery, prioritized fix plans, and read-only Google Tag Manager (GTM) Controller inspection.

## Hosted MCP Endpoints

| Endpoint | URL | Authentication |
|---|---|---|
| **Remote MCP Server** | `https://mcp.tagmaps.io/mcp` | OAuth 2.1 (Authorization Code + PKCE + Dynamic Client Registration) |
| **Public Knowledge MCP** | `https://mcp.tagmaps.io/mcp/public` | None (product overview, onboarding, and `docs.tagmaps.io` search) |

## Quick Install

### Claude Code
```bash
/plugin marketplace add Tagmaps/plugins
/plugin install tagmaps@tagmaps-plugins
```

### Claude (Web & Desktop)
Connect the official **Tagmaps** Connector and Plugin Bundle from the Claude Directory, or add `https://mcp.tagmaps.io/mcp` as a custom connector and sign in with your Tagmaps account.

### OpenAI Codex (CLI & Desktop)
```bash
codex plugin marketplace add Tagmaps/plugins
codex plugin marketplace list
```

### ChatGPT
Connect **Tagmaps** from the ChatGPT Plugin Directory (or add `https://mcp.tagmaps.io/mcp` as a custom MCP server with OAuth).

### Google Antigravity
Install **Tagmaps** from the Antigravity Marketplace (`tagmaps/`).

### VS Code & Cursor (Hosted Remote MCP)
Add the hosted Streamable HTTP server to your MCP configuration (`.vscode/mcp.json` or `.cursor/mcp.json`):

```json
{
  "servers": {
    "tagmaps": {
      "type": "http",
      "url": "https://mcp.tagmaps.io/mcp"
    }
  }
}
```

For local stdio / API-key usage, install the npm packages:
- MCP Server: [`@tagmaps/mcp`](https://www.npmjs.com/package/@tagmaps/mcp)
- CLI: [`@tagmaps/cli`](https://www.npmjs.com/package/@tagmaps/cli)

## Repository Structure

| Path | Target Platforms |
|---|---|
| `tagmaps/` | **Claude** (Chat, Cowork, Claude Code Plugin Bundle) and **Google Antigravity** (`plugin.json`, `mcp_config.json`, `.claude-plugin/plugin.json`, `.mcp.json`, `rules/AGENTS.md`, `skills/`, `assets/logo.svg`) |
| `chatgpt/` | **ChatGPT & OpenAI Codex** (Agent Plugins 1.0.0 bundle: `plugin.json`, `mcp.json`, `skills/tagmaps-mcp/`, `assets/*.svg`) |
| `.claude-plugin/marketplace.json` | Claude Code Marketplace catalog (`./tagmaps`) |
| `.agents/plugins/marketplace.json` | OpenAI Codex / Agent Plugins repository marketplace catalog (`./chatgpt`) |

## What You Can Do With Tagmaps

- **Inspect your workspace & credits:** Check connected workspace identity, credit balance, held credits, and concurrent scan budget.
- **Audit websites & Test Plans:** List monitored websites, create or update Privacy and Discovery Test Plans, and explore GDPR, CCPA/CPRA, and ePrivacy Test Definitions.
- **Estimate before scanning:** Preview exact credit costs (`tagmaps_estimate_run`) before launching a real headless browser scan (`tagmaps_start_run`).
- **Analyze verdicts & fix plans:** Review latest Execution Status and Privacy Verdicts (`pass`, `warning`, `fail`, `needs_review`), failing findings, prioritized remediation steps, and cookie, tag, and technology inventories.
- **Inspect GTM Controller (read-only):** View connected Google Tag Manager containers, pre-publish gate runs, and publish audit logs.

## Security & Privacy

- All authenticated tools are strictly scoped to your OAuth-authorized Tagmaps workspace.
- Starting a scan reserves workspace credits and prompts for confirmation.
- Destructive deletions (`tagmaps_delete_website`, `tagmaps_delete_test_plan`) require an exact identifier and explicit user confirmation.
- Automated verdicts evaluate browser-observable behavior under your configured Test Plans and are not formal legal advice.

## Links & Support

- **Documentation:** https://docs.tagmaps.io/api-and-cli/mcp/
- **Website:** https://www.tagmaps.io
- **Privacy Policy:** https://www.tagmaps.io/privacy
- **Terms of Service:** https://www.tagmaps.io/tos
- **Support:** https://www.tagmaps.io/contact

## License

Licensed under the [Apache License 2.0](./LICENSE).
