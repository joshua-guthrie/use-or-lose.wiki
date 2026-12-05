# MCP Operator Manual

**This manual is for** someone who wants a compatible AI assistant (or another MCP client program) to work with Use or Lose on their computer. It describes the supported Windows and Linux release, **Use or Lose 1.1.1**, and the bundled `use-or-lose-mcp` server. You do not need to write code; the walkthrough connects a client with **read-only access to a practice ledger**, asks one dated question, and verifies the answer.

**First successful task:** connect the client to the installed MCP program with a read-only policy, ask for a balance on a known date, and confirm which records the answer used. That path is Chapters 1–2.

**Where to get help:** [Chapter 7](#7-troubleshoot-update-and-disconnect) groups symptoms by cause. Administration-level topics (policy details, deployment, limits) are in the [Software Administrator Manual — MCP administration](Admin-Manual-MCP-Administration) and `docs/MCP.md` in the repository. For questions about your leave itself, ask **your agency**.

**Other manuals:** [CLI Operator Manual](Operator-Manual-CLI) (the commands behind every tool) · [Desktop](Operator-Manual-Desktop) · [Android (in development)](Operator-Manual-Android).

### What MCP is, in plain language

**Model Context Protocol (MCP)** is a standard way for an assistant app to use tools on your computer. In this setup:

- The **client** is the assistant app or other program *you* operate (for example a desktop assistant, an IDE, or an MCP-capable tool).
- The **server** is the installed Use or Lose program `use-or-lose-mcp`. The client starts it locally, asks it to list its tools, and calls those tools. Each tool is one Use or Lose CLI command with typed inputs, so "ask for a balance" becomes a precise command run by the same accounting engine the CLI uses.
- **stdio** is the local connection the client uses to start the program and talk to it. Nothing listens on the network; there is no background service. When the client closes the connection, the program exits.

![Connection diagram for the client, local MCP server, CLI, and the selected ledger](media/mcp-connection.png)

*The client starts the local server on your computer; what the client sends to an AI service is the client's own setting.*

**Where information can travel:** the server runs on your computer and reads the selected data folder. The client receives the tool's results, and the client (or the AI service it uses) may send your questions and those results to its own provider. Whether that happens depends on the client, not on Use or Lose — [Chapter 3](#3-choose-access-and-protect-the-information-returned) shows how to check.

## 1. Decide what to connect

### What the connection offers

An MCP client connected to Use or Lose can ask things like:

- "What is my annual leave balance on June 1, 2026?"
- "List the activity in pay period 5."
- "Which entries are behind this balance?" — and, with the access you choose, correct an entry, import a report, or export a backup.

Every tool is one CLI command — the [CLI manual](Operator-Manual-CLI) and the [command reference](Operator-Manual-CLI-Command-Reference) define exactly what each one does.

### Check that your client supports local stdio connections

The client you use must be able to add a **local** MCP connection that starts a program (often called a "stdio" or "command" transport). Check the client's own documentation for "MCP", "local server", "command", or "stdio". This manual's copyable configuration uses the common `mcpServers` format; your client may wrap it differently, but the executable path and arguments are the same everywhere.

### Find the installed server and check its version

Install the normal package ([CLI manual — Chapter 1](Operator-Manual-CLI#1-install-launch-and-choose-a-ledger)). The server is a sibling of the CLI:

| Platform | Server path | Default leave data |
| --- | --- | --- |
| Windows | `C:\Program Files\UseOrLose\use-or-lose-mcp.exe` | `%LOCALAPPDATA%\use-or-lose` |
| Linux | `/usr/local/bin/use-or-lose-mcp` | `~/.local/share/use-or-lose` |

In a terminal, check both versions (they ship together and should agree):

```powershell
"C:\Program Files\UseOrLose\use-or-lose-mcp.exe" --version
use-or-lose --version
```

```bash
use-or-lose-mcp --version
use-or-lose --version
```

Both should print `1.1.1`. (You open the terminal only for these checks; the client starts the server itself.) Also useful: `use-or-lose-mcp --inventory` prints the full tool catalog with every parameter — the release-matched source for [Chapter 6](#6-find-exact-options-tools-and-results).

**Windows path note:** the path contains spaces, so quote it in configuration JSON — `"C:\\Program Files\\UseOrLose\\use-or-lose-mcp.exe"` (backslashes doubled in JSON).

## 2. Connect read-only and get the first answer

**Start read-only.** A connection without any policy has the full CLI authority of your computer account — including changing and deleting records. For the first walkthrough, add an explicit **read-only** policy that limits the connection to a **practice ledger**, so mistakes cannot touch real data.

### Make a practice ledger (if you don't have one)

Either create one with the CLI's disposable-folder walkthrough ([CLI manual — Chapters 1–2](Operator-Manual-CLI#2-start-a-leave-year)) or copy a backup you have already exported into a fresh practice folder. Note the folder path — for example `C:\Users\alex\Use or Lose Practice` or `/home/alex/Use or Lose Practice` — and a known dated balance in it.

### Create a read-only policy file

Save a text file (for example `practice-readonly.json`) with **only** these fields, using your real practice path:

```json
{
  "mode": "read_only",
  "data_dir": "/home/alex/Use or Lose Practice"
}
```

On Windows the path uses doubled backslashes, for example `"C:\\Users\\alex\\Use or Lose Practice"`. Keep this policy file **outside** your leave-data folder, and protect it with your account's normal file permissions.

What this policy does: the connection may only **read** the practice folder — every write is refused with a clear error. (`mode: read_only` plus a fixed `data_dir` is the trusted, minimal profile.)

### Add the connection in your client

In the client's connector settings, add a new MCP server. The three things the client needs — **the executable path, the arguments, and the policy file path** — go like this in the common `mcpServers` format (your client may label the fields differently):

```json
{
  "mcpServers": {
    "use-or-lose-mcp": {
      "command": "/usr/local/bin/use-or-lose-mcp",
      "args": ["--config", "/home/alex/practice-readonly.json"]
    }
  }
}
```

```json
{
  "mcpServers": {
    "use-or-lose-mcp": {
      "command": "C:\\Program Files\\UseOrLose\\use-or-lose-mcp.exe",
      "args": ["--config", "C:\\Users\\alex\\practice-readonly.json"]
    }
  }
}
```

- `command` is the server executable; `args` passes `--config` plus the **absolute** policy path. The `--config` argument takes precedence over any `USE_OR_LOSE_MCP_CONFIG` environment variable; an explicitly configured missing or invalid file **fails startup** — it never silently falls back to full access.
- Which fields are specific to your example client (where the settings screen lives, how it saves connections) — that part is the client's; the executable path and arguments are the same for every client.
- **Reopen or refresh the connection** after saving: most clients load connections at startup; some have a refresh/reload button. Then ask the client to list tools — you should see the Use or Lose tools.

### Ask the first question

Ask the client for a balance on a known date and category in the practice folder — for example:

> "Using the use_or_lose_balance tool, what is the annual leave balance in the 2026 leave year as of 2026-07-01?"

The client calls the `use_or_lose_balance` tool with the year and date. The answer includes the balance and the records it used.

### Verify the answer outside the client

Open Calendar on the same practice folder, or run the same command in a terminal:

```powershell
use-or-lose balance --year 2026 --as-of 2026-07-01 --data-dir "C:\Users\alex\Use or Lose Practice"
```

The folder, the date, and the hours must match the client's answer. If they differ, the client is connected to a different folder than you think — re-check the policy's `data_dir` ([Chapter 7](#7-troubleshoot-update-and-disconnect)).

![Read-only practice workflow with a denied write and disconnect](media/mcp-check-and-disconnect.png)

*The read-only practice connection: a verified dated read, a denied write, and disconnecting.*

### Common first-use symptoms

| Symptom | Meaning and fix |
| --- | --- |
| The client has no "local/stdio" option | That client doesn't support local MCP connections; pick a client that does |
| "Missing executable" / startup fails | The server path is wrong or the package isn't installed; run the version check in Chapter 1 |
| "Invalid policy" at startup | The policy file is missing, malformed, or has unknown keys — fix the file; startup fails rather than falling back to full access |
| No tools listed | The connection didn't reload; restart or refresh the client and list tools again |

## 3. Choose access and protect the information returned

### Viewing versus changing, before you choose

- **Read-only** tools *inspect* the ledger — balances, lists, reports, previews. They never write.
- **Write** tools *change* records — add, correct, delete, force-balance, carryover apply, import overwrite, file export. The client could use any of them under a policy that permits it.

Choose the smallest access that serves the task, and use a practice folder until you trust the setup.

### The released modes and defaults

| Launch | Authority |
| --- | --- |
| **No policy file** | `full_access` — the same CLI authority as your computer account, including modifying/deleting data, force-balance, rollover application, import overwrite, file inputs/exports, network update checks, and alternate data folders. **There are no approval prompts, opt-in switches, or automatic backups in this mode.** It grants no OS administrator rights and no shell access. |
| **Explicit policy with `mode: read_only`** | Reads only (the walkthrough's mode). |
| **Explicit policy with no `mode` (even `{}`)** | The **historical read-only default** — behaves like `read_only` for compatibility. Users who relied on the old policy-free read-only behavior must now add an explicit policy to keep it. |
| **`mode: unattended`** | Authorizes ordinary writes (add, set-day, reconcile, correct, initialize, starting-balance, accrual-change, expiration-extension) to run immediately — no per-call approvals. |
| **`mode: confirm_writes`** | Reads work; writes are **denied** with a clear error (the server has no verified universal client approval handshake — a model's claim that a human approved something grants no authority). |

In restricted modes, extra permissions are independent and default to **false**: `allow_high_impact` (void, force-balance, rollover application, import overwrite), `allow_imports`, `allow_file_output`, `allow_network`; plus `allowed_tools` / `denied_tools` lists and `file_read_roots` / `file_write_roots` / `allowed_data_dirs` boundaries. A tool can still be **listed** and then be **denied** when called; the catalog always contains all tools and permission checks happen at invocation. **Verify that `confirm_writes` denies writes in your build** and note the denial wording users see — expect a clear error message beside a successful read.

### What can reach the client, and what the client keeps

- **Which files can an authorized tool read or export:** the selected data folder (in restricted modes, exactly `data_dir` or `allowed_data_dirs`), plus file inputs under `file_read_roots` and exports under `file_write_roots` with `allow_file_output`. In `full_access`, ordinary CLI rules apply under your account's permissions — which is everything your account can already touch.
- **Which results contain leave details:** returned results do contain leave data. Backups, client transcripts, and any logs the client (or you) configure may contain leave details and comments — treat them as private. The server's ordinary diagnostics go to stderr and never include full descriptions or argument lists; an optional `audit_log` records concise outcome lines (UTC time, tool, PID, outcome, exit code, affected transaction IDs) and is not immutable history.
- **Whether the client sends questions or results to an AI service:** check the client's own settings — data-usage, model-provider, or retention options. That is the client's choice, outside Use or Lose. If the client offers it, prefer settings that do not send your ledger data to a remote provider (or use only the practice folder with such clients).

## 4. Ask a question and check the answer

### Everyday examples

| You want | Say / call |
| --- | --- |
| Today's balance | "What is my annual leave balance today?" → `use_or_lose_balance` (year inferred) |
| A dated balance | "...as of 2026-07-01" → `use_or_lose_balance` with `year` and `as_of` |
| The matching pay period | "Show pay period 5 of 2026" → `use_or_lose_pay_period` with a date inside the period |
| Upcoming expirations | "What comp time expires soon?" → `use_or_lose_expirations` |
| A projected result | "What will annual leave be at leave-year-end?" → `use_or_lose_balance` with `project_to` (or the `use_or_lose_use_or_lose` report) |

**State the year or date and category explicitly** — "annual leave, 2026, as of June 1" — rather than "my balance", so the right tool and folder are unambiguous.

### Read success, errors, and warnings

The client's answer comes from the tool's result envelope: `ok` (true/false), `exit_code`, `stdout`, `stderr`, and `format` (`text`, or `data` with parsed JSON). A nonzero exit or a failure is reported as an error — read the message rather than guessing. Warnings (for example `MISSING_LOT_PROVENANCE`, `STALE_CARRYOVER`) mean the number rests on an assumption worth reviewing; the number is still computed. Confirm **which records were used** by asking for the supporting list (`use_or_lose_list`) or opening the same folder in Calendar.

**If the totals differ from your other app:** the client reads the folder its policy selected. Check the folder, then the same order as the pay-statement comparison in the [CLI manual — Chapter 4](Operator-Manual-CLI#4-read-balances-and-produce-reports): opening balance, accruals, entries, duplicates/missing/misdated rows. The client's results summarize the selected ledger within the connection's access settings — nothing more.

## 5. Review an allowed change or file operation

**Only with write access, and always on a fictional/practice ledger first.** A worked example: correcting one identified entry.

### Before the call

1. **Identify the target** — year, date, category, and the entry's ID (`use_or_lose_list` with `show_transaction_ids`, or the transaction list in Calendar).
2. **Keep a known backup** — export one with `use_or_lose_export_data` (or Calendar) to a folder outside the data directory before the change.
3. **Verify the numbers** — the current hours and the corrected hours — before asking for the change.

### The call and its review

Ask for the correction (`use_or_lose_correct` with the ID, hours, and reason). **Use a preview where the tool offers one** (creation and reconciliation previews are side-effect-free); for a plain correction, the change is the reviewed call itself. Check what the client shows **before sending** — the verified client displays the call it is about to make; the actual policy and command controls in effect are the ones you configured, and a model's statement of approval grants nothing.

**Verify after:** open the same folder in Calendar or run the CLI read-back (`list`, `balance`) — the row should show the new hours and the balance should move. 

**Timed out or canceled — did it change anything?** Timeouts, output limits, and cancellations can occur **after** a command committed a write. The server never retries writes automatically and promises no rollback. Before retrying, read the ledger (list/balance) to see whether the change landed, then act.

### File operations

- **Exporting a backup:** an authorized export saves the JSON archive to a permitted output path. Confirm **where it was saved** and that the file exists and contains your years before relying on it. **A chat summary is for reading; a backup file is for restoring.**
- **Importing:** choose the intended file and folder, and follow the ledger manual's review of merge, replacement, and recovery ([CLI manual — Chapter 7](Operator-Manual-CLI#7-maintain-back-up-and-move-data)) — the same previews apply, including `RECOVERY_REQUIRED` after an interrupted import.

## 6. Find exact options, tools, and results

### The server's own syntax

```
use-or-lose-mcp [--help] [--version] [--inventory] [--config PATH]
```

- `--help` prints the launch help; `--version` prints the build version; `--inventory` prints the strict tool-and-parameter parity report and exits. These are diagnostic invocations, separate from normal protocol traffic.
- `--config PATH` selects a policy file and takes precedence over the `USE_OR_LOSE_MCP_CONFIG` environment variable. An explicitly configured missing or invalid file **fails startup on stderr** — never a silent fallback to full access.
- Policy limits: `timeout_seconds` (default 60, max 3600), `lock_timeout_seconds` (default 30), `max_output_bytes` (default 1 MiB, max 16 MiB).

### The tool catalog

Discovery is generated from the real CLI registry at startup: **one stable tool per executable command path** — 33 tools in 1.1.1, including `use_or_lose_version` and the `use-or-loose` alias (about 300 parameters; the release's `--inventory` is the exact source). Tool names normalize the path — `starting-balance set` becomes `use_or_lose_starting_balance_set`. Inputs use the CLI parameter names (`year`, `as_of`, `data_dir`, ...); requiredness, defaults, ranges, choices, and flags come from CLI metadata. To select a specific registered alias, pass `_cli_aliases` — for example `{"show_transaction_ids": true, "_cli_aliases": {"show_transaction_ids": "--ShowTransactionIDs"}}`. For negative aliases such as `--no-authoritative`, set the logical boolean to false. Duplicate parameter names across scopes are qualified (`root__help` versus `add__help`).

| Task | Tools (exact names) |
| --- | --- |
| Read balances | `use_or_lose_balance`, `use_or_lose_pay_period`, `use_or_lose_pay_periods`, `use_or_lose_month`, `use_or_lose_activity`, `use_or_lose_compare_leave_balances`, `use_or_lose_use_or_lose` (alias `use_or_lose_use_or_loose`) |
| Lists and lookup | `use_or_lose_list`, `use_or_lose_years`, `use_or_lose_types`, `use_or_lose_expirations` |
| Record and correct | `use_or_lose_add`, `use_or_lose_set_day`, `use_or_lose_reconcile`, `use_or_lose_correct`, `use_or_lose_void` |
| Year setup and maintenance | `use_or_lose_init`, `use_or_lose_rollover`, `use_or_lose_carryover_reconcile`, `use_or_lose_starting_balance_set`, `use_or_lose_accrual_change`, `use_or_lose_force_balance`, `use_or_lose_expiration_extend` |
| Data and files | `use_or_lose_export_data`, `use_or_lose_import_data`, `use_or_lose_import_wms_http`, `use_or_lose_validate`, `use_or_lose_snapshot` |
| Holidays and updates | `use_or_lose_holidays` (with an `action` field: `list`, `generate`, `import-ics`), `use_or_lose_check_for_updates` |
| Version and help | `use_or_lose_version`, `use_or_lose_help` |

Each tool's accounting behavior is the matching CLI command's — link every tool to its [command reference](Operator-Manual-CLI-Command-Reference) entry for the semantics; controls and parameters specific to the tool call (the JSON Schema input, `_cli_aliases`) are MCP-level.

### Reading a structured result

```json
{
  "ok": true,
  "exit_code": 0,
  "stdout": "...",
  "stderr": "",
  "format": "json",
  "data": {"year": 2026, "as_of": "2026-07-01", "balances": {"annual": 188.5}}
}
```

`ok` is the call's success flag; `exit_code` is the preserved CLI exit status (0 = success; other values per the [exit-code table](Operator-Manual-CLI-Command-Reference#how-to-read-this-reference)); `stdout`/`stderr` preserve the CLI streams; `data` is the parsed JSON when the command is JSON-capable. Nonzero exits, invalid JSON on a successful JSON call, permission failures, and unknown tools return `isError: true`. For commands that register `--json`, omitting `json_output` automatically requests JSON.

### Discovery and when JSON helps

Ask the client to list tools after every upgrade instead of caching schemas. `--inventory` prints the release's exact catalog — the authoritative comparison for drift. JSON (and the structured envelope) helps advanced users and scripts; text answers are fine for reading. [Chapter 8](#8-advanced-client-and-administration-links) points at the SDK and Inspector examples.

## 7. Troubleshoot, update, and disconnect

| Symptom | Meaning and fix |
| --- | --- |
| Wrong folder | The policy's `data_dir` (or the default folder in `full_access`) is not where your data lives. Fix the path, reconnect, re-verify with a known dated balance. |
| Missing tool | The connection was loaded before the tool existed, or the catalog is cached. Reload/reconnect and re-list tools. |
| Denied permission | A restricted profile refused the call (`permission_denied`). Change trusted local policy only if appropriate. |
| Invalid policy | The configured file is missing, malformed, or has unknown keys — startup fails on stderr. Fix the file. |
| Version mismatch | Server and sibling CLI should agree (`--version`). Keep them from the same installation. |
| Blocked or slow call / `datastore_busy` (exit 75) | Another command holds the store lock. Wait for it to finish and retry. |
| `timeout` | The call exceeded `timeout_seconds`. **Check whether a write already landed before retrying** (read the ledger). |
| Oversized result / `output_limit` | Output was truncated. Narrow the report or raise `max_output_bytes`. |
| Loss of connection | Restart/reload the connection in the client. The server holds no state; any half-finished write is checked by reading the ledger. |
| A saved file with the wrong extension | Imports expect the JSON archive; check the file name and re-select. |
| Spaces and backslashes in client configuration | Quote the full Windows path and double the backslashes in JSON (`"C:\\Program Files\\UseOrLose\\use-or-lose-mcp.exe"`). |

**Update:** install the new package the normal way ([CLI manual — Chapter 1](Operator-Manual-CLI#1-install-launch-and-choose-a-ledger)), then reconnect and recheck the practice read and the current access — upgrades can change defaults, so re-verify before relying on the connection.

**Disconnect:** remove or disable the connection in the client (where the client manages servers), stop the connection as the client requires, and **confirm the client can no longer call the tools** — ask a question and expect the tools to be gone.

**Support:** report through the project support route with the version, your client and its version, the exact error wording, and sample or redacted data. Keep personal records and backups private.

## 8. Advanced client and administration links

- **Example clients and SDK:** the Python MCP SDK client example and the MCP Inspector CLI commands (optional — they need Python/Node only if you choose them) are in `docs/MCP.md` in the repository.
- **Policy, deployment, and limits:** [Admin manual — MCP administration](Admin-Manual-MCP-Administration) and the repository's `docs/MCP.md` — policy fields, file and directory restrictions, audit configuration, concurrency and limits, protocol details, and deployment. Ordinary operators need those references only when something here points at them (a denied call, a limit, an audit trail).
- **The underlying commands:** the [CLI command reference](Operator-Manual-CLI-Command-Reference) — every tool's accounting behavior and argument semantics.
- **Backups and moves:** the [CLI manual — Chapter 7](Operator-Manual-CLI#7-maintain-back-up-and-move-data) — and re-verify the connection's folder after a move ([Chapter 2](#2-connect-read-only-and-get-the-first-answer)).
