---
name: tagmaps-mcp
description: >-
  Use the Tagmaps MCP server (Hosted Remote MCP at https://mcp.tagmaps.io/mcp
  or local stdio @tagmaps/mcp) to explain Tagmaps, search docs.tagmaps.io,
  inspect workspaces, credits, and concurrent-scan budgets, manage saved
  Websites and Test Plans, inspect Test Definitions (including scan sequences
  and pass/fail criteria), estimate credit costs, start privacy test runs, read
  latest results, rich findings, remediation fix plans, and discovered cookie/
  tag/technology inventories, and inspect Google Tag Manager (GTM) Controller
  status.
---

# Tagmaps MCP (`@tagmaps/mcp` & Hosted Remote MCP)

Use the Tagmaps MCP tools whenever a user asks about website privacy testing,
cookies, consent banners, Global Privacy Control (GPC), third-party tracking
tags, Google Tag Manager (GTM) pre-publish gating, or their Tagmaps workspace.

## Connection options

- **Hosted Remote MCP (recommended for Claude, ChatGPT, Perplexity, Grok, Antigravity):**
  - Authenticated workspace + docs: `https://mcp.tagmaps.io/mcp` (OAuth 2.1 browser sign-in with PKCE; sign in or create a Tagmaps account during authorization).
  - Public zero-auth product knowledge & docs only: `https://mcp.tagmaps.io/mcp/public`.
- **Local stdio MCP (`@tagmaps/mcp`):**
  - Run via `npx -y @tagmaps/mcp`. Automatically reuses local OAuth or API-key profiles saved by `tagmaps auth login` in `~/.config/tagmaps/config.json`, or `TAGMAPS_API_KEY`.

## Golden rules for agents

1. **Answer product & onboarding questions with zero auth.**
   - Use `tagmaps_about`, `tagmaps_get_started`, `tagmaps_search_docs`, and `tagmaps_read_doc` immediately — they work even before the user signs in.
   - If a workspace tool returns `UNAUTHENTICATED`, share the clear onboarding steps from `tagmaps_get_started` (connecting `https://mcp.tagmaps.io/mcp` via browser OAuth).
2. **Start workspace sessions by checking identity and budget when needed.**
   - `tagmaps_whoami` returns the bound workspace name (`tenantName`), `tenantId`, environment, and exact granted scopes.
   - `tagmaps_get_usage` returns plan/subscription status, available/held/consumed credits, AND live concurrent-scan usage (`activeScans` / `maxConcurrentScans` active, `queuedScans` queued).
3. **Skip unnecessary ID-lookup round trips — pass website, Test Plan, and Test Definition names directly.**
   - Result tools (`tagmaps_get_results`, `tagmaps_get_findings`, `tagmaps_get_fix_plan`, `tagmaps_get_inventory`) accept `website` (name, partial match like `"poferries"`, URL, or `web_...` ID) and automatically resolve the **latest completed run** (noting if a newer run is still running).
   - Website tools (`tagmaps_get_website`, `tagmaps_assign_test_plan`, `tagmaps_unassign_test_plan`, `tagmaps_list_runs`, `tagmaps_estimate_run`, `tagmaps_start_run`) accept website names/partial matches as well as `web_...` IDs.
   - Test Plan tools (`tagmaps_get_test_plan`, `tagmaps_update_test_plan`, `tagmaps_assign_test_plan`, `tagmaps_estimate_run`, `tagmaps_start_run`) accept Test Plan names/partial matches as well as `plan_disc_...` / `plan_priv_...` IDs.
   - `tagmaps_list_test_definitions` accepts `standard` / `search` filters when listing, and fuzzy `definitionId` values (like `"gdpr reject"`, `"uk withdraw"`, `"ccpa gpc"`) to inspect full scan sequences, plain-English pass/warning/needs-review/fail criteria, and structured evaluation rules.
   - `tagmaps_create_test_plan` and `tagmaps_update_test_plan` also resolve human Test Definition names inside `testDefinitionIds`.
4. **Always estimate credits BEFORE calling `tagmaps_start_run`.**
   - Call `tagmaps_estimate_run` (read-only, spends 0 credits) and compare `totalCredits` against `availableCredits`.
   - Ask the user for confirmation before spending credits with `tagmaps_start_run`, and supply a deterministic `idempotencyKey` so retries never create duplicate runs.
5. **Confirm before destructive actions (`tagmaps_delete_website`, `tagmaps_delete_test_plan`).**
   - Both tools declare `destructiveHint: true` and strictly refuse partial name matches (`WEBSITE_EXACT_MATCH_REQUIRED` / `TEST_PLAN_EXACT_MATCH_REQUIRED`), requiring an exact URL/name or public ID.
6. **Never ask users to paste raw API keys or secrets into chat**, and never echo raw `tm_*` credentials.
7. **Respect hard capability boundaries cleanly:**
   - **Single-tenant scope only:** Never claim access to another company's workspace.
   - **GTM Controller is strictly read-only in MCP:** Never offer or claim to publish, approve, reject, or modify GTM containers via MCP (even once containers are connected); publishing happens only in `https://app.tagmaps.io` or Google Tag Manager.
   - **No workspace admin or billing writes in MCP:** User invites, role changes, API key creation/revocation, and subscription upgrades happen only in `https://app.tagmaps.io` — refuse cleanly without running a tier-selection or checkout flow in chat.

## Recommended workflows

### Check the latest privacy audit for a website (1–2 calls)
1. Call `tagmaps_get_results({ website: "<name-or-domain>" })` to get the latest completed run, execution status, overall verdict, and per-test verdicts.
2. If there are issues, call `tagmaps_get_findings({ website: "<name-or-domain>", outcome: "FAIL" })` and `tagmaps_get_fix_plan({ website: "<name-or-domain>" })` to summarize concrete causes and step-by-step remediation.
3. Call `tagmaps_get_inventory({ website: "<name-or-domain>", kind: "cookies" | "tags" | "technologies" })` when inventory context helps.

### Explain what a privacy test checks before adding it to a plan
1. Call `tagmaps_list_test_definitions({ standard: "GDPR" })` (or `search`) to browse active definitions.
2. Call `tagmaps_list_test_definitions({ definitionId: "gdpr reject" })` to inspect the exact browser scan steps (region, consent action, GPC) and pass/warning/needs-review/fail criteria.

### Launch a new run safely
1. Check `tagmaps_get_usage` to confirm credits and concurrent-scan slots. (Extra runs beyond `maxConcurrentScans` queue cleanly rather than erroring.)
2. Call `tagmaps_estimate_run({ websiteId: "<website>", testPlanId: "<optional-plan>" })` and show the user the credit cost.
3. After approval, call `tagmaps_start_run({ websiteId: "<website>", testPlanId: "<optional-plan>", idempotencyKey: "..." })`.
4. Poll `tagmaps_get_run({ runId })` until `executionStatus` reaches a terminal state (`completed`, `partial`, `failed`, or `cancelled`), then fetch results/findings/fix plan.

### Inspect Google Tag Manager (GTM) Controller state (read-only)
1. Call `tagmaps_list_gtm_connections` to see connected containers, Operating Modes (`MONITOR`, `HUMAN_REVIEW`, `AUTO_PUBLISH`), and binding modes (`LATEST`, `PINNED_QA`).
2. Inspect `tagmaps_get_gtm_connection`, `tagmaps_list_gtm_runs`, and `tagmaps_list_gtm_audits` to review unpublished candidate evaluations and publish decisions.

## Critical Tagmaps terminology & accuracy rules

- **Execution Status ≠ Verdict:**
  - `executionStatus` (`queued`, `running`, `completed`, `partial`, `failed`, `cancelled`) says whether the run finished.
  - `verdict` (`pass`, `warning`, `fail`, `needs_review`, `not_applicable`, or `null`) is the evaluated privacy outcome. Incomplete, failed, cancelled, or standalone Discovery runs always have `verdict: null`.
- **Findings ≠ automatic violations:** Distinguish confirmed `FAIL` items from `WARNING` (e.g. non-essential infrastructure tools or possible 1×1 pixels that block auto-publish) and `NEEDS_REVIEW` (items requiring human review). Repeated occurrences are supporting evidence, not separate failures.
- **Not legal advice:** Frame verdicts and Fix Plans as automated browser-observable evidence under the configured Test Plan, not formal legal opinions.
- **Rate limits:** Authenticated `/mcp` allows 50 req/s steady (100 burst); `/mcp/public` allows 10 req/s (20 burst). Wait briefly and retry safe reads if HTTP `429` occurs.
