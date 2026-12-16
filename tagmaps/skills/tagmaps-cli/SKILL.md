---
name: tagmaps-cli
description: >-
  Use the @tagmaps/cli command-line tool (tagmaps) to manage saved Websites,
  create and manage Test Plans, inspect Proxy Locations and Test Definitions
  (including scan sequences and pass/fail criteria), estimate run credits,
  start and monitor Tagmaps scans or privacy test runs, read latest Results,
  rich Findings, Fix Plans, and Scan Inventories, evaluate CI policy gates,
  inspect read-only GTM Controller state, and check workspace Credit and
  concurrent-scan usage via the Tagmaps Customer API v1.
---

# Tagmaps CLI (`@tagmaps/cli`)

Use `@tagmaps/cli` (`tagmaps`) whenever a user or automation task interacts with
a Tagmaps workspace from a terminal, script, or CI pipeline. Requires Node.js 20+.

## Golden rules for agents

1. **Always pass `--output json --non-interactive` in scripts and automation**
   so every command emits one parseable JSON object on `stdout`, structured
   error JSON on `stderr`, and never blocks waiting on a TTY prompt.
   - For human-readable terminal inspection, default text mode hides noisy
     internal GUIDs and shows readable relative timestamps; pass `-v` /
     `--verbose` to include raw public IDs, exact ISO-8601 timestamps, and
     structured Test Definition evaluation rules.
2. **Never pass an API key or OAuth token as a command-line argument.**
   - Interactive users: `tagmaps auth login` opens browser OAuth 2.1 (PKCE +
     local loopback callback) and saves auto-refreshing tokens in
     `~/.config/tagmaps/config.json` (`0600`). Users without an account can
     start a free 7-day trial right inside the browser login flow.
   - CI / headless agents: set `TAGMAPS_API_KEY` (never written to disk), or
     pipe over stdin:
     `printf '%s\n' "$TAGMAPS_API_KEY" | tagmaps auth login --profile <name>`.
3. **Discover all commands in one call** instead of probing subcommands:
   `tagmaps commands --output json` returns every command, argument, flag,
   required API scope, environment variable, public ID prefix, and exit code.
4. **Use natural names or exact IDs — both work.**
   - Websites, Test Plans, and Test Definitions accept either their public ID
     or a human-readable name / unique partial match (e.g. `poferries`,
     `"GDPR Tests"`, `"gdpr reject"`, `"uk withdraw"`).
   - Destructive commands (`websites delete`, `test-plans delete`) strictly
     refuse partial matches and require an exact ID, URL, or Test Plan name.
   - If a partial match is ambiguous, the CLI fails with exit `2` and lists
     the matching candidates so you can refine safely.
5. **Estimate cost and check concurrency before starting runs** with
   `tagmaps runs estimate --website <website> --output json` and
   `tagmaps usage get --output json`. Starting runs reserves workspace credits.
   Extra runs beyond your tier's concurrent-scan limit queue automatically
   rather than failing.
6. **Always pass a stable `--idempotency-key`** when calling `runs start` so a
   timeout or retry never launches duplicate billable runs.
7. **Never run `websites delete --yes` or `test-plans delete --yes` without
   explicit user confirmation.**
8. **Never print or log raw `tm_<env>_...` keys or `tm_oat_` / `tm_ort_` OAuth
   tokens** in chat, commits, or logs.

## Authentication & environment variables

| Variable | Purpose |
| --- | --- |
| `TAGMAPS_API_KEY` | Workspace-scoped API key (overrides stored profile; never written to disk) |
| `TAGMAPS_API_URL` | API base URL override (default: `https://api.tagmaps.io/v1`) |
| `TAGMAPS_OAUTH_URL` | OAuth issuer base URL override (default: `https://mcp.tagmaps.io`) |
| `TAGMAPS_TENANT` | Optional workspace ID guard sent as `X-Tagmaps-Tenant` (fails with exit `4` if mismatched) |
| `TAGMAPS_CONFIG_PATH` | Optional local config path (default: `~/.config/tagmaps/config.json`, mode `0600`) |

Start every session by verifying workspace identity, auth mode, and scopes:

```bash
tagmaps auth status --output json --non-interactive
```

## Public ID prefixes

| Prefix | Resource |
| --- | --- |
| `web_` | Website (`websiteId`) |
| `plan_disc_` | Discovery Test Plan (`testPlanId`, slot `discovery`) |
| `plan_priv_` | Privacy or combined Test Plan (`testPlanId`, slot `privacy`) |
| `run_suite_` | Test Plan Run (`runId`, kind `test_plan_run`) |
| `run_scan_` | Standalone Discovery Scan (`runId`, kind `discovery_scan`) |

## Core workflows

### 1. Inspect workspace credits, concurrency, inventory, plans, and Test Definitions

```bash
# Credits, plan/edition status, and live active/queued concurrent scan counts
tagmaps usage get --output json --non-interactive

# Saved websites, Test Plans, and scan proxy locations
tagmaps websites list --output json --non-interactive
tagmaps test-plans list --output json --non-interactive
tagmaps proxy-locations list --output json --non-interactive

# List or filter active Test Definitions (system and custom)
tagmaps test-definitions list --standard GDPR --output json --non-interactive
tagmaps test-definitions list --search withdraw --output json --non-interactive

# Inspect full Test Definition scan sequence, verdict criteria, and rules (by name or ID)
tagmaps test-definitions get "gdpr reject" --output json --non-interactive
tagmaps test-definitions get GDPR_REJECT --verbose
```

### 2. Add websites and create, update, assign, or delete Test Plans

```bash
# Add a website (defaults to workspace default plans if omitted)
tagmaps websites add https://example.com --home-jurisdiction GB --output json --non-interactive

# Create a discovery or privacy/combined Test Plan (--tests accepts IDs or names)
tagmaps test-plans create \
  --slot privacy --name "EU Privacy Weekly" \
  --tests "gdpr reject,ccpa gpc" --discovery --max-pages 50 \
  --proxy ireland,uk --proxy-mode parallel --schedule-type weeks --schedule-interval 1 \
  --reporting-action NOTIFY --output json --non-interactive

# Update only the specified fields on an existing plan (by name or ID)
tagmaps test-plans update "EU Privacy Weekly" --max-pages 100 --no-schedule --output json --non-interactive

# Assign or unassign a plan slot on a website (accepts names or IDs)
tagmaps websites assign-test-plan example.com --test-plan "EU Privacy Weekly" --output json --non-interactive
tagmaps websites unassign-test-plan example.com --slot discovery --output json --non-interactive

# Delete a non-default plan or website (EXACT name/URL/ID required; confirm with user first)
tagmaps test-plans delete "EU Privacy Weekly" --unassign --yes --output json --non-interactive
tagmaps websites delete example.com --yes --output json --non-interactive
```

### 3. Estimate cost, start a run, wait for completion, and read latest results

```bash
# Preview credit cost and affordability before launching (read-only, 0 credits)
tagmaps runs estimate --website example.com --output json --non-interactive
tagmaps runs estimate --test-plan "EU Privacy Weekly" --website-count 3 --output json --non-interactive

# Launch asynchronously with an idempotency key (returns 202 immediately)
tagmaps runs start example.com \
  --test-plan "EU Privacy Weekly" \
  --idempotency-key "agent-run-$(date +%s)" \
  --output json --non-interactive

# Or launch and wait (text mode prints live status transitions & elapsed time on stderr; json stays clean)
tagmaps runs start example.com \
  --idempotency-key "agent-run-1" \
  --wait --timeout 10m --interval 5s \
  --output json --non-interactive

# Read the latest completed run for a website in one call (name, partial match, URL, or ID)
tagmaps results get example --output json --non-interactive
tagmaps results findings example --outcome FAIL --type cookie --output json --non-interactive
tagmaps results fix-plan example --output json --non-interactive
tagmaps results inventory example --kind cookies --output json --non-interactive

# Or target a specific Run ID or individual Test ID explicitly
tagmaps results get --run <run_suite_...> --output json --non-interactive
tagmaps results get --test <testId> --output json --non-interactive
```

### 4. Evaluate a CI or release policy gate

```bash
# Exits 0 on pass, exit 6 if verdict violates threshold or execution did not complete
tagmaps gate --run <run_suite_...> --fail-on fail --output json --non-interactive
tagmaps gate --run <run_suite_...> --fail-on needs_review --output json --non-interactive
```

### 5. Inspect GTM Controller state (read-only, requires `gtm:read`)

```bash
tagmaps gtm connections list --output json --non-interactive
tagmaps gtm connections get <connectionId> --output json --non-interactive
tagmaps gtm runs list --connection <connectionId> --output json --non-interactive
tagmaps gtm audits list --connection <connectionId> --output json --non-interactive
```

## Critical data semantics

- **`executionStatus` and `verdict` are separate.**
  - `executionStatus`: `queued` | `running` | `completed` | `partial` | `failed` | `cancelled`
  - `verdict`: `pass` | `warning` | `fail` | `needs_review` | `not_applicable` | `null`
- `verdict` is always `null` while a run is queued/running, if execution failed or was cancelled, or for standalone `discovery_scan` runs.
- Passing a website to `results get` / `findings` / `fix-plan` / `inventory` selects the **latest completed (or partial) run** and notes on `stderr` (text mode) if a newer run is still in progress.
- `results *` commands exit `0` whenever the read succeeds, even if `verdict` is `fail`. Use `gate` or `runs start --wait --fail-on <threshold>` for non-zero CI failure (`exit 6`).
- Gating a standalone `discovery_scan` fails closed with exit `6` because discovery scans do not produce privacy verdicts.
- Privacy test verdicts and findings evaluate browser-observable behavior under the selected Test Plan and are not legal determinations. Flag `needs_review` and `warning` outcomes for human review.

## Rate limits, concurrency & exit codes

- **HTTP rate limits:** `api.tagmaps.io/v1` allows 50 req/s steady (100 burst). The CLI automatically retries safe `GET` requests and idempotent `POST /runs` up to 2 times honoring `Retry-After`.
- **Concurrent scans:** Enforced per workspace by subscription tier (1 to 7 concurrent scans; 1 during the 7-day free trial). Extra runs stay in `queued` and start automatically as slots free up — check live capacity with `tagmaps usage get`.

| Code | Meaning | Agent action |
| --- | --- | --- |
| `0` | Success | Parse JSON from `stdout`. |
| `1` | Server (`5xx`) or network error | Retry read commands safely; retry `runs start` only with the **same** `--idempotency-key`. |
| `2` | Invalid arguments, ambiguous target, exact-match delete guard, or HTTP `400` | Read `error.code` and `error.detail`; refine target name or inspect `tagmaps commands --output json`. |
| `3` | Missing, invalid, expired, or revoked credentials (`401`) | Stop and ask the user to run `tagmaps auth login` or refresh `TAGMAPS_API_KEY`. |
| `4` | Missing scope, tenant mismatch, or inactive subscription (`403`) | Check `auth status` scopes and `TAGMAPS_TENANT`; do not retry blindly. |
| `5` | Wait timeout reached | Server run continues; read `runId` and resume later with `tagmaps runs wait <runId>`. |
| `6` | Policy gate failed | Read `results findings --run <runId>` and `results fix-plan --run <runId>` to report failures and fixes. |
| `7` | Conflict (`409`: duplicate website, website limit, default/in-use plan, insufficient credits, idempotency conflict) | Inspect `error.code` on `stderr` and check `usage get` / `runs estimate`. |
| `8` | Rate limited (`429`) after bounded retries | Wait briefly and retry with backoff. |
