# Windows and Linux Desktop Applications Operator Manual

**This manual is for** someone running the desktop apps: **Use or Lose Calendar** (records and edits leave), **Use or Lose Analytics** (analyzes ledger data), and the included **chart companions**. It describes the supported Windows and Linux release, **Use or Lose 1.1.1**. One shared walkthrough covers both operating systems; separate Windows and Linux steps appear wherever installation, launch, permissions, data paths, file selection, printing, or recovery differ.

**First successful task:** install the suite, launch Calendar, set up or restore a leave year, enter leave for one day, and find today's balance. That path is Chapters 1–3.

**Where to get help:** each chapter ends with its common problems and the safe way back; [Chapter 8](#8-customize-and-troubleshoot) groups symptoms by cause. The Calendar's built-in help is **Help > Help Contents**; the project support route is the [official project website](https://www.westmouthbay.com/UseOrLose-application/). For schedule, entitlement, or payroll questions, ask **your agency** — these apps record and check what you enter; they do not decide eligibility.

**Other manuals:** [CLI Operator Manual](Operator-Manual-CLI) (terminal commands, including the complete [command reference](Operator-Manual-CLI-Command-Reference)) · [Android (in development)](Operator-Manual-Android) · [MCP (AI assistants)](Operator-Manual-MCP). Installation internals and file locations: [Software Administrator Manual](Admin-Manual-Installation).

**Words used in this manual** (leave year, pay period, balance date, leave category, accrual, carryover, expiration, planned vs. recorded activity, reconciliation) are defined in the [CLI Operator Manual's glossary](Operator-Manual-CLI#words-used-throughout-this-manual); the four manuals share those definitions.

## 1. Install and open the suite

### Windows

1. Download the current stable installer, `UseOrLose-Setup-1.1.1-Windows-x64.exe`, from the [latest release](https://github.com/joshua-guthrie/use-or-lose/releases/latest).
2. Run the wizard and accept the defaults. It installs into `C:\Program Files\UseOrLose`, registers the apps in Windows Installed Apps, creates a **Use or Lose** Start menu folder, and offers an optional desktop shortcut.
3. If Microsoft SmartScreen warns about an unrecognized publisher, that is expected — the installer is not code-signed. Choose the option to run it.
4. Open the Start menu, choose the **Use or Lose** folder, and launch **Use or Lose Calendar**.

### Linux (Ubuntu 22.04+ or Debian 12+)

In a terminal, run the one-line installer:

```bash
curl -fsSL https://raw.githubusercontent.com/joshua-guthrie/use-or-lose/master/installer/linux/install.sh | bash
```

It downloads the official archive, verifies its checksum, installs the suite under `/opt/use-or-lose`, and links the commands in `/usr/local/bin`. Launch Calendar from your desktop menu, or in a terminal:

```bash
UseOrLoseCalendar
```

### Check the installed version

In Calendar, choose **Help > About Use or Lose Calendar** — it shows the build version, which should read **1.1.1**. In a terminal, `use-or-lose --version` prints the backend version; the desktop apps and the CLI ship together and should agree. **Help > Check for Updates...** compares your build with the latest published installer.

### Where your data lives

The desktop apps use the same data directory as the CLI — one folder for everything:

| Platform | Default location |
| --- | --- |
| Linux | `~/.local/share/use-or-lose` |
| Windows | `%LOCALAPPDATA%\use-or-lose` |

Preferences can point Calendar at a different backend executable or data directory (see [Chapter 8](#8-customize-and-troubleshoot)). **Before trusting results, confirm the app is using the intended ledger** — Calendar's **Preferences** shows the backend path and data directory, and the title of a restored or imported result always states which folder it came from.

### Upgrading

Upgrading or uninstalling removes application files only — your data folder is untouched. Keep a verified backup before a big change (see [Chapter 7](#7-export-a-report-and-protect-your-ledger)), and update to the newest release before reporting a problem. Administrator install details: [Admin manual — Installation](Admin-Manual-Installation).

## 2. First leave year and Calendar tour

Calendar is the month grid where you read and edit leave. At launch, if no leave year exists for the displayed month, Calendar offers **Start New Leave Year** (File > New Leave Year...).

![Flowchart of new year setup and backup import](media/desktop-first-use.png)

*Choose a new year or open a saved archive, review the input, and check a dated balance.*

### Start with manual balances

1. Choose **File > New Leave Year...**. Select **Manual Starting Balances** with **No Previous Leave Year**.
2. Enter the leave year (for example **2026**), its **start date** (the first day of pay period 1 — OPM 2026 starts **2026-01-11**), the annual accrual rate (default **6** hours per period), and your opening balances for the categories you track (annual, sick, comp, credit, travel comp, and the others offered).
3. Review the dialog's note: previous-year balances, earned dates, lot history and expiration information will not be imported. **Cancel creates nothing.**
4. Confirm. Calendar asks the backend to create the year, then opens the month view.

Gather the opening numbers from a recent pay statement the same way the CLI manual describes ([Get your information ready](Operator-Manual-CLI#get-your-information-ready)); blank openings start at zero, and a comp or travel comp opening entered as a plain number has no earning date, so expiration tracking will warn about it until you record the original dated earnings (see [Chapter 4](#4-run-year-end-and-accounting-maintenance)).

### Or restore an existing backup

Choose **Tools > Import Use or Lose Data...**, select the backup JSON file, and review the dialog's **Merge** or **Replace** preview before applying. Full details: [Chapter 7](#7-export-a-report-and-protect-your-ledger).

### The Calendar tour

One full Calendar window holds:

- **Month navigation** — **Previous Month**, **Next Month**, **Today**, and **View > Select Month...**. The displayed month is independent of the balance date.
- **The month grid** — each day cell shows the day number and nonzero leave entries, plus markers for holidays, pay days, and pay-period endings. Zero values are intentionally not shown: a blank cell means zero (or nothing scheduled), not missing data.
- **Pay-period tables** — one table per pay period touching the displayed month, with the earned, used, and ending balance per leave category.
- **The balance card** — balances **as of today**, one row per category, computed from the ledger through today's date.
- **The balance date** — you can read a balance as of a different date than the displayed month; the year and balance-date controls are separate from the month grid. A January date near the year boundary belongs to the *previous* leave year (2026 runs through 2027-01-09).
- **Menus** — File (new/change leave year, refresh, print, preferences), View (navigation, marker toggles), Analysis (transactions, Analytics, charts), Tools (maintenance, data), Help.

![Calendar showing January 2026 with the dated balance table](media/desktop-calendar-jan-2026.png)

*The practice Calendar. The displayed month and the balance date serve different purposes. Click the image to enlarge.*

**Marker legend:** Help > Leave Abbreviations shows the day-cell abbreviations (A = Annual Leave, S = Sick Leave, PPL, FMLA, OT = Overtime, Comp, Cr = Credit Hours, TC = Travel Comp, RA = Restored Annual, and so on). The same dialog lists every category with its abbreviation.

![Choose balance date dialog with a date field](media/desktop-choose-balance-date.png)

*Use the balance date to match the statement's closing date.*

![Change leave year dialog with the practice year selected](media/desktop-change-leave-year.png)

*Change the active leave year when a different stored year contains the records you need.*

### The first task: enter leave and read the balance

Chapter 3 walks through a first entry end to end. After entering, check the **balance card** — the category you changed should reflect the new hours **as of today**, and the year-end estimate updates with it. Period balances (in the pay-period tables) and the year-end estimate are projections when they include future dates; they rest on the same ledger.

### Recover from the common first-run problems

- **Calendar opens with an empty grid or the wrong year** — the selected backend or data directory is not where your records are. Check **Preferences** for the paths, and see [Chapter 8](#8-customize-and-troubleshoot).
- **"Backend cannot be found"** — in packaged installs the apps expect to find the `use-or-lose` backend next to them. Reinstall, or set the correct path in **Preferences**.
- **A January date shows last year's data** — expected near the boundary; the year selector follows the leave-year bounds (`2026: 2026-01-11 to 2027-01-09`).

## 3. Record and review a day

### Enter leave on a day

1. In the month grid, click a day.
2. In the day editor, for each leave category you want to change, choose **Use** or **Earn** and enter positive hours (newly added rows default to Use). Thirty minutes is `0.5`.
3. Click the save control. Calendar asks the backend to set the day authoritatively, then **reloads the month from the backend** — what you see after saving is the ledger's answer, not the form's guess.

![Edit Day dialog on an empty practice date](media/desktop-day-empty.png)

*Inspect a date before entering your first hours.*

![Edit Day dialog with a sample annual leave entry](media/desktop-day-entry.png)

*The existing hours are shown before you save the day.*

A day with several entries can be opened again: the editor shows each category's current value, and you can add another category (such as earning 2 credit hours the same day you used 5 annual hours).

### Review before you replace

The day editor is **authoritative**: saving replaces that day's values for the categories shown. The review screen states what will change ("This will replace the current values for each listed leave category") **before** you confirm. Cancel writes nothing.

### Find and correct a specific entry

1. Choose **Analysis > View Leave Transactions...** to open the transaction list for the year.
2. Find the row for the entry you want — the list shows date, leave category, direction, hours, status, and description.
3. Correct an entry by choosing it and changing the hours (the entry keeps its identity and history; only the final value changes). Delete an entry only when it should never have existed. The CLI equivalents are `correct` and `void` — [CLI manual — Chapter 3](Operator-Manual-CLI#3-record-find-and-correct-activity).
4. Verify: the day cell, the transaction list, and the balance card should all agree with the correction.

### Compare a pay period with your pay statement

After a pay period closes:

![Diagram comparing a fictional annual-leave statement with the ledger](media/first-pay-period.png)

*Compare the same pay period and category. The example traces a one-hour difference to a single entry.*

1. Open the month containing the period end, and read the **pay-period table** for that period: earned, used, and ending balance per leave category.
2. Compare with the statement's numbers for the same category and closing date.
3. A mismatch? Check in order: the **folder** (Preferences), the **opening balance** (balance as of the day before the year start), the period's **earned and used rows** (transaction list), and whether an entry is **duplicated, missing, misdated, or in the wrong category**.
4. Fix the specific entry (correct it) and re-read the table.
5. If the ledger now matches the statement, done. If the ledger matches your records but the statement differs, take the statement to your agency.

### Import an FRC-E WMS HTTP Leave Report (optional)

If your agency provides the FRC-E WMS HTTP Leave Report as an HTML file:

1. Save the report HTML file somewhere you can find it.
2. Choose **Tools > Import From External App > FRC-E WMS HTTP Leave Report**.
3. Select the file. The importer **asks before replacing matching leave transactions** — review the matching-entry summary.
4. Confirm, then check the affected days and period totals. The importer preserves your existing automatic accruals and leaves other categories untouched. The CLI equivalent is `import-wms-http` ([command reference](Operator-Manual-CLI-Command-Reference#import-wms-http-frc-e-wms-html-report)).

### Recover from the common entry problems

- **I saved the wrong hours** — reopen the day and correct them, or correct the single entry from the transaction list. Nothing is lost; corrections keep the audit trail.
- **A `planned` entry still affects a displayed balance** — expected: future planned entries participate in projections. Update or remove the entry and re-read.
- **The save was rejected** — the dialog shows the backend's reason (an invalid category or hours value, for example). Fix that one thing and save again; nothing was written.

## 4. Run year-end and accounting maintenance

### Carryover setup for the adjacent year

1. Choose **File > New Leave Year...** and select **Carry Over From Previous Leave Year**. Calendar offers the adjacent predecessor it finds.
2. Review the preview: opening hours per category, **cap reductions** (annual above 240 hours is reduced, credit above 24, sick carries in full), the retained expiring lots with their earning dates and deadlines, and any warnings.
3. A changed selection invalidates the preview; preview again. Confirm to apply the reviewed plan.

![Flowchart of manual and linked year setup and later review](media/leave-year-transition.png)

*Choose an independent opening or review a carryover before applying it.*

### When the source year changes later

If you correct something in an earlier year after its successor exists, the successor's stored opening can go stale. Calendar surfaces the recomputed result with a staleness notice. Review and explicitly refresh with **Tools > Reconcile Carryover...** — the dialog previews the whole affected chain (old versus new openings and lots) before you apply. Genuine entries in the successor are preserved. The CLI equivalents are `carryover-status` and `carryover-reconcile` ([CLI manual — Chapter 5](Operator-Manual-CLI#5-close-a-year-and-maintain-balances)).

**Missing or stale source?** If the source year cannot be found, Calendar reports it rather than guessing; restore the source or keep the year independent. If the preview is stale, preview again — never apply a plan you have not just reviewed.

### Change Accrual

**Tools > Change Accrual...** — set the effective date and the new annual (or sick) accrual rate; from that date forward, automatic accrual rows use the new rate, and the change is recorded. Use it for a mid-year tier change (for example annual 4 → 6 after a service milestone).

![Change Annual Accrual dialog with effective date and rate](media/desktop-change-accrual.png)

*Select the date your annual accrual rate changes, then select the new rate.*

### Force Leave Balance

**Tools > Force Leave Balance...** — set a date, the leave category, and the exact hours the statement says the balance should read, plus a comment. The app records an auditable increase or decrease so the balance equals that number on that date, and the adjustment stays in effect for later dates. **Before and after:** read the balance before forcing, then re-read it after — it should read exactly the forced value. Use this only after tracing a mismatch to entries (Chapter 3) fails; it hides rather than fixes the underlying difference, so document it in the comment.

![Force Leave Balance form with date, category, total, and comment](media/desktop-force-balance.png)

*Enter the balance you want to see on the chosen date. The app records the difference as an adjustment.*

### Expiring Leave Status

**Tools > Expiring Leave Status...** — the expiring-lot dialog lists each earned expiring lot: original hours, remaining, the **last eligible use date** (inclusive), pay periods left, and the use rate needed to finish it. Extend an eligible lot only with agency approval; the extension records the old and new deadlines and the reason. PPL cannot be extended.

### Validate Data

**Tools > Validate Data** — a read-only check of the leave-year files. Review the findings before applying repairs; the optional fixes it offers are the safe, diagnosed ones. The CLI equivalent is `validate` ([CLI manual — Chapter 7](Operator-Manual-CLI#7-maintain-back-up-and-move-data)).

## 5. Track parental leave and FMLA

The apps record employee-entered, agency-confirmed information. A displayed amount does **not** establish eligibility, approval, qualifying service, or an intermittent-use agreement — confirm those with your agency.

![Timeline of PPL use and FMLA contributions across a year boundary](media/ppl-and-fmla.png)

*Review the two quantities separately and check whether the history is complete.*

### Enter a PPL grant

Open the qualifying date in the day editor, add **Paid Parental Leave (PPL)**, and switch the row to **Earn**. New Earn rows suggest the editable **480-hour** standard full-time example — enter the amount your agency confirmed instead if it differs. **The earned date is the qualifying event date** and starts the 12-calendar-month use window (a September 1, 2026 grant is usable through August 31, 2027).

### Enter PPL use and additional FMLA

Enter PPL **Use** on the days taken. **PPL use consumes FMLA automatically**, exactly once. Choose **Family and Medical Leave Act (FMLA)** only for **additional non-PPL FMLA use** — FMLA offers Use only, and same-day combinations ask you to acknowledge that the FMLA hours are additional, not a mirror of the PPL hours. FMLA is a usage tracker, not paid leave: record the underlying annual/sick/LWOP absence separately when the physical absence should appear.

### Read the windows and coverage

The balance status and expiration dialog show each PPL window's dates, scheduled use, source identity, potential loss, and the FMLA period and coverage warnings. **FMLA remaining capacity reads N/A until you have reviewed your FMLA history** (period origins and all relevant usage, including earlier years); until that review is recorded, the display shows `history_status=incomplete` and a negative usage tracker instead of a made-up remaining amount. Future or unresolved rows are labeled provisional; confirmed numbers use only effective past usage. The worked example and detailed rules are in the [CLI manual — Chapter 6](Operator-Manual-CLI#6-track-paid-parental-leave-and-fmla) and the [PPL/FMLA guide](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/PARENTAL_LEAVE.md).

## 6. Analyze, compare, and plan

### Open Analytics

Launch Analytics from **Analysis > Analytics...** in Calendar (it passes the same backend, leave year, font size and report folder), or directly as **Use Or Lose Analytics**. Analytics is **read-only** — it never edits your ledger. Pick the leave year, then choose a view:

| View | What it answers |
| --- | --- |
| **Summary** | Headline use, overtime, comp, credit, and data-quality totals for the year |
| **Seasonality** | Leave use and work patterns by month, weekday, or pay period |
| **Calendar Heatmap** | Activity by date — **Year at a Glance** (continuous week columns) or **Monthly Calendars** |
| **Overtime, Comp, and Credit** | Earned, used, paid out, forfeited, expired, and outstanding hours with monthly charts |
| **Cumulative Usage** | The running total of effective used hours for the selected categories across the year |

**Follow a displayed value to its entries:** double-click a table row to open the **supporting transactions** behind that number. Each report explains its leave categories, date range, and which entry statuses contribute to the total — future scheduled entries are included and labeled; denied, cancelled, and void rows are not. A no-data state is shown plainly rather than as an empty chart.

![Decision chart of Analytics views and their uses](media/choose-a-report.png)

*Use the view that answers your question and check the category, dates, and source entries.*

![Analytics Summary tab for the fictional 2026 ledger](media/desktop-analytics-summary.png)

*Start at Summary to review the selected year and its reported amounts. Click the image to enlarge.*

![Seasonality analysis controls and table](media/desktop-analytics-seasonality.png)

*Use the selector to choose how to group the leave entries. Click the image to enlarge.*

![Calendar Heatmap tab for the fictional ledger](media/desktop-analytics-heatmap.png)

*Read the heatmap legend and the selected date before interpreting a marked cell. Click the image to enlarge.*

![Overtime, Comp, and Credit view with monthly activity](media/desktop-analytics-overtime-comp-credit.png)

*Choose a view to see the relevant earning, using, or expiration activity. Click the image to enlarge.*

![Cumulative Usage tab with category selector](media/desktop-analytics-cumulative.png)

*Check the leave category and the selected year when comparing amounts. Click the image to enlarge.*

### Plan with the What-if Planner

Choose **Analysis > Planning > What-if Planner...**. The planner answers "what would my balance be if...?" **without ever writing to the ledger** — there is no Apply to Ledger.

1. Set the **cutoff** (defaults to today within the year's bounds) and the **horizon** (defaults to the actual leave-year end). Optional: a scenario name, a category, and a reserve in hours (a breach means a daily closing balance below the reserve).
2. Every eligible scheduled booking appears as a **Scheduled** row with the operation **Unchanged**. Set a row to **Remove** to omit it from the scenario, or **Replace** to substitute only its leave category (the original date and hours stay fixed).
3. **Add tentative use** adds extra use alongside existing bookings; a proposed row offers **Add** or **Remove**.
4. **Undo selected changes** deletes draft operations; **Reset all changes** clears operations while keeping the name, dates and reserves. Neither touches the ledger.
5. Read the shared result: the **Summary** and **Daily closing balances** tabs show the scenario's balance on the horizon date, the starting balance, the minimum balance and when it occurs. **A positive final balance can hide an earlier negative balance or reserve breach** — check the minimum, not just the horizon. Carryover, pre-cap annual balance, and prospective forfeiture appear only at the actual leave-year end.

**Open Chart** shows the planner's result with its supporting table and CSV, PNG, and PDF export. **Closing the planner discards the working draft** — export the scenario JSON (or the chart) first if you want to keep it. To make a real change, create or edit the ledger entry in Calendar or the CLI; the planner never writes.

### Category charts and yearly comparisons

- **Analysis > Leave Charts** opens the per-category chart companions (annual, sick, credit hours, comp time, travel comp, time-off award), each in its own window with **Save PNG**, **Save PDF**, and **Print**.
- **Analysis > Yearly Leave Comparison** opens the year-over-year comparison charts for the same categories plus overtime. Comparisons need **more than one leave year** in the selected folder; until then the menu is disabled.
- The same companions run standalone from a terminal (for example `AnnualLeaveChartForTheYear --year 2026`); their syntax is documented with the desktop tools in the [command reference](Operator-Manual-CLI-Command-Reference) notes.

Which one to open? "How is my annual leave trending this year?" → the annual chart. "How does this year compare with last?" → the yearly comparison. "What would taking next week off do to my balance?" → the What-if Planner.

## 7. Export a report and protect your ledger

Two different things, kept deliberately separate:

- **A report** (printout, PDF, PNG) **shows results.** It carries no restorable data.
- **A backup archive** (JSON from Export) **carries restorable data.** It is what moves between computers and between desktop and Android.

### Print and PDF

Calendar prints the month as a landscape report: **File > Print Preview...**, **File > Print Month...**, or **File > Save Month as PDF...**. Reports suppress zero values. The chart companions offer their own **Save PNG**, **Save PDF**, and **Print**. The PDF export folder is set in **Preferences** (see Chapter 8).

![January 2026 calendar report exported from the released report program](media/desktop-sample-month-report.png)

*This report is a visual record of the practice month. Keep a separate JSON archive for restoring the ledger. Click the image to enlarge.*

### Export a backup

**Tools > Export Use or Lose Data...** — choose a save location **outside** the data directory (a separate drive or cloud folder), with a recognizable file name. One JSON archive holds your config, every leave year, and the holiday cache. Save one **before** any major maintenance or device change.

### Restore or import

**Tools > Import Use or Lose Data...** offers a reviewed preview:

- **Merge** combines the archive with the current store and stops on conflicting accounting. The dialog previews what would be added, replaced, or preserved, and explains blocking conflicts before offering a separate **Replace** review.
- **Replace** explicitly replaces only the files included in the backup.
- A canceled or conflicted import writes nothing. Use or Lose keeps pre-replacement copies in the store's `backups/` folder.

![Flowchart of backup handoff, import options, and verification](media/backup-and-restore.png)

*Export a copy, review the destination's import, and check a known balance.*

After any import, **verify**: the year range should match, and a known dated balance should read the same as before the move. The same operations exist in the CLI (`export-data`, `import-data` with `--dry-run` previews, `--merge`, `--overwrite`, and `--recover` after an interrupted import): [CLI manual — Chapter 7](Operator-Manual-CLI#7-maintain-back-up-and-move-data).

### Move between devices (the shared story)

Desktop and CLI share one local folder — nothing to sync between them. A phone keeps its own private copy. To move data: **export** the backup file, get it to the destination (drive, cloud, USB), **import it there**, and confirm the merge/replace preview. After a transfer the two copies are independent — edits on one side stay there until the next transfer. Bring the whole backup for a full move; a single-year backup carries only that year, and a linked year can also require its source years. Replacing a computer: save a backup somewhere independent **before** updating, resetting, or uninstalling. The full worked example with a known dated balance and a conflicting edit is in the [CLI manual — Chapter 7](Operator-Manual-CLI#7-maintain-back-up-and-move-data).

## 8. Customize and troubleshoot

### Customize (File > Preferences...)

| Preference | What it changes |
| --- | --- |
| **Backend executable path** | Which `use-or-lose` binary Calendar uses for every read and write |
| **Data directory** | The folder the ledger lives in (leave blank for the platform default) |
| **First day of week** | The grid's week start |
| **Pay day offset from pay-period end** | Which day is highlighted as pay day (0–13 days after the period end) |
| **Show automatic accruals** | Whether accrual rows appear in day cells |
| **Enable holiday highlighting / pay-day highlighting / pay-period-end highlighting** | The three marker displays |
| **Calendar font size** | Text size in the grid and tables |
| **Print orientation** | Portrait or landscape for the month report |
| **PDF export folder** | Where PDFs are saved |
| **Software updates** | **Check for updates automatically** (startup and at most daily) vs. manual checks only via **Help > Check for Updates...** |
| **Expiration reminders (pay periods)** | Thresholds for expiration notices |

![Calendar Preferences with backend, data directory, and display options](media/desktop-preferences.png)

*Confirm which folder Calendar reads before comparing its results with another program. Click the image to enlarge.*

### Find which folder and backend the app uses

When a support step mentions "the data directory" or "the backend": open **Preferences** and read the two path fields. The backend is the `use-or-lose` executable (on Windows, `use-or-lose.exe` in the install folder); the data directory is your ledger folder. Calendar never writes ledger files itself — every read and write goes through that backend.

### Symptom → next action

| Symptom | Check first | Then |
| --- | --- | --- |
| Calendar opens empty / wrong year | Preferences → data directory and backend; `use-or-lose years --data-dir <folder>` in a terminal | Point Preferences at the right folder; reinstall if the backend is missing |
| Missing executable ("backend cannot be found") | Install folder intact? (`C:\Program Files\UseOrLose`, `/opt/use-or-lose`) | Reinstall; on Windows never point the backend at a `.bat`/`.cmd` file |
| Unexpected balance date | The balance card reads as of today; the month grid is separate | Check the year selector and the date you are comparing against |
| Mismatched stores (Calendar and CLI disagree) | Both must use the same backend and data directory | Compare `use-or-lose balance` against the balance card for the same folder |
| Yearly comparison menu disabled | It needs more than one leave year | Create/restore a second year |
| Import conflict | The import preview names the conflicting year and entry | Cancel; resolve the conflict (correct the entry), then re-import |
| Failed print or PDF export | The PDF folder from Preferences must exist and be writable | Check the folder, print again |
| A change was rejected | The dialog shows the backend's reason | Fix that input and retry; nothing was written |

### Get help

Report an app problem through the project support route with: the build version (**Help > About Use or Lose Calendar**), your operating system, the steps you took, and the exact wording of any error — using sample or redacted data. Keep real pay statements, personal comments, identifying screenshots, and full backups private. Administrator references: [File locations](Admin-Manual-File-Locations) for the data-directory layout, [Installation](Admin-Manual-Installation) for installer troubleshooting.
