# Tagmaps Plugin

Connect Claude, Claude Code, and Google Antigravity to **Tagmaps** for automated website privacy compliance testing, cookie and third-party tag discovery, prioritized remediation fix plans, and read-only Google Tag Manager (GTM) Controller inspection.

## What This Plugin Includes

- **Hosted Remote MCP Server (`https://mcp.tagmaps.io/mcp`):** Connects over Streamable HTTP with OAuth 2.1 (PKCE + Dynamic Client Registration). Sign in with your Tagmaps account and select your authorized workspace — no manual API key pasting required.
- **`tagmaps-mcp` Skill:** Guides AI assistants through inspecting workspace identity and credit usage, listing monitored websites and Test Plans, explaining GDPR/CCPA/ePrivacy Test Definitions, estimating scan credit costs before launching runs, reading latest verdicts, findings, fix plans, and cookie/tag/technology inventories, and inspecting read-only GTM Controller connections and publish audits.
- **`tagmaps-cli` Skill:** Guides terminal and CI/CD automation using `@tagmaps/cli` (`tagmaps`), including structured `--output json --non-interactive` usage, idempotent run launches, and `tagmaps gate` release policy checks.
- **Agent Safety Rules (`rules/AGENTS.md`):** Enforces credit estimation before starting runs, clear separation of Execution Status from Privacy Verdict, exact-match confirmation for destructive deletions, and strict secret hygiene.

## Capabilities & Guardrails

- **Zero-auth product help:** Product overview, onboarding, and `docs.tagmaps.io` search/reading work without authentication.
- **Tenant-scoped workspace access:** Authenticated tools access only the websites, Test Plans, runs, and GTM connections inside your selected Tagmaps workspace.
- **Safe writes & confirmations:** Starting a run reserves workspace credits and launches a real headless browser scan against the target site; always preview credits with `tagmaps_estimate_run` first. Deleting a website or Test Plan requires an exact identifier and explicit confirmation.
- **Not legal advice:** Automated verdicts reflect browser-observable behavior under your configured Test Plans and are not formal legal opinions.

## Example Prompts

- `"Show my Tagmaps workspace, remaining credits, and monitored websites."`
- `"Summarize the latest privacy verdict, failing findings, and fix plan for example.com."`
- `"List available GDPR Test Definitions and explain what Consent Reject Enforcement checks."`
- `"Estimate how many credits it will cost to run my assigned Test Plan on example.com before starting it."`
- `"List my connected GTM Controller containers and show the latest publish audit logs."`

## Documentation & Support

- **MCP & CLI Documentation:** https://docs.tagmaps.io/api-and-cli/mcp/
- **Homepage:** https://www.tagmaps.io
- **Privacy Policy:** https://www.tagmaps.io/privacy
- **Terms of Service:** https://www.tagmaps.io/tos
- **Support:** https://www.tagmaps.io/contact
