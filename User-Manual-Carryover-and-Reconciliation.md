# Carryover and reconciliation

> **This page has moved.** Carryover and reconciliation procedures now live in each operator manual's year-end chapter, with platform-specific steps:

| Platform | Where |
| --- | --- |
| CLI | [CLI manual — Chapter 5: Close a year and maintain balances](Operator-Manual-CLI#5-close-a-year-and-maintain-balances) — `init --from-year` preview/apply, `rollover`, `carryover-status`, `carryover-reconcile`, stale previews, missing sources, interrupted apply |
| Desktop | [Desktop manual — Chapter 4: Run year-end and accounting maintenance](Operator-Manual-Desktop#4-run-year-end-and-accounting-maintenance) — carryover setup, staleness notices, **Tools > Reconcile Carryover...** |
| Android (in development) | [Android manual — Chapter 4: Close a year and maintain balances](Operator-Manual-Android#4-close-a-year-and-maintain-balances) — carryover review, prior-year change notice, affected-year refresh and recovery |

The distinction to keep in mind: **carryover reconciliation** refreshes a successor's opening state after an earlier year changes, while **payroll reconciliation** (`reconcile`/`correct`) updates one entry to match a pay statement. MCP tools for both map to the CLI commands: [MCP manual — Chapter 6](Operator-Manual-MCP#6-find-exact-options-tools-and-results) and the [CLI command reference](Operator-Manual-CLI-Command-Reference).
