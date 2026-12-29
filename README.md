# Tagmaps AI Platform Plugins

Find hidden cookies, broken consent banners, and risky tracking tags before regulators or customers do. **Tagmaps** (`https://mcp.tagmaps.io/mcp`) brings real-browser cookie and tracker scanning, GDPR/UK PECR/CCPA consent checks, Google Tag Manager testing, and clear guidance on how to fix compliance issues directly into your AI assistant or coding agent.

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
Install the official plugin directly: [**Connect Tagmaps in ChatGPT**](https://chatgpt.com/plugins/plugin_asdk_app_6b23a7f5f17881919a8c5feea4dfd4d6) (or add `https://mcp.tagmaps.io/mcp` as a custom MCP server with OAuth).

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
| `claude/` | **Claude Directory** hosted remote plugin bundle (`.claude-plugin/plugin.json`, `.mcp.json`, `skills/tagmaps-mcp/`, `README.md`) |
| `tagmaps/` | **Claude Code** and **Google Antigravity** (`plugin.json`, `mcp_config.json`, `.claude-plugin/plugin.json`, `.mcp.json`, `rules/AGENTS.md`, `skills/`, `assets/logo.svg`) |
| `chatgpt/` | **ChatGPT & OpenAI Codex** (Agent Plugins 1.0.0 bundle: `plugin.json`, `mcp.json`, `skills/tagmaps-mcp/`, `assets/*.svg`) |
| `.claude-plugin/marketplace.json` | Claude Code Marketplace catalog (`./tagmaps`) |
| `.agents/plugins/marketplace.json` | OpenAI Codex / Agent Plugins repository marketplace catalog (`./chatgpt`) |

## What You Can Do With Tagmaps

- **Scan for cookies, trackers & consent violations:** Run real headless browser scans to find non-essential cookies fired before consent, reject-all failures, consent withdrawal issues, and Global Privacy Control (GPC) gaps across GDPR, UK PECR, ePrivacy, and CCPA/CPRA.
- **Get prioritized fix plans & inventories:** Review confirmed failing findings separately from warnings, get step-by-step remediation guidance, and export full cookie, tracking tag, and technology inventories.
- **Preview costs before scanning:** Estimate exact credit costs (`tagmaps_estimate_run`) and check workspace concurrency before launching a scan (`tagmaps_start_run`).
- **Audit Google Tag Manager changes (read-only):** Inspect connected GTM containers, pre-publish scan runs, and publish audit logs.
- **Start with zero setup:** Connect `https://mcp.tagmaps.io/mcp` over OAuth 2.1 (including a free 7-day trial inside the sign-in flow) or query `https://mcp.tagmaps.io/mcp/public` for privacy testing docs with no account required.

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
