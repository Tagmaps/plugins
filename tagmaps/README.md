# Tagmaps Plugin

Connect Claude, Claude Code, and Google Antigravity to **Tagmaps** for automated website privacy testing, cookie and technology inventories, prioritized remediation fix plans, and read-only Google Tag Manager (GTM) Controller audits.

## What This Plugin Includes

- **Hosted Remote MCP Server (`https://mcp.tagmaps.io/mcp`):** Connects over Streamable HTTP with OAuth 2.1 (PKCE + Dynamic Client Registration). Sign in with your Tagmaps account and select your authorized workspace — no manual API key pasting required.
- **`tagmaps-mcp` Skill:** Guides AI assistants through inspecting workspace identity and credit usage, listing monitored websites and Test Plans, explaining GDPR/CCPA/ePrivacy Test Definitions, estimating scan credit costs before launching runs, reading latest verdicts, findings, fix plans, and cookie/technology inventories, and inspecting read-only GTM Controller connections and publish audits.
- **`tagmaps-cli` Skill:** Guides terminal and CI/CD automation using `@tagmaps/cli` (`tagmaps`), including structured `--output json --non-interactive` usage, idempotent run launches, and `tagmaps gate` release policy checks.
- **Agent Safety Rules (`rules/AGENTS.md`):** Enforces credit estimation before starting runs, clear separation of Execution Status from Privacy Verdict, exact-match confirmation for destructive deletions, and strict secret hygiene.

## What This Server's Tools Can Do on Your Behalf

- **Zero-auth product help:** Read bundled product overviews, onboarding guides, and `https://docs.tagmaps.io` documentation without authentication (`tagmaps_about`, `tagmaps_get_started`, `tagmaps_search_docs`, `tagmaps_read_doc`).
- **Read workspace data:** Inspect workspace identity and credit balance, list monitored websites and Test Plans, browse GDPR, CCPA/CPRA, and ePrivacy Test Definitions, estimate scan credit cost (`tagmaps_estimate_run`), read privacy verdicts, findings, fix plans, and cookie/technology inventories, and inspect read-only GTM Controller connections, runs, and publish audit logs.
- **Create, modify, and permanently delete workspace configuration:** Add new websites (`tagmaps_add_website`), create new Test Plans (`tagmaps_create_test_plan`), update/overwrite existing Test Plans (`tagmaps_update_test_plan`), assign or unassign Test Plans on websites (`tagmaps_assign_test_plan`, `tagmaps_unassign_test_plan`), and **permanently delete** saved websites (`tagmaps_delete_website`) or non-default Test Plans (`tagmaps_delete_test_plan`). Overwrites, unassignments, and permanent deletions declare `destructiveHint: true` and require explicit user confirmation (permanent deletes also require an exact identifier).
- **Launch live scans that consume credits:** Start asynchronous headless Chromium scans against a target website (`tagmaps_start_run`), which reserves and consumes workspace credits. Always preview credit cost with `tagmaps_estimate_run` and confirm before starting a run.
- **What this plugin cannot do:** It cannot publish, approve, or modify GTM containers, send emails, process payments or change billing/subscription plans, or invite/remove users, change roles, or create/revoke API keys.
- **Scope & legal boundary:** Authenticated access is strictly scoped to your OAuth-authorized Tagmaps workspace. Automated verdicts evaluate browser-observable behavior under your configured Test Plans and are not formal legal advice.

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
