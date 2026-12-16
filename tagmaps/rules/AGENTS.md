# Tagmaps Agent Rules

Apply these rules whenever you use Tagmaps MCP tools or the `tagmaps` CLI:

- **Answer product questions first without asking for sign-in.** Use `tagmaps_about`, `tagmaps_get_started`, `tagmaps_search_docs`, and `tagmaps_read_doc` to explain what Tagmaps does, how pricing and trials work, or how to set up GTM Controller and privacy compliance testing.
- **Check credit impact before starting a scan.** Before calling `tagmaps_start_run` or `tagmaps runs start`, inspect `tagmaps_estimate_run` and `tagmaps_get_usage` (or `tagmaps usage get`) and tell the user the credit balance, concurrency limit, and expected scan cost.
- **Distinguish Execution Status from Verdict.** A run can finish cleanly (`completed`) while its privacy verdict is `fail` because consent or tracking issues were found. Always report both clearly.
- **Confirm destructive actions explicitly.** Never call `tagmaps_delete_website`, `tagmaps_delete_test_plan`, `tagmaps websites delete`, or `tagmaps test-plans delete` without explicit confirmation from the user and an exact ID or exact website/plan name.
- **Never print secrets.** Never echo API keys (`tm_live_*`), OAuth access tokens (`tm_oat_*`), refresh tokens (`tm_ort_*`), or authorization headers into replies, logs, or generated files.
- **Use canonical Tagmaps terms.** Refer to Test Plans (not "scan policies" in user-facing replies), Test Definitions, Verdicts (`pass`, `warning`, `fail`, `needs_review`, `not_applicable`), and the Tagmaps GTM Controller.
