# CLI Operator Manual

**This manual is for** someone working in a terminal — PowerShell on Windows or a terminal window on Linux — or running Use or Lose commands in a script. It describes the supported Windows and Linux release, **Use or Lose 1.1.1**.

**What you need to know first:** you can install an app, open and save a file, and use a keyboard. No programming, terminal, or payroll knowledge is assumed — Chapter 1 teaches the terminal itself. Everything happens on your computer; Use or Lose is offline and never sends your leave data anywhere.

**First successful task:** install the package, check the installed version, create a practice leave year, enter some leave, and read the resulting balance. That whole path is Chapters 1–4 and takes about fifteen minutes.

**Where to get help:** each chapter ends with its common problems and the safe way back. [Chapter 9](#9-troubleshoot) groups symptoms by cause, and [Chapter 10](#10-command-reference) links the complete command reference. For project support, use the links on the [official project website](https://www.westmouthbay.com/UseOrLose-application/). For questions about your leave itself — schedules, accrual rates, entitlement, expiration dates — ask **your agency**; this ledger records and checks what you enter, and does not decide eligibility.

**Other manuals:** [Desktop applications (Calendar and Analytics)](Operator-Manual-Desktop) · [Android (in development)](Operator-Manual-Android) · [MCP (AI assistants)](Operator-Manual-MCP). Installation internals, file locations and the JSON file schemas live in the [Software Administrator Manual](Admin-Manual-Installation).

## Words used throughout this manual

These terms mean the same thing in all four manuals. Each is explained in plain language the first time it appears; the short list:

| Term | What it means |
| --- | --- |
| **Leave year** | Your agency's federal leave year — the 12-month span the ledger tracks. It is identified by the calendar year in which it begins. For example, the 2026 leave year runs **2026-01-11 through 2027-01-09**. January dates can belong to the *previous* leave year. |
| **Pay period** | The two-week block your agency uses to compute leave. A leave year has **26 pay periods**, and occasionally **27** (2023 had 27). Each period ends on a Saturday; the first day of pay period 1 is the leave-year start. |
| **Balance date (as-of date)** | The date through which a balance is calculated. A balance shown *as of* a date includes everything dated on or before it, and nothing after. |
| **Leave category** | The kind of leave, exactly as the app labels it: annual, sick, credit, comp, travel comp, restored annual, time-off award, religious comp, Paid Parental Leave (PPL), Family and Medical Leave Act (FMLA), overtime, admin, LWOP, military, court, excused, holiday, flex, other. |
| **Accrual** | Hours your agency adds automatically each pay period. In this ledger, annual leave accrues at the rate you configured (default 6 hours per period) and sick leave accrues 4 hours per period. |
| **Carryover** | What remains available at year-end and becomes the next year's opening state. Annual leave carries up to a cap (default **240** hours; anything above is itemized separately), sick leave carries in full, and comp, travel comp and similar categories carry the remaining *eligible lots* with their original earning dates and deadlines. |
| **Expiration** | The last day a dated earned lot (comp, travel comp, restored annual, PPL, some awards) may be used. The stored date is the **inclusive last eligible use date**; use is disallowed starting the following day. |
| **Planned and recorded activity** | Entries you save for *future* dates are labeled **planned** (or another status you choose); they affect forecasts and projections but do not prove leave was taken. Entries for the past are your recorded ledger. Marking an entry **reconciled** records that you checked it against a pay statement. |
| **Reconciliation** | Two different things in Use or Lose. *Carryover reconciliation* refreshes a later year's opening state after you correct an earlier year (`carryover-reconcile`). *Payroll reconciliation* means updating one entry to the hours on your pay statement (`reconcile` or `correct`). |
| **Ledger / data directory** | All of your Use or Lose data — the settings file, one JSON file per leave year, the holiday cache and backups — kept in one folder. On Linux the default is `~/.local/share/use-or-lose`; on Windows it is `%LOCALAPPDATA%\use-or-lose`. |

## 1. Install, launch, and choose a ledger

This chapter is a beginner's terminal lesson. If you already use a terminal daily, skim the walkthrough and keep the **Installing** and **Which folder will a command use?** sections.

### Open the terminal

**Windows — PowerShell.** Open the Start menu, type `powershell`, and press Enter to open **Windows PowerShell**. You will see a prompt like:

```
PS C:\Users\alex>
```

**Linux — Terminal.** Open your desktop's terminal application (often called **Terminal**). You will see a prompt like:

```
alex@desktop:~$
```

The prompt means the terminal is waiting for you. Type (or paste) one line, press **Enter** to run it, and wait for the prompt to return. **The prompt returning means the command finished** — when the prompt is visible again, it is safe to type the next command.

![Diagram showing the terminal prompt, command, and result](media/cli-terminal.png)

*A labeled terminal: the prompt, the command you type, and the result it returns.*

### Install

**Windows.** Download the current stable installer, `UseOrLose-Setup-1.1.1-Windows-x64.exe`, from the [latest release](https://github.com/joshua-guthrie/use-or-lose/releases/latest), run the wizard, and accept the defaults. If Microsoft SmartScreen warns about an unrecognized publisher, that is expected (the installer is not code-signed). The programs install into `C:\Program Files\UseOrLose`.

**Linux (Ubuntu 22.04+ or Debian 12+).** In a terminal, run the one-line installer:

```bash
curl -fsSL https://raw.githubusercontent.com/joshua-guthrie/use-or-lose/master/installer/linux/install.sh | bash
```

It downloads the official archive, verifies its checksum, and installs the suite under `/opt/use-or-lose` with commands linked in `/usr/local/bin`. You do not need Python or any other extra software.

### Verify the installation

In your terminal, type this and press Enter:

```powershell
use-or-lose --version
```

You should see the version on its own line:

```
useorlose 1.1.1
```

Then look at the entry point you will use throughout this manual:

```powershell
use-or-lose --help
```

This prints a summary of every command with short examples. The complete reference is [Chapter 10](#10-command-reference).

![Light Linux terminal showing the version check, practice year creation, and the first entry](media/cli-linux-first-entry.png)

*A light Linux terminal from the practice session: the version check, creating the practice year, and entering the first leave. Click the image to enlarge.*

> **The command is not found.** If PowerShell says `use-or-lose : The term 'use-or-lose' is not recognized...` or Bash says `command not found`, the package is not on your PATH. Close and reopen the terminal (Windows installers update the PATH for new windows). On Linux, `/usr/local/bin` must be in your PATH. If it still fails, reinstall and reopen the terminal. A **safe retry** is simply running the same command again — `--version` and `--help` change nothing.

### Where your data lives

Every command reads and writes one **data directory** (the ledger folder). You never have to choose this folder — commands use it automatically:

| Platform | Default location |
| --- | --- |
| Linux | `~/.local/share/use-or-lose` (or `$XDG_DATA_HOME/use-or-lose` if set) |
| Windows | `%LOCALAPPDATA%\use-or-lose` (usually `C:\Users\you\AppData\Local\use-or-lose`) |

Inside are `config.json` (your settings), `leave_years/` (one file per leave year), `holiday_cache/`, and `backups/` (a timestamped copy of each file before every change). Details: [Admin manual — File locations](Admin-Manual-File-Locations).

### Choose a ledger with `--data-dir` (optional)

For normal use, you do not choose a data directory. Leave `--data-dir` out, and every command works with the default folder from the table above — on Linux `~/.local/share/use-or-lose` (or `$XDG_DATA_HOME/use-or-lose` when that variable is set), on Windows `%LOCALAPPDATA%\use-or-lose` (usually `C:\Users\you\AppData\Local\use-or-lose`).

Add `--data-dir` only when you do **not** want the default folder — for a practice folder, for a second copy, or to point at a ledger you moved to another location:

```powershell
use-or-lose years --data-dir "C:\Users\alex\Use or Lose Practice"
```

```bash
use-or-lose years --data-dir "/home/alex/Use or Lose Practice"
```

**The argument applies to one command only.** Every command that should use that folder must include the same `--data-dir`. A command without it uses the default folder instead, so your data can end up in two places — some in the custom folder, some in the default one. Repeat the argument on every command for that ledger.

**Quote any path containing spaces** — the straight double quotes tell the shell it is one value. On Linux, quote any path with spaces or special characters. **Before a command that writes, check the folder it will use.** `years` is the read-only way to do that; it lists the leave years the selected folder contains:

```
2026: 2026-01-11 to 2027-01-09 (valid)
```

If this is not the folder you intended, you have not written anything — fix the path and run again.

**Practice safely.** For the rest of this manual, create a disposable practice folder first, so nothing you type can touch your real ledger:

```powershell
New-Item -ItemType Directory -Force "$env:LOCALAPPDATA\Use or Lose Practice" | Out-Null
```

```bash
mkdir -p "/home/alex/Use or Lose Practice"
```

Every example below that writes data uses `--data-dir "..."` pointing at the practice folder — on **every** command, because the argument applies to one command only. **Replace the path with your real folder only when you understand what the command changes.**

## 2. Start a leave year

The ledger is empty until you create a leave year. You choose one of two starting points: **manual starting balances** (you type the numbers) or **carry over from the previous year** (the ending balances, caps and expiring lots become the new year's opening state).

![Flowchart for opening a new CLI ledger or importing a saved archive](media/cli-first-use.png)

*Choose a new year with known openings or restore a saved archive, then verify a dated balance.*

### Get your information ready

Look at a recent pay statement or other agency records for:

- The **pay-period end date** (the closing date) and your payday;
- Your **balances by leave category** as of that closing date;
- Hours **earned and used** in that period;
- The **first day of your leave year** (the first day of pay period 1);
- Your **annual accrual rate** (hours per pay period; the default here is 6);
- The **date each balance represents**.

Write them down. Here is a worked example used through this manual — you can copy the shape:

| Item | Value |
| --- | --- |
| Leave year | 2026, starting **2026-01-11** (26 pay periods, ends 2027-01-09) |
| Annual accrual | 6 hours per pay period; sick accrues 4 |
| Opening balances as of 2026-01-10 | annual **120**, sick **180**, comp **20**, credit **5**, travel comp **40** |
| A current statement closing | Pay period 5, closing **2026-03-21**: annual balance **146.50**, sick **200.00** |

**Blank fields:** every starting balance you leave out starts at **zero**. An opening for comp or travel comp entered this way is a plain number — it has no original earning date, so the app cannot compute its expiration and warns `MISSING_LOT_PROVENANCE` until you enter the original dated earning records. If you rely on expiring-leave tracking, keep your original earning and expiration dates for those hours and [enter the original dated earning records](#the-missing-original-earning-dates-problem).

**Uncertain about any number?** Start a new year with the numbers you *can* verify and ask your agency to confirm the rest. This manual's "my balance looks wrong" checks in [Chapter 4](#4-read-balances-and-produce-reports) assume the opening values are right — they are the foundation every later balance is built on.

### Option A — Manual Starting Balances (a fresh start)

Use this for a brand-new ledger, a year with no usable prior records, or when you prefer an independent baseline. Create the practice year:

```powershell
use-or-lose init --year 2026 --leave-year-start 2026-01-11 --annual-accrual 6 --annual-start 120 --sick-start 180 --comp-start 20 --credit-start 5 --travel-comp-start 40 --data-dir "C:\Users\alex\Use or Lose Practice"
```

```bash
use-or-lose init --year 2026 --leave-year-start 2026-01-11 --annual-accrual 6 --annual-start 120 --sick-start 180 --comp-start 20 --credit-start 5 --travel-comp-start 40 --data-dir "/home/alex/Use or Lose Practice"
```

**What you should see:**

```
Created config file: .../config.json
Created leave year file: .../leave_years/2026.json
Created holiday cache: .../holiday_cache/federal_holidays_2026.json
Initialized Use or Lose data in .../Use or Lose Practice
```

**What just happened.** The command created the data folder, your settings file with the accrual rate, the 2026 ledger, and a federal holiday calendar. It also **pre-posted the automatic annual and sick accrual rows for the whole year**, so balances and projections work immediately. The starting balances you typed are the opening state; everything after them is recorded as entries.

**Verify with `years` and `balance`:**

```
2026: 2026-01-11 to 2027-01-09 (valid)
```

```powershell
use-or-lose balance --year 2026 --as-of 2026-01-10 --data-dir "C:\Users\alex\Use or Lose Practice"
```

On 2026-01-10 (the day before the year starts) the balances are exactly your openings — annual 120.00, sick 180.00, and so on. The warnings about comp and travel comp openings are the `MISSING_LOT_PROVENANCE` note above; see [Chapter 5](#5-close-a-year-and-maintain-balances) for entering dated earning records.

> **Leave-year dates and January.** The year is identified by its *starting* calendar year. Because 2026 ends on **2027-01-09**, a balance dated 2027-01-05 belongs to the **2026** leave year. If a January date seems to belong to "last year", it usually does — check the year bounds with `years`.
>
> **26 or 27 pay periods?** The app derives the schedule from the start date and the real biweekly grid, and validates that every period is 14 contiguous days. OPM's 2023 year had 27 periods; 2026 has 26. If your agency's boundaries differ, pass `--pay-periods 26` or `--pay-periods 27` explicitly. Agencies with different leave-year starts should use their own first pay-period date.

**What if I want to start midyear?** There is no "midyear" mode — a year always opens on the first day of pay period 1. To start tracking partway through, create the year normally with your opening balances **as of the year start**, then enter the activity you can verify between the year start and today (Chapter 3). Balances as of today will then match your records. If you cannot reconstruct the earlier activity, ask your agency for the balances and earnings history, or track forward from today with an opening adjustment (see **Force a balance** in [Chapter 5](#5-close-a-year-and-maintain-balances)).

### Option B — Carry Over From Previous Leave Year

Use this when the immediately previous year already exists in the same data directory and you want the ending balances, caps and expiring lots to become the new year's opening state. **Always preview first** — the preview is read-only and shows exactly what will be created:

```powershell
use-or-lose init --from-year 2026 --year 2027 --preview --json --data-dir "C:\Users\alex\Use or Lose Practice"
```

Review the preview's `opening_balances`, `categories`, `adjustments` and `lots`. When you are satisfied, apply the reviewed plan:

```powershell
use-or-lose init --from-year 2026 --year 2027 --expected-fingerprint <PREVIEW_FINGERPRINT> --json --data-dir "C:\Users\alex\Use or Lose Practice"
```

Replace `<PREVIEW_FINGERPRINT>` with the `preview_fingerprint` value the first command printed. The fingerprint binds the apply to the exact plan you reviewed: if the source changed in between, the apply is rejected with `STALE_PREVIEW` and you preview again.

**What carryover does, per category:**

| Category | Rule |
| --- | --- |
| Annual | Balance up to the carryover limit (**240** hours by default); any excess is itemized separately as a reduction. Annual 280 → opening 240, reduction 40. |
| Sick | Full balance by default (a configured limit takes precedence). Sick 600 → opening 600. |
| Credit | Balance up to the credit cap (**24** by default); excess itemized. Credit 30 → opening 24, reduction 6. |
| Comp, travel comp, restored annual | The remaining *eligible lots*, preserving original earning dates, entitlement, expiration and any approved extension. |
| Time-off award | Eligible lots, including nonexpiring awards, per your agency's rules. |
| Activity categories (admin, LWOP, military, court, excused, holiday, flex, other) | Usage history stays in its original year; they create no opening entitlement. |

A manual (Option A) year **never reads an older year**, even if one exists — it stands alone. A carryover year remembers its source; correcting the source later can make the successor stale (see [Chapter 5](#5-close-a-year-and-maintain-balances)). Carryover refuses to combine with manual flags, even zero-valued ones; and refuses an existing destination (`DESTINATION_EXISTS`) — the successor must not exist yet.

### Where to go next

The year exists and its automatic accruals are posted. Now record what actually happens: **Chapter 3**.

## 3. Record, find, and correct activity

Everything that changes a balance is a **transaction**: using leave, earning hours, working overtime, or a recorded adjustment. Each transaction has a date, a leave category, a direction (earned, used, worked, adjusted), hours, a status, and a source.

![Flowchart for choosing an entry correction or a whole-day group edit](media/edit-an-entry.png)

*Identify what a write changes before you run it: one entry, or the whole day's values.*

### Look up the categories and directions first

`types` lists every supported leave category and direction, so you type them exactly:

```
Supported leave categories:
  annual, sick, credit, comp, travel_comp, restored_annual, time_off_award, ppl,
  fmla, religious_comp, overtime, admin, lwop, military, court, excused, holiday,
  flex, other
```

### Enter leave with `add`

**Use 4 hours of annual leave** on 2026-03-10:

```powershell
use-or-lose add --year 2026 --date 2026-03-10 --category annual --used 4 --description "Medical appointment" --data-dir "C:\Users\alex\Use or Lose Practice"
```

```
Added transaction to 2026
```

Exactly one of `--earned`, `--used`, `--worked`, or `--adjusted` is required — one entry records one direction. The default status is **planned** and the default source is **manual**.

**Thirty minutes?** Hours are decimal: 30 minutes is `--used 0.5`. Fifteen minutes is `0.25`. Negative amounts are not accepted here; `set-day` (below) uses signs instead.

**Overtime worked:**

```powershell
use-or-lose add --year 2026 --date 2026-03-12 --category overtime --worked 3 --description "Release support" --data-dir "C:\Users\alex\Use or Lose Practice"
```

**Saving a future date** creates a **planned** entry: it appears in projections and forecasts but does not claim the leave was taken. When the actual hours are known, update the same entry (`correct`, below) — the forecast changes the moment you do.

### `set-day` — authoritatively set one day

When you know the full picture for a day, `set-day` replaces that day's active entries for the categories you name:

```powershell
use-or-lose set-day --date 2026-07-08 --annual -5 --credit 2 --authoritative --json --data-dir "C:\Users\alex\Use or Lose Practice"
```

Positive values are **earned or worked**; negative values are **used**; zero clears the active value for that category while keeping the day's other entries. `--authoritative` is required — this command intentionally *replaces*, so the flag makes the intent explicit. This is the command the Calendar app uses under the hood for its day editor.

### Find and read entries with `list`

```powershell
use-or-lose list --year 2026 --data-dir "C:\Users\alex\Use or Lose Practice"
```

The list shows every active transaction for the year: date, category, direction, hours, status, and description. Automatic accrual rows appear as `reconciled` entries like `Automatic annual leave accrual for pay period 5`.

**Transaction IDs** are hidden in the plain list to keep it readable. When you need to identify one entry exactly — for `correct` or `void` — add `--show-transaction-ids`:

```powershell
use-or-lose list --year 2026 --show-transaction-ids --data-dir "C:\Users\alex\Use or Lose Practice"
```

### Correct one entry with `correct`

When the actual hours are known — say the appointment was only 3.5 hours, not 4 — correct the entry **in place**. It keeps its ID and history; only the final value changes:

```powershell
use-or-lose correct --id 20260310-001 --hours 3.5 --reason "Only used 3.5 hours" --json --data-dir "C:\Users\alex\Use or Lose Practice"
```

There is also a search form: `correct --search-date 2026-03-10 --search-type annual --hours 3.5 --reason "..."`. If more than one entry matches, the command refuses and asks you to choose with `--id`.

### Delete an entry with `void`

The `void` name is kept for compatibility with existing scripts; it deletes the transaction:

```powershell
use-or-lose void --id 20260310-002 --reason "Entered in error" --data-dir "C:\Users\alex\Use or Lose Practice"
```

Use `void` only for entries that should never have existed. To change hours, prefer `correct` — a correction keeps the audit trail of what changed and why.

### Reconcile one entry with your pay statement

When a pay period closes and your statement shows the real hours, `reconcile` sets the active transaction for that date, category and direction to the requested hours — adding one if none exists, updating exactly one in place otherwise:

```powershell
use-or-lose reconcile --date 2026-03-10 --category annual --direction used --hours 3.5 --reason "Pay period 5 statement" --status reconciled --data-dir "C:\Users\alex\Use or Lose Practice"
```

If several entries could match, run it again with `--id` to choose the exact transaction. The entry then carries `status=reconciled`, meaning **you checked it against a pay statement** — visible in `list` and in reports.

### When to use which command

| You want to | Use | Why |
| --- | --- | --- |
| Enter new leave, earnings, or overtime | `add` | One entry, one direction, keeps everything else |
| Set a whole day authoritatively | `set-day` | Replaces that day's active values for the named categories |
| Fix the hours of one existing entry | `correct` | In-place update, ID and history kept |
| Match one entry to the pay statement | `reconcile` | Updates in place (or adds) and marks it reconciled |
| Remove an entry entered in error | `void` | Deletes; use sparingly |

### `--authoritative` and `--json` on writes

- `add --authoritative` removes existing transactions with the same date, category and direction **before** adding the new one — a replacement, not an addition. The result reports any replaced IDs.
- `add --json` (and the other write commands) return machine-readable results, including the new transaction ID — the same values `list --show-transaction-ids` would show later.

**Verify after every write.** The command's success line is step one; step two is reading the result back — `list`, `activity`, or a dated `balance` — and confirming the expected entry and total. Every modifying command creates a timestamped backup of the affected JSON file first and writes atomically, so a failed or interrupted write leaves the previous state intact.

### Recover from the common mistakes

- **Rejected input** — the command prints what was wrong (an unknown category, two directions at once, a negative hours value). Correct only that and retry; nothing was written.
- **Two entries where you wanted one** — look them up with `list --show-transaction-ids`, `correct` the right one, `void` the accidental one.
- **A future `planned` entry still affects a displayed balance** — that is expected: projections include planned future entries. Update or remove the entry and re-read the forecast.
- **Statuses in reports** — `planned`/`requested` rows for future dates participate in projections; only effective past usage (worked, submitted, certified, reconciled) counts as confirmed. A planned row does not prove leave was taken.

## 4. Read balances and produce reports

Everything you enter leads to the number that matters: **the balance through a date you choose**.

### Today's balance

```powershell
use-or-lose balance --data-dir "C:\Users\alex\Use or Lose Practice"
```

With no `--year` and no `--as-of`, the year is inferred from today and the balance is computed through today. Each category prints its hours:

```
Balances for 2026 as of 2026-07-01:
  annual: 188.50
  sick: 228.00
  comp: 20.00
  credit: 5.00
  overtime: 3.00
  travel_comp: 40.00
```

**Read the example:** annual is 120 opening + 12 accruals of 6 (72) − 3.5 used = **188.50**. Sick is 180 + 12 × 4 = **228.00**. Overtime 3.00 is the 3 worked hours. Categories with nothing show `0.00` — a blank is not used here; zero is a real value.

### A dated balance

Add `--as-of` to compute the balance through any date:

```powershell
use-or-lose balance --year 2026 --as-of 2026-01-10 --data-dir "C:\Users\alex\Use or Lose Practice"
use-or-lose balance --year 2026 --as-of 2026-06-01 --data-dir "C:\Users\alex\Use or Lose Practice"
```

`--as-of leave-year-end` gives the closing-date view. The year and date must agree with the year's bounds (`years` lists them); a date in early January usually belongs to the previous leave year.

### Project forward

`--project-to` (or the older spelling `--project`, kept for compatibility) adds the automatic annual and sick accruals that will post between today and the target date — the "if nothing else changes" number:

```powershell
use-or-lose balance --year 2026 --project-to leave-year-end --data-dir "C:\Users\alex\Use or Lose Practice"
```

The projected result includes future accruals and your existing planned entries. It is a forecast, not a promise: **actual** results stop at today, **projected** results extend the same ledger through the target date.

### The use-or-lose number

```powershell
use-or-lose use-or-lose --year 2026 --data-dir "C:\Users\alex\Use or Lose Practice"
```

This shows the year-end picture for annual leave: how much you are projected to carry over, how much stays available, and how much you stand to **lose** above the 240-hour carryover cap — the number the product is named for. (The compatibility spelling `use-or-loose` runs the same report.)

### Pay-period reports

```powershell
use-or-lose pay-period --year 2026 --date 2026-03-10 --data-dir "C:\Users\alex\Use or Lose Practice"
```

```
Pay period 5 (2026-03-08 to 2026-03-21)

Pay period totals:
  annual: earned=6.00 used=3.50 net=2.50
  overtime: worked=3.00 net=3.00
  sick: earned=4.00 used=0.00 net=4.00

Balances at end of pay period 5:
  annual: 146.50
  sick: 200.00
```

`--daily` adds a day-by-day breakdown. `pay-periods` prints the same table for every period in the year; `month --year 2026 --month 3` shows one calendar month with its entries, holidays, pay days, pay-period ends and totals; `activity --year 2026 --date 2026-03-10` shows one day's earned/used/net per category.

### Compare with your pay statement

After a pay period closes, check the ledger against the statement **before** you trust it.

![Sample statement and ledger amounts before and after a correction](media/first-pay-period.png)

*The practice statement and ledger agree after correcting the one differing entry.*

1. Open the statement for the closed period and find the same leave category, the same closing date, and the earned/used hours.
2. Run `pay-period` for a date inside that period and read the `totals` and `Balances at end of pay period N`.
3. If they differ, check in order: **which folder** did the command use (the `--data-dir` you passed, or the default); the **opening balance** (`balance --as-of` the day before the year start); the period's **earned** rows (automatic accrual versus a manual earning); the period's **used** rows (`list` for that date range); and whether an entry is **duplicated, missing, misdated, or in the wrong category**.
4. Trace a mismatch to the specific entry (`list` shows the rows), correct it (`correct` or `reconcile`), and re-run the report. The example above: statement says 3.5 used; the ledger had a 4.0 entry; `correct --id 20260310-001 --hours 3.5` makes both sides read 3.50.
5. If the ledger now matches the statement, you are done. If the ledger matches your records but the *statement* still differs, take it to your agency — that is an entitlement or payroll question, not a ledger question.

When a mismatch traces back to the **opening balance**, correct the opening explicitly (`starting-balance set`, [Chapter 5](#5-close-a-year-and-maintain-balances)) rather than entering compensating entries. For prior-year effects, review carryover ([Chapter 5](#5-close-a-year-and-maintain-balances)). For a dated statement adjustment the ledger simply cannot express as entries, use `force-balance` ([Chapter 5](#5-close-a-year-and-maintain-balances)).

### Expiring leave

```powershell
use-or-lose expirations --year 2026 --data-dir "C:\Users\alex\Use or Lose Practice"
```

For each earned expiring lot, this shows the remaining hours, the expiration date (the **inclusive last eligible use date**), the pay periods remaining, and the hours per period needed to use it up. Use is linked FIFO to the earliest expiration. An eligible extension is recorded with `expiration-extend` ([Chapter 5](#5-close-a-year-and-maintain-balances)).

### Compare categories across years

```powershell
use-or-lose compare-leave-balances --category annual --data-dir "C:\Users\alex\Use or Lose Practice"
```

This places one category's balance side by side across every year in the folder — useful for "how does this year compare with last year?" questions once two years exist.

### Reports from the terminal (optional)

The packaged chart companions and the month-report graphic run as standalone commands with their own windows:

```powershell
AnnualLeaveChartForTheYear --year 2026 --data-dir "C:\Users\alex\Use or Lose Practice"
UseOrLoseMonthReportGraphic --year 2026 --month 3 --data-dir "C:\Users\alex\Use or Lose Practice"
```

`AnnualLeaveChartForTheYear`, `SickLeaveChartForTheYear`, `CreditHoursChartForTheYear`, `CompTimeChartForTheYear`, `TravelCompChartForTheYear` and `TimeOffAwardChartForTheYear` chart one category across the year. The `...YearlyComparison` companions (`AnnualLeaveYearlyComparison`, `SickLeaveYearlyComparison`, `CreditHoursYearlyComparison`, `CompTimeYearlyComparison`, `TravelCompYearlyComparison`, `TimeOffAwardYearlyComparison`, `OvertimeYearlyComparison`) compare the same category across two leave years. Each command's full syntax is in the [command reference](Operator-Manual-CLI-Command-Reference). The Desktop manual covers the same charts from the menu ([Desktop — Analyze, compare, and plan](Operator-Manual-Desktop#6-analyze-compare-and-plan)).

### Reading warnings, exit codes, and unavailable values

- **Warnings** print before or with the result and describe something you should review — for example `MISSING_LOT_PROVENANCE` for an opening without an earning date, or `STALE_CARRYOVER` when an earlier year changed after a later year was created. The result is still computed; the warning tells you what assumption it rests on.
- **A nonzero exit** means the command failed. The exit codes are stable:

| Exit code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | General error (file not found, etc.) |
| 2 | Syntax or usage error |
| 3 | JSON validation error |
| 4 | File read/write error |
| 8 | Rollover error |
| 9 | Holiday fetch/import/generation error |

- **An unavailable value** (for example FMLA capacity before you have reviewed your FMLA history) prints as `N/A` (or `null` in JSON) rather than a made-up number. Chapter 6 explains how to make it available.

## 5. Close a year and maintain balances

At year-end (or whenever the successor year should exist) you **carry over**, then keep the books in line as things change.

![Two timelines showing balance dates and expiration dates](media/date-and-expiration.png)

*Balance dates and lot deadlines: use the inclusive last eligible use date when reading expiring leave.*

### Preview, then apply, a carryover

Preview is genuinely read-only — it creates no files, not even a lock file:

```powershell
use-or-lose init --from-year 2026 --year 2027 --preview --json --data-dir "C:\Users\alex\Use or Lose Practice"
```

The preview lists `opening_balances`, the `categories`, every `adjustment` (cap reductions), the retained `lots`, `warnings`, and a `preview_fingerprint`. Check the cap reductions against the rules you expect — annual above 240 is reduced, credit above 24 is reduced, sick carries in full.

Apply the reviewed plan with the fingerprint:

```powershell
use-or-lose init --from-year 2026 --year 2027 --expected-fingerprint <PREVIEW_FINGERPRINT> --json --data-dir "C:\Users\alex\Use or Lose Practice"
```

Then verify the successor with `years` and a dated `balance`. (`rollover --from-year 2026 --to-year 2027` is the same create-only service under the older name, with `--preview` for the read-only pass.)

### When the source changes later: staleness and reconciliation

If you correct, void, or extend something in 2026 **after** 2027 was created, 2027's opening state may be stale. Reads of 2027 then compute the linked state in memory and mark it `STALE_CARRYOVER` — you see the recomputed truth, flagged for review. To make the stored files match:

```powershell
use-or-lose carryover-status --year 2027 --json --data-dir "C:\Users\alex\Use or Lose Practice"
```

`carryover-status` reports, read-only, which linked years are stale. To refresh them:

```powershell
use-or-lose carryover-reconcile --year 2027 --preview --json --data-dir "C:\Users\alex\Use or Lose Practice"
use-or-lose carryover-reconcile --year 2027 --expected-fingerprint <PREVIEW_FINGERPRINT> --json --data-dir "C:\Users\alex\Use or Lose Practice"
```

Reconciliation lists old versus new openings and lots, the affected years and every successor in the chain, and **preserves genuine transactions** you entered in the successor. Manual years are never silently linked or converted. If an interruption occurs mid-apply, a journal keeps the operation recoverable — run `carryover-reconcile --year 2027 --recover` before anything else.

**Common year-end failures and what they mean:**

| Symptom | Meaning and next step |
| --- | --- |
| `STALE_PREVIEW` | The source (or destination) changed between preview and apply. Preview again. |
| `DESTINATION_EXISTS` | The target year already exists. For a linked year, use `carryover-reconcile`, not re-creation. |
| `MISSING_SOURCE_YEAR` | The adjacent source year file is not in the folder. Restore it or use manual mode. |
| `SOURCE_NOT_CONTIGUOUS` / `UNSUPPORTED_PAY_PERIODS` | The schedules do not line up; check the actual year bounds with `years`. |
| `CONFLICTING_CARRYOVER` | Usage in the successor exceeds the corrected entitlement; resolve the conflicting entries explicitly. |
| `RECOVERY_REQUIRED` | A reconciliation was interrupted; run `--recover` with the same data directory. |

### Independent-year maintenance

For a manual year (or any year where a fix belongs in the opening itself), maintain the opening directly:

```powershell
use-or-lose starting-balance set --year 2026 --category annual --hours 118 --reason "Opening was 2 low per statement" --data-dir "C:\Users\alex\Use or Lose Practice"
```

This sets the opening for one category, keeping only the final value. Use it for **opening-balance corrections** — the fix the statement comparison in Chapter 4 points to when the opening itself was wrong.

### Change accrual from an effective date

When your accrual rate changes mid-year (a service milestone, for example):

```powershell
use-or-lose accrual-change --year 2026 --as-of 2026-07-12 --category annual --hours 8 --reason "15-year service accrual" --data-dir "C:\Users\alex\Use or Lose Practice"
```

Future automatic accrual rows from that date forward move to the new rate, and the change is recorded in the year's `accrual_rate_changes`. Annual and sick are the only categories with automatic accrual.

### Force a balance with an auditable adjustment

When the statement says your balance is simply a different number on a date, and you cannot express the difference as entries (a lost statement, an inherited discrepancy), record a dated adjustment:

```powershell
use-or-lose force-balance --date 2026-06-01 --category annual --hours 190 --comment "Statement balance 2026-06-01, agency review" --data-dir "C:\Users\alex\Use or Lose Practice"
```

This adds an auditable increase or decrease so the category reads **exactly** that many hours on that date, and the adjustment remains in effect for all later balances. It is visible in `list` (`forced_increase` / `forced_decrease`) and in reports. **Use it sparingly and document it** — prefer tracing a mismatch to entries first (Chapter 4), because a forced balance hides rather than fixes the underlying difference.

### Extend an eligible expiration (with approval)

When your agency approves extending a lot's deadline:

```powershell
use-or-lose expiration-extend --id <TRANSACTION_ID> --new-date 2027-06-01 --reason "Approved extension per agency" --data-dir "C:\Users\alex\Use or Lose Practice"
```

Only lots whose category rule permits extensions can be extended. PPL cannot be extended, paid out, or disabled. The original deadline remains in the history; the extension is recorded with its reason.

### The missing original earning dates problem

Opening balances entered manually as plain numbers have **no original earning or expiration dates**, so expiration tracking cannot compute them (`MISSING_LOT_PROVENANCE`). To fix this properly, enter the original dated earning records as entries (for example the comp hours earned on their actual dates, `add --category comp --earned 20 --date <original earning date>`), then correct the opening with `starting-balance set` so the hours are not double-counted. Keep your agency records of earning and expiration dates — they are the only source for this.

## 6. Track Paid Parental Leave and FMLA

Use or Lose records employee-entered, agency-confirmed information. A displayed amount does **not** establish eligibility, approval, qualifying service, or an intermittent-use agreement — those come from your agency. It also does not track a return-to-work service obligation.

### Enter a PPL grant

The **earned transaction date is the qualifying event date** — the birth or placement date — because it starts the nonextendable 12-calendar-month use window:

```powershell
use-or-lose add --year 2026 --date 2026-09-01 --category ppl --earned 480 --description "Agency-confirmed entitlement" --data-dir "C:\Users\alex\Use or Lose Practice"
```

There is no automatic award: 480 hours is the standard full-time example, not a default. Enter the amount your agency confirmed.

### Enter PPL use

```powershell
use-or-lose add --year 2026 --date 2026-10-01 --category ppl --used 8 --data-dir "C:\Users\alex\Use or Lose Practice"
```

**PPL use consumes FMLA automatically** — exactly once, as a derived contribution. Enter manual FMLA **only** for additional non-PPL FMLA use:

```powershell
use-or-lose add --year 2026 --date 2026-10-15 --category fmla --used 8 --acknowledge-fmla-overlap --data-dir "C:\Users\alex\Use or Lose Practice"
```

A same-day manual FMLA entry alongside PPL requires `--acknowledge-fmla-overlap` to confirm the FMLA hours are *additional* non-PPL use, not a mirror of the PPL hours. Eight PPL hours plus eight additional FMLA hours produce a **−16** FMLA tracker and eight physical PPL absence hours. Standalone FMLA adds no physical absence; record the underlying annual/sick/LWOP entry separately when the absence itself should appear.

**FMLA is a usage tracker, not paid leave.** Its period begins with first actual use, independently of the PPL grant date or the leave year. A new leave year does not reset it. Positive FMLA values are refused.

### Read the windows and limits

```powershell
use-or-lose balance --year 2027 --as-of 2027-03-01 --json --data-dir "C:\Users\alex\Use or Lose Practice"
use-or-lose expirations --year 2027 --category ppl --json --data-dir "C:\Users\alex\Use or Lose Practice"
```

The `parental` report inside these JSON results exposes PPL windows (grant, year and ID; recorded and future use; scheduled hours; potential unused loss; the exact last eligible and first ineligible dates) and FMLA periods (workweek/hour limits, explicit and PPL-derived contributions, status, capacity and coverage warnings). A September 1, 2026 grant is usable through August 31, 2027; unused hours become unavailable September 1, 2027.

**The limit is twelve administrative workweeks** — normally 480 hours for a 40-hour week. A four-day, ten-hour tour is still 480; five ten-hour days is 600. The configured workday, lunch and workdays determine the conversion, or an agency-confirmed `rules.fmla.weekly_hours` overrides it. Changing your tour converts **remaining** workweeks, preserving recorded hours.

### FMLA capacity: N/A until history is reviewed

FMLA remaining capacity shows **N/A** until the period origin and all relevant usage (including earlier-year use) have been reviewed and recorded. That review is recorded in `config.json` as `rules.fmla.history_complete_from`; leave it null when unsure. Without it, reports show `history_status=incomplete`, `remaining_hours=null`, `ppl_usable_hours=null`, and the negative balance still describes recorded usage. Missing linked source-year files stop the query with `MISSING_SOURCE_YEAR` rather than substituting a full unused entitlement. **Provisional versus confirmed:** future and unresolved rows participate in labeled provisional planning periods; confirmed numbers use only effective past usage (worked, submitted, certified, reconciled). A `planned` row does not prove leave was taken — reconcile actual usage to confirm it.

Detailed behavior, alternate schedules, overlaps and audit fields: the [PPL/FMLA guide](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/PARENTAL_LEAVE.md) and the [Desktop manual's parental chapter](Operator-Manual-Desktop#5-track-parental-leave-and-fmla). Policy sources: [OPM PPL](https://www.opm.gov/policy-data-oversight/pay-leave/leave-administration/fact-sheets/paid-parental-leave/) · [OPM FMLA](https://www.opm.gov/policy-data-oversight/pay-leave/leave-administration/fact-sheets/family-and-medical-leave/).

## 7. Maintain, back up, and move data

Your ledger is a folder of JSON files. This chapter covers keeping a portable copy, restoring it, importing agency reports, and the checks.

`export-data` and `import-data` accept the optional `--data-dir` like every other command. Leave it out and they use your default folder. Include it to back up from, or restore into, a specific folder — and repeat it on every command for that folder, because the argument applies to one command only.

![Diagram of manual export and restore into a second folder](media/backup-and-restore.png)

*Export a portable archive, restore or import it on the destination, and verify a known balance.*

### Export a backup

```powershell
use-or-lose export-data --output "C:\Users\alex\Backups\useorlose_backup_2026-12-04.json" --data-dir "C:\Users\alex\Use or Lose Practice"
```

One portable archive holds your config, every leave year, and the holiday cache. Save it somewhere **outside** the data directory (a separate drive or cloud folder), and name it so you recognize it later. This archive is the thing that travels between computers, and between desktop and Android — see the shared transfer notes below.

### Restore to an empty store

Point at a fresh data directory and import the archive:

```powershell
use-or-lose import-data --input "C:\Users\alex\Backups\useorlose_backup_2026-12-04.json" --data-dir "C:\Users\alex\Use or Lose Restored" --json
```

Then verify: `years` shows the expected years, and `balance --as-of <known date>` shows the known value.

### Merge or overwrite into an existing store

Into a folder that already has data, **preview first**. The preview performs no writes:

```powershell
use-or-lose import-data --input "C:\Users\alex\Backups\useorlose_backup_2026-12-04.json" --merge --dry-run --json --data-dir "C:\Users\alex\Use or Lose Practice"
```

The preview reports `status`, `affected_years`, `changes`, `warnings` and `conflicts`, plus a `preview_fingerprint`. Merge combines the archive with the existing store and **stops on conflicting accounting**; the preview names the affected year and date. A ready preview exits 0; a conflict exits 2 and preserves both copies.

Apply the reviewed merge with the fingerprint:

```powershell
use-or-lose import-data --input "C:\Users\alex\Backups\useorlose_backup_2026-12-04.json" --merge --expected-fingerprint <PREVIEW_FINGERPRINT> --json --data-dir "C:\Users\alex\Use or Lose Practice"
```

`--overwrite` replaces only the files the backup includes — review it the same way, with a dry run first, and keep a separate copy of the current store before applying. Use or Lose keeps pre-replacement copies in the store's `backups/` directory.

**Interrupted import?** If the app reports `RECOVERY_REQUIRED`, run `use-or-lose import-data --recover` with the same data directory to restore the previous complete store. Missing backup → exit 1; unreadable JSON → exit 3.

### Validate the store

```powershell
use-or-lose validate --data-dir "C:\Users\alex\Use or Lose Practice"
```

`validate` checks the leave-year JSON files and reports issues. Review the findings, then apply fixes explicitly:

```powershell
use-or-lose validate --data-dir "C:\Users\alex\Use or Lose Practice" --apply
```

The fixes it can make are the safe, diagnosed repairs (for example removing legacy duplicated opening rows). Anything it cannot safely repair, it reports instead. Even when fixes are applied, a validation that found issues exits 2 — read the output, do not assume success from the exit alone.

### Holidays

The ledger keeps a federal holiday cache per year, created with `init`. Manage it explicitly:

```powershell
use-or-lose holidays --action generate --year 2026 --data-dir "C:\Users\alex\Use or Lose Practice"
use-or-lose holidays --action list --year 2026 --data-dir "C:\Users\alex\Use or Lose Practice"
use-or-lose holidays --action import-ics --year 2026 --file "C:\Users\alex\Downloads\opm-holidays.ics" --data-dir "C:\Users\alex\Use or Lose Practice"
```

`--action generate` builds the cache from the bundled federal holiday rules; `--action import-ics` loads a calendar file you provide, such as the OPM holiday `.ics`.

### Import an FRC-E WMS HTTP Leave Report (optional)

If your agency gives you the FRC-E WMS HTTP Leave Report as an HTML file, it can fill in matching transactions for a leave year:

```powershell
use-or-lose import-wms-http --input "C:\Users\alex\Downloads\WMS-Leave-Report.html" --data-dir "C:\Users\alex\Use or Lose Practice"
```

Choose the saved HTML file from the report site, run the import, and **check which matching entries change**: the importer replaces matching leave transactions in the target year, preserves your existing automatic accruals, and leaves other categories untouched. Review the result with `list` before trusting it. The Desktop manual walks through the same import with its preview dialog ([Desktop — Record and review a day](Operator-Manual-Desktop#3-record-and-review-a-day)).

### Moving between devices and apps (the shared story)

The CLI and the desktop apps can use the same local desktop data directory — there is nothing to sync between them, because they are one folder. A phone keeps a **separate private copy**. To move data: **export or share a backup file**, then **restore or import it on the destination**, choosing and confirming the merge or overwrite there. After a transfer, the two copies are independent — edits on one side stay there until the next transfer.

- **A whole backup** (from `export-data`) is the primary way to move everything.
- **A single-year backup** is narrower: it carries one leave year, and a linked year can also require its **source years** — bring them too.
- **A PDF, PNG, or printed report shows results.** The portable **JSON archive carries restorable data.** A chat summary is for reading; a backup file is for restoring.

Worked example: you have 2026 and 2027 (linked) in the practice folder, with a known balance of annual **188.50 as of 2026-07-01**. You export the backup, copy it to the new computer, restore into a fresh folder, and check `years` shows both years and the balance on 2026-07-01 still reads 188.50. On the new computer you also enter a new entry for 2026-08-01. The old computer does not learn about it — the copies have diverged until the next transfer. If instead you restore the *old* backup onto the new computer again, the preview shows what would be added, replaced, or preserved — keep an independent copy of the current ledger, and cancel if the conflict needs thought. Replacing a computer: save a backup somewhere independent (a drive or cloud) **before** updating, resetting, or uninstalling anything. Use a recognizable file name and a save location you can find again from the destination's file manager.

The Desktop and Android manuals have the same transfer path from their own starting points ([Desktop — Chapter 7](Operator-Manual-Desktop#7-export-a-report-and-protect-your-ledger), [Android — Chapter 7](Operator-Manual-Android#7-back-up-restore-or-move-a-ledger)).

## 8. Optional JSON and scripting

You can skip this chapter — everything above works without it. JSON output helps when a script or assistant needs to read results precisely.

### A worked read-only example

```powershell
use-or-lose balance --year 2026 --as-of 2026-07-01 --json --data-dir "C:\Users\alex\Use or Lose Practice"
```

The JSON document contains the same numbers as the table, as named fields — for example `"balances": {"annual": 188.5, ...}` — plus accrual posting details. Parsing it in a script:

```python
import json, subprocess

result = subprocess.run(
    ["use-or-lose", "balance", "--year", "2026", "--as-of", "2026-07-01", "--json",
     "--data-dir", "/home/alex/Use or Lose Practice"],
    capture_output=True, text=True,
)

if result.returncode != 0:
    raise SystemExit(f"use-or-lose failed: {result.stderr.strip()}")
payload = json.loads(result.stdout)
print(payload["balances"]["annual"])
```

The **exit check comes first**: exit 0 means a readable JSON document on stdout; any nonzero exit means the command failed and the output is not a result to parse. JSON mode prints plain (unformatted Rich) output, so tools like `jq` or Python's `json` module consume it directly:

```bash
use-or-lose balance --year 2026 --as-of 2026-07-01 --json --data-dir "/home/alex/Use or Lose Practice" | jq '.balances.annual'
```

Every command that accepts `--json` is listed in the [command reference](Operator-Manual-CLI-Command-Reference); the JSON field reference lives there too. New fields may be added in later versions — scripts should ignore unknown fields. If you want an AI assistant or another MCP client to talk to Use or Lose instead of writing scripts yourself, that is the [MCP Operator Manual](Operator-Manual-MCP).

## 9. Troubleshoot

Start with checks that **preserve your records**, then narrow down. Never delete a data folder or a backup while investigating.

### The command cannot be found

`use-or-lose` not recognized → the package is not on the PATH (see [Chapter 1](#1-install-launch-and-choose-a-ledger)). Reopen the terminal after installing; on Linux check `/usr/local/bin` is in the PATH. **Safe retry:** run `use-or-lose --version` again.

### "My balance looks wrong"

Run the Chapter 4 statement comparison in order: folder → opening balance → accrual → entries → duplicates/missing/misdated/miscategorized. The single most common cause is using the **default folder** when your records live in a `--data-dir` folder (or vice versa) — `years` on both folders shows which one has your data. Then check the opening values with `balance --as-of <day before year start>`; an error there propagates to every later date.

### The app opens with no years, or the wrong year

`years` lists what the selected folder contains. No output → the folder is empty or not the one with your data. A year that seems wrong for a January date → January dates near the boundary belong to the previous leave year; check the printed bounds.

### A change was rejected

Read the error: usage errors (exit 2) name the offending input; validation errors (exit 3) name the file problem. **Nothing was written** for a rejected command. Fix the input and retry. `STALE_PREVIEW` / `STALE_CARRYOVER` mean "preview again" — the underlying data changed since the plan was reviewed.

### A backup cannot be found, or a restore stops

- Missing backup file → exit 1: the path is wrong or the file was moved. Find the saved copy (a recognizable name, outside the data folder).
- Unreadable file → exit 3: it is not a valid Use or Lose archive; use another copy.
- Interrupted restore → `RECOVERY_REQUIRED`: run `import-data --recover` with the same data directory before anything else.
- After any restore, **verify the recovered year and a known dated balance** before entering new data.

### Transaction or validation errors

`validate` reports file-level problems read-only; apply fixes only after reading them. A transaction error names the entry; look it up with `list --show-transaction-ids`, `correct` it, or `void` it.

### Carryover problems

Use the [Chapter 5 table](#5-close-a-year-and-maintain-balances): `DESTINATION_EXISTS` → reconcile, not recreate; `MISSING_SOURCE_YEAR` → restore the source; schedule errors → check `years` bounds; `RECOVERY_REQUIRED` → `--recover` first.

### Nothing helps — get help

If you worked through the checks above and are still stuck, there is a good chance you found a **bug**. Report it on the project's issue tracker so it can be fixed:

1. Open the **Issues** page: [github.com/joshua-guthrie/use-or-lose/issues](https://github.com/joshua-guthrie/use-or-lose/issues).
2. Click **New issue** and give it a short title that names the symptom (for example "balance exits with code 2 on Windows 11").
3. In the description, include:
   - the **version** (`use-or-lose --version`) and your **operating system** (Windows or Linux, and its version);
   - the **exact commands** you ran and the **exact error wording** — copy and paste them, do not retype from memory;
   - the **steps** that led to the problem, in order;
   - **what you expected** and **what you saw**;
   - **sample or redacted data** that reproduces the problem — never your real pay statements, personal comments, identifying screenshots, or full backups.
4. Submit, and answer any follow-up questions.

If you are not sure whether something is a bug, report it anyway — a report with those details is far more likely to be fixed quickly. For schedule, entitlement, or payroll questions, contact your agency — those are not app issues.

## 10. Command reference

The complete syntax for every command — every option, default, exit code, JSON field, and worked example — lives on its own page:

**[CLI command reference](Operator-Manual-CLI-Command-Reference)**

It is the maintained source for operator command syntax, with an alphabetical index of every command path and alias (including `use-or-loose`), and links back to the walkthroughs in this manual. The administrator track documents the underlying files: [JSON file definitions](Admin-Manual-JSON-File-Definitions) for the datastore and backup archive schemas.
