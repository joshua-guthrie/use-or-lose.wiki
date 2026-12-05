# CLI command reference

**This page is the maintained source for `use-or-lose` command syntax**, part of the [CLI Operator Manual](Operator-Manual-CLI). It covers the supported Windows and Linux release, **Use or Lose 1.1.1**, including every public command group, executable subcommand, compatibility spelling, and option. Entries link back to the walkthrough chapters they support. The administrator track documents the underlying files: [JSON file definitions](Admin-Manual-JSON-File-Definitions).

## How to read this reference

- **Syntax notation:** `use-or-lose COMMAND [OPTIONS]` — uppercase words are placeholders you replace (`YEAR` = the year number, `YYYY-MM-DD` = a date, `HOURS` = decimal hours, `PATH` = a file or folder path). Square brackets are optional; `A | B` means choose one; `*` marks a required option in the per-command help blocks.
- **Dates** accept an ISO date such as `2026-03-10` or the keyword `today`. `balance` also accepts `leave-year-end` for `--as-of` and `--project-to`.
- **Hours** are decimal: 30 minutes is `0.5`, fifteen minutes is `0.25`.
- **Quoting:** on Linux, quote paths containing spaces with double quotes. On Windows PowerShell, use double quotes around the whole path: `--data-dir "C:\Users\alex\Use or Lose Practice"`. In Bash, backslash-escape `$` and `~` does not expand inside double quotes — prefer double quotes and literal paths.
- **`--data-dir PATH`** appears on nearly every command: it selects the data directory **for that command only**. Omitted, the platform default is used — Linux `~/.local/share/use-or-lose` (or `$XDG_DATA_HOME/use-or-lose`), Windows `%LOCALAPPDATA%\use-or-lose`. With `--data-dir`, that folder is used instead, and the default-store adoption check is bypassed. Repeat the argument on every command for a non-default folder, or data can end up in two places.
- **Safety:** all modifying operations create timestamped backups of JSON files before writing and write changes atomically. Reads and previews never write.
- **Exit codes:** `0` success · `1` general error · `2` syntax or usage error · `3` JSON validation error · `4` file read/write error · `8` rollover error · `9` holiday fetch/import/generation error.

## Alphabetical index of command paths and aliases

| Command path | Purpose | Canonical entry |
| --- | --- | --- |
| [`accrual-change`](#accrual-change-change-automatic-accrual-from-a-date) | Change automatic annual/sick accrual from a date | [CLI manual — Chapter 5](Operator-Manual-CLI#5-close-a-year-and-maintain-balances) |
| [`activity`](#activity-one-day) | One day's earned/used/net per category | [CLI manual — Chapter 4](Operator-Manual-CLI#4-read-balances-and-produce-reports) |
| [`add`](#add-add-a-transaction) | Add a transaction | [CLI manual — Chapter 3](Operator-Manual-CLI#3-record-find-and-correct-activity) |
| [`balance`](#balance-balances-from-the-ledger) | Balances calculated from the ledger | [CLI manual — Chapter 4](Operator-Manual-CLI#4-read-balances-and-produce-reports) |
| [`carryover-reconcile`](#carryover-reconcile-refresh-generated-carryovers) | Refresh generated carryovers across successors | [CLI manual — Chapter 5](Operator-Manual-CLI#5-close-a-year-and-maintain-balances) |
| [`carryover-status`](#carryover-status-staleness-read-only) | Read-only staleness for linked years | [CLI manual — Chapter 5](Operator-Manual-CLI#5-close-a-year-and-maintain-balances) |
| [`check-for-updates`](#check-for-updates) | Compare installed and published builds | [CLI manual — Chapter 1](Operator-Manual-CLI#1-install-launch-and-choose-a-ledger) |
| [`compare-leave-balances`](#compare-leave-balances-one-category-across-years) | One category across every year | [CLI manual — Chapter 4](Operator-Manual-CLI#4-read-balances-and-produce-reports) |
| [`correct`](#correct-update-a-transaction-in-place) | Update a transaction in place | [CLI manual — Chapter 3](Operator-Manual-CLI#3-record-find-and-correct-activity) |
| [`expiration-extend`](#expiration-extend-extend-an-eligible-lot) | Extend one eligible earned lot | [CLI manual — Chapter 5](Operator-Manual-CLI#5-close-a-year-and-maintain-balances) |
| [`expirations`](#expirations-expiring-lots) | Expiring lots and deadlines | [CLI manual — Chapter 4](Operator-Manual-CLI#4-read-balances-and-produce-reports) |
| [`export-data`](#export-data-portable-backup) | Portable JSON backup archive | [CLI manual — Chapter 7](Operator-Manual-CLI#7-maintain-back-up-and-move-data) |
| [`force-balance`](#force-balance-auditable-balance-adjustment) | Auditable balance adjustment on a date | [CLI manual — Chapter 5](Operator-Manual-CLI#5-close-a-year-and-maintain-balances) |
| [`help`](#help) | Full help with examples | [CLI manual — Chapter 1](Operator-Manual-CLI#1-install-launch-and-choose-a-ledger) |
| [`holidays generate`](#holidays-manage-holiday-data) | Generate a year's holiday calendar | [CLI manual — Chapter 7](Operator-Manual-CLI#7-maintain-back-up-and-move-data) |
| [`holidays fetch`](#holidays-manage-holiday-data) | Fetch OPM holidays to a file | same chapter |
| [`holidays import-ics`](#holidays-manage-holiday-data) | Import holiday `.ics` file | same chapter |
| [`holidays list`](#holidays-manage-holiday-data) | List cached holidays | same chapter |
| [`import-data`](#import-data-restore-or-import) | Restore/import archives and single-year backups | [CLI manual — Chapter 7](Operator-Manual-CLI#7-maintain-back-up-and-move-data) |
| [`import-wms-http`](#import-wms-http-frc-e-wms-html-report) | FRC-E WMS HTTP Leave Report HTML | [CLI manual — Chapter 7](Operator-Manual-CLI#7-maintain-back-up-and-move-data) |
| [`init`](#init-create-a-new-leave-year) | Create a manual year or explicit carryover | [CLI manual — Chapter 2](Operator-Manual-CLI#2-start-a-leave-year) |
| [`list`](#list-list-transactions) | List transactions for a year | [CLI manual — Chapter 3](Operator-Manual-CLI#3-record-find-and-correct-activity) |
| [`month`](#month-one-calendar-month) | One calendar month with entries | [CLI manual — Chapter 4](Operator-Manual-CLI#4-read-balances-and-produce-reports) |
| [`pay-period`](#pay-period-and-pay-periods) | One pay period's totals and balances | [CLI manual — Chapter 4](Operator-Manual-CLI#4-read-balances-and-produce-reports) |
| [`pay-periods`](#pay-period-and-pay-periods) | Every pay period in the year | [CLI manual — Chapter 4](Operator-Manual-CLI#4-read-balances-and-produce-reports) |
| [`reconcile`](#reconcile-set-one-entry-from-the-pay-statement) | Set one entry from the pay statement | [CLI manual — Chapter 3](Operator-Manual-CLI#3-record-find-and-correct-activity) |
| [`rollover`](#rollover-create-a-successor-create-only) | Create successor from prior year (create-only) | [CLI manual — Chapter 5](Operator-Manual-CLI#5-close-a-year-and-maintain-balances) |
| [`set-day`](#set-day-authoritative-day-values) | Authoritatively set signed values for one day | [CLI manual — Chapter 3](Operator-Manual-CLI#3-record-find-and-correct-activity) |
| [`snapshot`](#snapshot-read-only-accounting-snapshot) | Read-only accounting snapshot for charts | [CLI manual — Chapter 4](Operator-Manual-CLI#4-read-balances-and-produce-reports) |
| [`starting-balance set`](#init-create-a-new-leave-year) | Set one category's opening balance | [CLI manual — Chapter 5](Operator-Manual-CLI#5-close-a-year-and-maintain-balances) |
| [`types`](#types-categories-and-directions) | Supported categories and directions | [CLI manual — Chapter 3](Operator-Manual-CLI#3-record-find-and-correct-activity) |
| [`use-or-lose`](#use-or-lose-year-end-annual-picture) | Year-end carryover and use-or-lose | [CLI manual — Chapter 4](Operator-Manual-CLI#4-read-balances-and-produce-reports) |
| [`use-or-loose`](#use-or-lose-year-end-annual-picture) | **Alias** of `use-or-lose` (compatibility spelling) | same entry |
| [`validate`](#validate-check-the-store) | Check leave-year JSON files | [CLI manual — Chapter 7](Operator-Manual-CLI#7-maintain-back-up-and-move-data) |
| [`void`](#void-delete-a-transaction) | Delete a transaction (legacy name) | [CLI manual — Chapter 3](Operator-Manual-CLI#3-record-find-and-correct-activity) |
| [`years`](#years-leave-years-and-categories) | Leave years and visible categories | [CLI manual — Chapter 1](Operator-Manual-CLI#1-install-launch-and-choose-a-ledger) |

The packaged chart companions (`AnnualLeaveChartForTheYear`, `SickLeaveChartForTheYear`, `CreditHoursChartForTheYear`, `CompTimeChartForTheYear`, `TravelCompChartForTheYear`, `TimeOffAwardChartForTheYear`, their `...YearlyComparison` counterparts plus `OvertimeYearlyComparison`, and `UseOrLoseMonthReportGraphic`) are separate executables documented in the [Desktop manual](Operator-Manual-Desktop#6-analyze-compare-and-plan). The `use-or-lose-mcp` server and its tool catalog are documented in the [MCP Operator Manual](Operator-Manual-MCP), not here.

---

## Per-command help

Reproduced from the supported release (Use or Lose 1.1.1). Each block is the exact `COMMAND --help` output.
```text
===== init =====
Usage: use-or-lose init [OPTIONS]                                              
                                                                                
 Create with Manual Starting Balances or Carry Over From Previous Leave Year.   
                                                                                
 Default manual init never imports predecessor history and emits no generic     
 no-carryover warning. Both modes refuse an existing destination.               
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year                                   <int>    New leave year (create  │
│                                                      only).                  │
│                                                      [required]              │
│    --leave-year-start                       <str>    Manual start date;      │
│                                                      carryover derives the   │
│                                                      adjacent source end + 1 │
│                                                      day.                    │
│    --annual-accrual                         <float>  Manual annual accrual   │
│                                                      hours per period        │
│                                                      (default 6).            │
│    --annual-start                           <float>  Manual starting annual  │
│                                                      hours.                  │
│    --sick-start                             <float>  Manual starting sick    │
│                                                      hours.                  │
│    --comp-start                             <float>  Manual starting comp    │
│                                                      hours.                  │
│    --credit-start                           <float>  Manual starting credit  │
│                                                      hours.                  │
│    --travel-comp-start                      <float>  Manual starting travel  │
│                                                      comp hours.             │
│    --time-off-award-sta…                    <float>  Manual starting         │
│                                                      time-off award hours.   │
│    --religious-comp-sta…                    <float>  Manual starting         │
│                                                      religious comp hours.   │
│    --restored-annual-st…                    <float>  Manual starting         │
│                                                      restored annual hours.  │
│    --holiday-source                         <str>    Holiday source:         │
│                                                      python_holidays or      │
│                                                      opm_ics.                │
│                                                      [default:               │
│                                                      python_holidays]        │
│    --holiday-ics-url                        <str>    Holiday calendar URL.   │
│                                                      [default:               │
│                                                      https://www.opm.gov/po… │
│    --data-dir                               <path>   Data directory          │
│                                                      override.               │
│    --manual                 --no-manual              Independent manual      │
│                                                      baseline; this is the   │
│                                                      legacy default.         │
│                                                      [default: no-manual]    │
│    --from-year                              <int>    Explicit adjacent       │
│                                                      predecessor; mutually   │
│                                                      exclusive with manual   │
│                                                      balances.               │
│    --preview                --no-preview             Read-only creation      │
│                                                      preview; creates no     │
│                                                      directories or files.   │
│                                                      [default: no-preview]   │
│    --json                                            Machine-readable        │
│                                                      preview or creation     │
│                                                      result.                 │
│    --pay-periods                            <int>    Explicit agency         │
│                                                      schedule of 26 or 27    │
│                                                      pay periods.            │
│    --expected-fingerpri…                    <str>    Reject apply if the     │
│                                                      reviewed preview        │
│                                                      changed.                │
│    --help                                            Show this message and   │
│                                                      exit.                   │
╰──────────────────────────────────────────────────────────────────────────────╯

===== add =====
Usage: use-or-lose add [OPTIONS]                                               
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│    --year                                       <int>    Leave year.         │
│ *  --date                                       <str>    Transaction date    │
│                                                          YYYY-MM-DD or       │
│                                                          today.              │
│                                                          [required]          │
│ *  --category                                   <str>    Leave category.     │
│                                                          [required]          │
│    --earned                                     <float>  Hours earned.       │
│    --used                                       <float>  Hours used.         │
│    --worked                                     <float>  Hours worked.       │
│    --adjusted                                   <float>  Hours adjusted.     │
│    --description                                <str>    Transaction         │
│                                                          description.        │
│    --status                                     <str>    Transaction status. │
│                                                          [default: planned]  │
│    --source                                     <str>    Transaction source. │
│                                                          [default: manual]   │
│    --authoritative       --no-authoritative              Remove existing     │
│                                                          same-date/category… │
│                                                          transactions before │
│                                                          adding this one.    │
│                                                          [default:           │
│                                                          no-authoritative]   │
│    --json                                                Emit                │
│                                                          machine-readable    │
│                                                          JSON.               │
│    --show-transactio…                                    Show transaction    │
│                                                          IDs in              │
│                                                          human-readable      │
│                                                          output.             │
│    --data-dir                                   <path>   Data directory      │
│                                                          override.           │
│    --acknowledge-fml…    --no-acknowledge-f…             Confirm same-day    │
│                                                          manual FMLA is      │
│                                                          additional non-PPL  │
│                                                          use.                │
│                                                          [default:           │
│                                                          no-acknowledge-fml… │
│    --help                                                Show this message   │
│                                                          and exit.           │
╰──────────────────────────────────────────────────────────────────────────────╯

===== set-day =====
Usage: use-or-lose set-day [OPTIONS]                                           
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --date                                      <str>    Date to update       │
│                                                         YYYY-MM-DD or today. │
│                                                         [required]           │
│    --authoritative       --no-authoritative             Replace active       │
│                                                         transactions for     │
│                                                         supplied categories  │
│                                                         on this date.        │
│                                                         [default:            │
│                                                         no-authoritative]    │
│    --json                                               Emit                 │
│                                                         machine-readable     │
│                                                         JSON.                │
│    --annual                                    <float>  Signed annual leave  │
│                                                         hours.               │
│    --annual-comment                            <str>    Annual leave         │
│                                                         comment.             │
│    --sick                                      <float>  Signed sick leave    │
│                                                         hours.               │
│    --sick-comment                              <str>    Sick leave comment.  │
│    --credit                                    <float>  Signed credit hours. │
│    --credit-comment                            <str>    Credit hours         │
│                                                         comment.             │
│    --comp                                      <float>  Signed comp time     │
│                                                         hours.               │
│    --comp-comment                              <str>    Comp time comment.   │
│    --travel-comp                               <float>  Signed travel comp   │
│                                                         hours.               │
│    --travel-comp-com…                          <str>    Travel comp comment. │
│    --overtime                                  <float>  Signed overtime      │
│                                                         hours.               │
│    --overtime-comment                          <str>    Overtime comment.    │
│    --admin                                     <float>  Signed admin leave   │
│                                                         hours.               │
│    --admin-comment                             <str>    Admin leave comment. │
│    --lwop                                      <float>  Signed LWOP hours.   │
│    --lwop-comment                              <str>    LWOP comment.        │
│    --military                                  <float>  Signed military      │
│                                                         leave hours.         │
│    --military-comment                          <str>    Military leave       │
│                                                         comment.             │
│    --court                                     <float>  Signed court leave   │
│                                                         hours.               │
│    --court-comment                             <str>    Court leave comment. │
│    --religious-comp                            <float>  Signed religious     │
│                                                         comp hours.          │
│    --religious-comp-…                          <str>    Religious comp       │
│                                                         comment.             │
│    --time-off-award                            <float>  Signed time-off      │
│                                                         award hours.         │
│    --time-off-award-…                          <str>    Time-off award       │
│                                                         comment.             │
│    --excused                                   <float>  Signed excused leave │
│                                                         hours.               │
│    --excused-comment                           <str>    Excused leave        │
│                                                         comment.             │
│    --holiday                                   <float>  Signed holiday       │
│                                                         hours.               │
│    --holiday-comment                           <str>    Holiday comment.     │
│    --flex                                      <float>  Signed flex hours.   │
│    --flex-comment                              <str>    Flex comment.        │
│    --other                                     <float>  Signed other leave   │
│                                                         hours.               │
│    --other-comment                             <str>    Other leave comment. │
│    --restored-annual                           <float>  Signed restored      │
│                                                         annual leave hours.  │
│    --restored-annual…                          <str>    Restored annual      │
│                                                         leave comment.       │
│    --ppl                                       <float>  Paid Parental Leave: │
│                                                         positive dated       │
│                                                         entitlement,         │
│                                                         negative usage.      │
│    --ppl-comment                               <str>    Paid Parental Leave  │
│                                                         comment.             │
│    --fmla                                      <float>  FMLA usage only,     │
│                                                         entered as negative  │
│                                                         hours.               │
│    --fmla-comment                              <str>    FMLA tracker         │
│                                                         comment; PPL         │
│                                                         contributes          │
│                                                         automatically.       │
│    --data-dir                                  <path>   Data directory       │
│                                                         override.            │
│    --acknowledge-fml…    --no-acknowledge-…             Confirm same-day     │
│                                                         manual FMLA is       │
│                                                         additional non-PPL   │
│                                                         use.                 │
│                                                         [default:            │
│                                                         no-acknowledge-fmla… │
│    --help                                               Show this message    │
│                                                         and exit.            │
╰──────────────────────────────────────────────────────────────────────────────╯

===== accrual-change =====
Usage: use-or-lose accrual-change [OPTIONS]                                    
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│    --year            <int>    Leave year. Defaults to the leave year         │
│                               containing --as-of.                            │
│ *  --as-of           <str>    Effective date YYYY-MM-DD or today. [required] │
│ *  --category        <str>    Automatic accrual category: annual or sick.    │
│                               [required]                                     │
│ *  --hours           <float>  New hours earned per pay period from --as-of   │
│                               forward.                                       │
│                               [required]                                     │
│    --reason          <str>    Reason for the accrual-rate change.            │
│    --json                     Emit machine-readable JSON.                    │
│    --data-dir        <path>   Data directory override.                       │
│    --help                     Show this message and exit.                    │
╰──────────────────────────────────────────────────────────────────────────────╯

===== force-balance =====
Usage: use-or-lose force-balance [OPTIONS]                                     
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --date            <str>    Effective date YYYY-MM-DD or today. [required] │
│ *  --category        <str>    Leave category whose balance will be forced.   │
│                               [required]                                     │
│ *  --hours           <float>  Required balance as of the effective date.     │
│                               [required]                                     │
│ *  --comment         <str>    Required explanation for the adjustment.       │
│                               [required]                                     │
│    --json                     Emit machine-readable JSON.                    │
│    --data-dir        <path>   Data directory override.                       │
│    --help                     Show this message and exit.                    │
╰──────────────────────────────────────────────────────────────────────────────╯

===== check-for-updates =====
Usage: use-or-lose check-for-updates [OPTIONS]                                 
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --json          Emit machine-readable JSON.                                  │
│ --help          Show this message and exit.                                  │
╰──────────────────────────────────────────────────────────────────────────────╯

===== expirations =====
Usage: use-or-lose expirations [OPTIONS]                                       
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --year                      <int>   Leave year; defaults to the year         │
│                                     containing today.                        │
│ --within-pay-periods        <int>   Only include lots expiring within this   │
│                                     many pay periods.                        │
│ --category                  <str>   Only include one expiring leave          │
│                                     category.                                │
│ --json                              Emit machine-readable JSON.              │
│ --data-dir                  <path>  Data directory override.                 │
│ --as-of                     <str>   Historical or prospective as-of date     │
│                                     YYYY-MM-DD; default today.               │
│ --help                              Show this message and exit.              │
╰──────────────────────────────────────────────────────────────────────────────╯

===== expiration-extend =====
Usage: use-or-lose expiration-extend [OPTIONS]                                 
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --id              <str>   Earned transaction ID. [required]               │
│ *  --new-date        <str>   New expiration date YYYY-MM-DD. [required]      │
│ *  --reason          <str>   Reason for the extension. [required]            │
│    --json                    Emit machine-readable JSON.                     │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== reconcile =====
Usage: use-or-lose reconcile [OPTIONS]                                         
                                                                                
 Add or update one transaction using payroll reconciliation semantics.          
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --date                                      <str>    Transaction date     │
│                                                         YYYY-MM-DD or today. │
│                                                         [required]           │
│ *  --category                                  <str>    Leave category.      │
│                                                         [required]           │
│ *  --direction                                 <str>    Transaction          │
│                                                         direction.           │
│                                                         [required]           │
│ *  --hours                                     <float>  Reconciled hours.    │
│                                                         [required]           │
│ *  --reason                                    <str>    Reason for the       │
│                                                         reconciliation.      │
│                                                         [required]           │
│    --status                                    <str>    Transaction status.  │
│                                                         [default:            │
│                                                         reconciled]          │
│    --source                                    <str>    Transaction source.  │
│                                                         [default:            │
│                                                         clocking-report]     │
│    --id                                        <str>    Transaction ID to    │
│                                                         update when multiple │
│                                                         active matches       │
│                                                         exist.               │
│    --json                                               Emit                 │
│                                                         machine-readable     │
│                                                         JSON.                │
│    --data-dir                                  <path>   Data directory       │
│                                                         override.            │
│    --acknowledge-fml…    --no-acknowledge-…             Confirm same-day     │
│                                                         manual FMLA is       │
│                                                         additional non-PPL   │
│                                                         use.                 │
│                                                         [default:            │
│                                                         no-acknowledge-fmla… │
│    --help                                               Show this message    │
│                                                         and exit.            │
╰──────────────────────────────────────────────────────────────────────────────╯

===== list =====
Usage: use-or-lose list [OPTIONS]                                              
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year                              <int>   Leave year. [required]        │
│    --show-transaction-ids,--Sh…                Show transaction IDs in       │
│                                                human-readable output.        │
│    --json                                      Emit machine-readable JSON.   │
│    --data-dir                          <path>  Data directory override.      │
│    --help                                      Show this message and exit.   │
╰──────────────────────────────────────────────────────────────────────────────╯

===== years =====
Usage: use-or-lose years [OPTIONS]                                             
                                                                                
 List backend-recognized leave years and visible leave categories.              
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --json                    Emit machine-readable JSON.                        │
│ --data-dir        <path>  Data directory override.                           │
│ --help                    Show this message and exit.                        │
╰──────────────────────────────────────────────────────────────────────────────╯

===== starting-balance set =====
Usage: use-or-lose starting-balance set [OPTIONS]                              
                                                                                
 Set one starting balance, retaining only the final value.                      
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year            <int>    Leave year. [required]                         │
│ *  --category        <str>    Leave category to update. [required]           │
│ *  --hours           <float>  New starting balance hours. [required]         │
│ *  --reason          <str>    Reason for the starting-balance correction.    │
│                               [required]                                     │
│    --data-dir        <path>   Data directory override.                       │
│    --help                     Show this message and exit.                    │
╰──────────────────────────────────────────────────────────────────────────────╯

===== balance =====
Usage: use-or-lose balance [OPTIONS]                                           
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --year                               <int>   Leave year. Defaults to the     │
│                                              leave year containing --as-of   │
│                                              or today.                       │
│ --as-of                              <str>   Compute balances through this   │
│                                              date YYYY-MM-DD, today, or      │
│                                              leave-year-end.                 │
│ --project        --no-project                Deprecated compatibility flag;  │
│                                              projection is enabled by        │
│                                              --project-to or --use-or-lose.  │
│                                              [default: no-project]           │
│ --project-to                         <str>   Projection end date YYYY-MM-DD, │
│                                              today, or leave-year-end.       │
│                                              Defaults to leave year end when │
│                                              projection is enabled.          │
│ --use-or-lose    --no-use-or-lose            Show projected annual carryover │
│                                              and use-or-lose amounts at year │
│                                              end.                            │
│                                              [default: no-use-or-lose]       │
│ --json                                       Emit machine-readable JSON.     │
│ --data-dir                           <path>  Data directory override.        │
│ --help                                       Show this message and exit.     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== use-or-lose =====
Usage: use-or-lose use-or-lose [OPTIONS]                                       
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --year            <int>   Leave year. Defaults to the current leave year.    │
│ --json                    Emit machine-readable JSON.                        │
│ --data-dir        <path>  Data directory override.                           │
│ --help                    Show this message and exit.                        │
╰──────────────────────────────────────────────────────────────────────────────╯

===== pay-period =====
Usage: use-or-lose pay-period [OPTIONS]                                        
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year                      <int>   Leave year. [required]                │
│ *  --date                      <str>   Date inside the pay period YYYY-MM-DD │
│                                        or today.                             │
│                                        [required]                            │
│    --daily       --no-daily            Show activity for each day in the pay │
│                                        period.                               │
│                                        [default: no-daily]                   │
│    --json                              Emit machine-readable JSON.           │
│    --data-dir                  <path>  Data directory override.              │
│    --help                              Show this message and exit.           │
╰──────────────────────────────────────────────────────────────────────────────╯

===== pay-periods =====
Usage: use-or-lose pay-periods [OPTIONS]                                       
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year            <int>   Leave year. [required]                          │
│    --json                    Emit machine-readable JSON.                     │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== month =====
Usage: use-or-lose month [OPTIONS]                                             
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year                 <int>   Leave year. [required]                     │
│ *  --month                <int>   Calendar month number, 1-12. [required]    │
│    --json                         Emit machine-readable JSON.                │
│    --data-dir             <path>  Data directory override.                   │
│    --calendar-year        <int>   Display this calendar year when it differs │
│                                   from the ledger year.                      │
│    --help                         Show this message and exit.                │
╰──────────────────────────────────────────────────────────────────────────────╯

===== activity =====
Usage: use-or-lose activity [OPTIONS]                                          
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year            <int>   Leave year. [required]                          │
│ *  --date            <str>   Date to query YYYY-MM-DD or today. [required]   │
│    --json                    Emit machine-readable JSON.                     │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== compare-leave-balances =====
Usage: use-or-lose compare-leave-balances [OPTIONS]                            
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --category        <str>   Leave category to compare across all available  │
│                              leave years.                                    │
│                              [required]                                      │
│    --as-of           <str>   Comparison date YYYY-MM-DD or today.            │
│                              [default: today]                                │
│    --json                    Emit machine-readable JSON.                     │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== export-data =====
Usage: use-or-lose export-data [OPTIONS]                                       
                                                                                
 Export useorlose data to a portable JSON archive.                              
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --output          <path>  Output JSON archive path. [required]            │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== import-data =====
Usage: use-or-lose import-data [OPTIONS]                                       
                                                                                
 Import a schema-v1 JSON archive or a single leave-year backup.                 
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --input                                     <path>  Input JSON archive path  │
│                                                     (required unless         │
│                                                     recovering).             │
│ --overwrite               --no-overwrite            Replace included files,  │
│                                                     creating backups first.  │
│                                                     [default: no-overwrite]  │
│ --merge                   --no-merge                Merge compatible leave   │
│                                                     years; stop on           │
│                                                     accounting conflicts.    │
│                                                     [default: no-merge]      │
│ --data-dir                                  <path>  Data directory override. │
│ --dry-run                 --no-dry-run              Review a complete        │
│                                                     candidate without        │
│                                                     writing files.           │
│                                                     [default: no-dry-run]    │
│ --json                                              Emit a machine-readable  │
│                                                     preview or result.       │
│ --expected-fingerprint                      <str>   Reject apply if the      │
│                                                     reviewed inputs changed. │
│ --recover                 --no-recover              Restore the files from   │
│                                                     an interrupted import.   │
│                                                     [default: no-recover]    │
│ --help                                              Show this message and    │
│                                                     exit.                    │
╰──────────────────────────────────────────────────────────────────────────────╯

===== import-wms-http =====
Usage: use-or-lose import-wms-http [OPTIONS]                                   
                                                                                
 Import a FRC-E WMS HTTP leave report from HTML.                                
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --input           <path>  Input WMS clocking HTML report path. [required] │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== validate =====
Usage: use-or-lose validate [OPTIONS]                                          
                                                                                
 Validate leave year JSON files in the data directory.                          
                                                                                
 With `--apply` the command will write back normalized dates for transactions   
 when safe.                                                                     
 Noninteractive input reports issues without prompting; use `--apply` to fix    
 them.                                                                          
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --data-dir                  <path>  Data directory override.                 │
│ --apply       --no-apply            Apply automatic fixes where possible.    │
│                                     [default: no-apply]                      │
│ --json                              Emit machine-readable JSON.              │
│ --help                              Show this message and exit.              │
╰──────────────────────────────────────────────────────────────────────────────╯

===== snapshot =====
Usage: use-or-lose snapshot [OPTIONS]                                          
                                                                                
 Read-only accounting snapshot for charts, analytics, and integrations.         
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year            <int>   Leave year to resolve with its explicit         │
│                              carryover ancestry.                             │
│                              [required]                                      │
│    --json                                                                    │
│    --data-dir        <path>                                                  │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== correct =====
Usage: use-or-lose correct [OPTIONS]                                           
                                                                                
 Update a transaction in place, retaining only its final values.                
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│    --id                                         <str>    Transaction ID to   │
│                                                          correct             │
│                                                          (YYYYMMDD-NNN).     │
│ *  --hours                                      <float>  Corrected hours to  │
│                                                          record.             │
│                                                          [required]          │
│ *  --reason                                     <str>    Reason for          │
│                                                          correction.         │
│                                                          [required]          │
│    --date                                       <str>    Optional corrected  │
│                                                          transaction date    │
│                                                          YYYY-MM-DD or       │
│                                                          today.              │
│    --category                                   <str>    Optional corrected  │
│                                                          transaction         │
│                                                          category.           │
│    --direction                                  <str>    Optional corrected  │
│                                                          direction           │
│                                                          (earned/used/worke… │
│    --search-date                                <str>    Find transaction by │
│                                                          this transaction    │
│                                                          date YYYY-MM-DD or  │
│                                                          today.              │
│    --search-type                                <str>    Find transaction by │
│                                                          this transaction    │
│                                                          category/type.      │
│    --preview             --no-preview                    Preview the         │
│                                                          correction without  │
│                                                          writing changes.    │
│                                                          [default:           │
│                                                          no-preview]         │
│    --json                                                Emit                │
│                                                          machine-readable    │
│                                                          JSON.               │
│    --show-transactio…                                    Show transaction    │
│                                                          IDs in              │
│                                                          human-readable      │
│                                                          output.             │
│    --data-dir                                   <path>   Data directory      │
│                                                          override.           │
│    --acknowledge-fml…    --no-acknowledge-f…             Confirm same-day    │
│                                                          manual FMLA is      │
│                                                          additional non-PPL  │
│                                                          use.                │
│                                                          [default:           │
│                                                          no-acknowledge-fml… │
│    --help                                                Show this message   │
│                                                          and exit.           │
╰──────────────────────────────────────────────────────────────────────────────╯

===== void =====
Usage: use-or-lose void [OPTIONS]                                              
                                                                                
 Delete a transaction. The command name is retained for compatibility.          
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --id                                <str>   Transaction ID to delete      │
│                                                (YYYYMMDD-NNN).               │
│                                                [required]                    │
│    --reason                            <str>   Optional reason for deleting  │
│                                                the transaction (not stored). │
│    --json                                      Emit machine-readable JSON.   │
│    --show-transaction-ids,--Sh…                Show transaction IDs in       │
│                                                human-readable output.        │
│    --data-dir                          <path>  Data directory override.      │
│    --help                                      Show this message and exit.   │
╰──────────────────────────────────────────────────────────────────────────────╯

===== types =====
Usage: use-or-lose types [OPTIONS]                                             
                                                                                
 Show supported leave categories and transaction directions.                    
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --which        <str>  Which types to show: 'categories', 'directions', or    │
│                       'both'.                                                │
│                       [default: both]                                        │
│ --help                Show this message and exit.                            │
╰──────────────────────────────────────────────────────────────────────────────╯

===== rollover =====
Usage: use-or-lose rollover [OPTIONS]                                          
                                                                                
 Create from the prior year using the same service as init --from-year.         
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --from-year                               <int>   Explicit immediately    │
│                                                      previous leave year.    │
│                                                      [required]              │
│ *  --to-year                                 <int>   New destination leave   │
│                                                      year (create only).     │
│                                                      [required]              │
│    --preview                 --no-preview            Read-only carryover     │
│                                                      preview.                │
│                                                      [default: no-preview]   │
│    --json                                            Emit machine-readable   │
│                                                      JSON.                   │
│    --data-dir                                <path>  Data directory          │
│                                                      override.               │
│    --pay-periods                             <int>   Explicit agency         │
│                                                      schedule: 26 or 27      │
│                                                      periods.                │
│    --expected-fingerprint                    <str>   Require the fingerprint │
│                                                      returned by preview.    │
│    --help                                            Show this message and   │
│                                                      exit.                   │
╰──────────────────────────────────────────────────────────────────────────────╯

===== carryover-status =====
Usage: use-or-lose carryover-status [OPTIONS]                                  
                                                                                
 Read-only staleness for carryover-linked years (spec 02.02).                   
                                                                                
 Compares each linked year's stored creation fingerprint against the            
 freshly computed source fingerprint. ``--acknowledge`` records the             
 current fingerprint on the listed stale years (a reviewed decline) so          
 the warning stays silent until the source changes again.                       
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --year                               <int>   One linked year to inspect;     │
│                                              omit to walk every linked year. │
│ --acknowledge    --no-acknowledge            Record the current source       │
│                                              fingerprint as reviewed and     │
│                                              declined.                       │
│                                              [default: no-acknowledge]       │
│ --json                                       Emit machine-readable JSON.     │
│ --data-dir                           <path>  Data directory override.        │
│ --help                                       Show this message and exit.     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== carryover-reconcile =====
Usage: use-or-lose carryover-reconcile [OPTIONS]                               
                                                                                
 Explicitly refresh generated carryovers, preserving genuine activity.          
                                                                                
 Backups and a recoverable journal protect multi-year apply. --recover rolls    
 an interrupted operation back; preview and ordinary reads never repair files.  
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year                                       <int>   First linked year to │
│                                                         reconcile; includes  │
│                                                         all dependent        │
│                                                         successors.          │
│                                                         [required]           │
│    --preview              --no-preview                  Preview all changes  │
│                                                         without writing.     │
│                                                         [default:            │
│                                                         no-preview]          │
│    --expected-fingerp…                          <str>   Fingerprint from the │
│                                                         reviewed preview.    │
│    --repair-openings      --no-repair-openi…            Explicitly remove    │
│                                                         legacy mirrored      │
│                                                         opening rows without │
│                                                         changing metadata.   │
│                                                         [default:            │
│                                                         no-repair-openings]  │
│    --recover              --no-recover                  Restore originals    │
│                                                         from an interrupted  │
│                                                         reconciliation       │
│                                                         journal.             │
│                                                         [default:            │
│                                                         no-recover]          │
│    --json                                                                    │
│    --data-dir                                   <path>                       │
│    --help                                               Show this message    │
│                                                         and exit.            │
╰──────────────────────────────────────────────────────────────────────────────╯

===== holidays generate =====
Usage: use-or-lose holidays [OPTIONS]                                          
                                                                                
 Manage federal holiday data: generate, list, import-ics.                       
                                                                                
 - `generate`: generate using python-holidays and write cache.                  
 - `list`: print cached holidays.                                               
 - `import-ics`: import an OPM ICS file (file path required).                   
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --action          <str>   Action: generate|list|import-ics [required]     │
│ *  --year            <int>   Year for the holiday action. [required]         │
│    --file            <str>   Path to ICS file for import-ics.                │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== holidays fetch =====
Usage: use-or-lose holidays [OPTIONS]                                          
                                                                                
 Manage federal holiday data: generate, list, import-ics.                       
                                                                                
 - `generate`: generate using python-holidays and write cache.                  
 - `list`: print cached holidays.                                               
 - `import-ics`: import an OPM ICS file (file path required).                   
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --action          <str>   Action: generate|list|import-ics [required]     │
│ *  --year            <int>   Year for the holiday action. [required]         │
│    --file            <str>   Path to ICS file for import-ics.                │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== holidays list =====
Usage: use-or-lose holidays [OPTIONS]                                          
                                                                                
 Manage federal holiday data: generate, list, import-ics.                       
                                                                                
 - `generate`: generate using python-holidays and write cache.                  
 - `list`: print cached holidays.                                               
 - `import-ics`: import an OPM ICS file (file path required).                   
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --action          <str>   Action: generate|list|import-ics [required]     │
│ *  --year            <int>   Year for the holiday action. [required]         │
│    --file            <str>   Path to ICS file for import-ics.                │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== holidays import-ics =====
Usage: use-or-lose holidays [OPTIONS]                                          
                                                                                
 Manage federal holiday data: generate, list, import-ics.                       
                                                                                
 - `generate`: generate using python-holidays and write cache.                  
 - `list`: print cached holidays.                                               
 - `import-ics`: import an OPM ICS file (file path required).                   
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --action          <str>   Action: generate|list|import-ics [required]     │
│ *  --year            <int>   Year for the holiday action. [required]         │
│    --file            <str>   Path to ICS file for import-ics.                │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯
```

## Detailed command notes

Usage: `use-or-lose COMMAND [OPTIONS]`. This section expands the per-command help with defaults, accepted values, and examples. Where a command's behavior is taught step by step, the entry links to that chapter.

### `init` — create a new leave year

Independent manual balances or explicit prior-year carryover. Both modes are create-only: an existing destination is refused with `DESTINATION_EXISTS`.

**Manual syntax:**

```
use-or-lose init --year YEAR --leave-year-start YYYY-MM-DD|today [--manual]
  [--annual-accrual FLOAT] [--annual-start FLOAT] [--sick-start FLOAT]
  [--comp-start FLOAT] [--credit-start FLOAT] [--travel-comp-start FLOAT]
  [--time-off-award-start FLOAT] [--religious-comp-start FLOAT]
  [--restored-annual-start FLOAT] [--holiday-source python_holidays|opm_ics]
  [--holiday-ics-url URL] [--pay-periods 26|27] [--preview] [--json]
  [--data-dir PATH]
```

Defaults: `--annual-accrual` 6.0; every starting balance 0.0; `--holiday-source` `python_holidays`; the OPM holidays URL. `--manual` is the legacy default, kept as an explicit synonym. Manual mode never reads an older year. Values must be finite and nonnegative, and compatible with the configured time increment (normally 0.25 hours). If `config.json`, a leave-year file, or the holiday cache already exists, `init` preserves the existing file and creates any missing ones.

**Carryover syntax:**

```
use-or-lose init --from-year SOURCE --year TARGET [--preview] [--json]
  [--expected-fingerprint HASH] [--pay-periods 26|27] [--data-dir PATH]
```

Carryover derives the start from the source end plus one day and refuses an existing destination. It rejects manual flags — **including zero-valued flags** — and an explicit `--leave-year-start` that is not the source end plus one day. Original lot origins and deadlines are retained; the source's history is unchanged. `--preview` is read-only and produces the deterministic plan (including `preview_fingerprint`); passing `--expected-fingerprint` on apply rejects a changed plan with `STALE_PREVIEW`.

**Category carryover rules:** annual → balance up to `carryover_limit_hours` (default 240), excess itemized; sick → full balance by default (configured limit takes precedence); credit → up to `max_carryover_hours` (default 24); comp, travel comp, restored annual → remaining eligible lots with earning dates and deadlines; time-off award → eligible lots per configured rules; religious comp → requires an explicit agency `rules.religious_comp.carryover_mode`; activity categories create no opening entitlement. Unsupported policies produce `UNSUPPORTED_CATEGORY_POLICY`.

**Examples:**

```
use-or-lose init --year 2026 --leave-year-start 2026-01-11 --annual-accrual 6 --annual-start 120 --sick-start 180 --data-dir ~/.local/share/use-or-lose
use-or-lose init --from-year 2026 --year 2027 --preview --json
use-or-lose init --from-year 2026 --year 2027 --expected-fingerprint <PREVIEW_FINGERPRINT> --json
```

Walkthrough: [CLI manual — Chapter 2](Operator-Manual-CLI#2-start-a-leave-year).

### `add` — add a transaction

```
use-or-lose add [--year YEAR] --date YYYY-MM-DD|today --category CATEGORY
  (--earned HOURS | --used HOURS | --worked HOURS | --adjusted HOURS)
  [--description TEXT] [--status STATUS] [--source SOURCE]
  [--authoritative] [--acknowledge-fmla-overlap] [--json]
  [--show-transaction-ids] [--data-dir PATH]
```

Defaults: `--status` `planned`; `--source` `manual`. `--year` is optional — omitted, the leave year is inferred from the date. Exactly one of the four direction flags is required. `--authoritative` removes transactions with the same date, category and direction before adding the new one. `--json` emits the created transaction ID and any replaced IDs. Transaction IDs are hidden in human-readable output; add `--show-transaction-ids` (alias `--ShowTransactionIDs`) to see them.

Valid categories: `annual`, `sick`, `overtime`, `comp`, `credit`, `travel_comp`, `admin`, `lwop`, `military`, `court`, `religious_comp`, `time_off_award`, `excused`, `holiday`, `flex`, `other`, `restored_annual`, `ppl`, `fmla`. `ppl` supports dated earned entitlement and used hours with no automatic awards; `fmla` is used-only, and PPL use consumes FMLA automatically, once. Same-day manual FMLA and PPL require `--acknowledge-fmla-overlap`.

**Examples:**

```
use-or-lose add --year 2026 --date 2026-03-10 --category annual --used 4 --description "Medical appointment"
use-or-lose add --year 2026 --date 2026-03-10 --category annual --used 3 --status reconciled --authoritative --description "Actual leave used"
use-or-lose add --year 2026 --date 2026-03-12 --category overtime --worked 3
use-or-lose add --year 2026 --date 2026-09-01 --category ppl --earned 480
```

Walkthrough: [CLI manual — Chapter 3](Operator-Manual-CLI#3-record-find-and-correct-activity).

### `accrual-change` — change automatic accrual from a date

```
use-or-lose accrual-change [--year YEAR] --as-of YYYY-MM-DD|today --category annual|sick --hours HOURS [--reason TEXT] [--json] [--data-dir PATH]
```

Updates automatic accrual rows on or after the effective date and records the change in `accrual_rate_changes`. Use it for a mid-year tier change. Example:

```
use-or-lose accrual-change --year 2026 --as-of 2026-07-12 --category annual --hours 6 --reason "15-year service accrual"
```

### `force-balance` — auditable balance adjustment

```
use-or-lose force-balance --date YYYY-MM-DD|today --category CATEGORY --hours HOURS --comment TEXT [--json] [--data-dir PATH]
```

Adds an auditable increase or decrease so the category reads exactly `HOURS` on that date; the adjustment remains in effect for all later balances. Walkthrough: [CLI manual — Chapter 5](Operator-Manual-CLI#5-close-a-year-and-maintain-balances).

### `expirations` — expiring lots

```
use-or-lose expirations [--year YEAR] [--within-pay-periods N] [--category CATEGORY] [--json] [--data-dir PATH]
```

Shows each earned expiring lot, remaining hours, expiration date (inclusive last eligible use date), pay periods remaining, and the hours per period needed to use it. Uses are linked FIFO to the earliest expiration. `--within-pay-periods N` narrows to lots expiring within N periods.

### `expiration-extend` — extend an eligible lot

```
use-or-lose expiration-extend --id TRANSACTION_ID --new-date YYYY-MM-DD --reason TEXT [--json] [--data-dir PATH]
```

Extends a lot only when its category's configurable rule permits extensions. PPL cannot be extended. The original deadline remains in the history.

### `check-for-updates`

```
use-or-lose check-for-updates [--json]
```

Compares the installed build with the last successfully published installer build and prints the official project webpage and installation instructions when an update exists. Network only when run.

### `reconcile` — set one entry from the pay statement

```
use-or-lose reconcile --date YYYY-MM-DD|today --category CATEGORY --direction DIRECTION --hours HOURS --reason TEXT [--status STATUS] [--source SOURCE] [--id TRANSACTION_ID] [--json] [--data-dir PATH]
```

Infers the year from the date, then sets the active transaction for that date/category/direction to the requested hours — adding one when none matches, updating exactly one match in place without retaining prior values. With multiple active matches, rerun with `--id` to choose. Walkthrough: [CLI manual — Chapter 3](Operator-Manual-CLI#3-record-find-and-correct-activity).

### `correct` — update a transaction in place

```
use-or-lose correct --id TRANSACTION_ID --hours HOURS --reason TEXT [--json] [--show-transaction-ids] [--data-dir PATH]
use-or-lose correct --search-date YYYY-MM-DD|today --search-type CATEGORY --hours HOURS --reason TEXT [--show-transaction-ids] [--data-dir PATH]
```

Preserves the transaction's ID and keeps only the final values. The `--search-date`/`--search-type` form is the human-friendly lookup; when several entries match it asks for `--id`. Examples:

```
use-or-lose correct --id 20260310-001 --hours 3 --reason "Only used 3 hours"
use-or-lose correct --search-date 2026-06-01 --search-type annual --hours 3 --reason "Adjust entry"
```

### `void` — delete a transaction

```
use-or-lose void --id TRANSACTION_ID --reason TEXT [--json] [--show-transaction-ids] [--data-dir PATH]
```

Deletes the transaction. The name `void` is retained for compatibility with existing scripts.

### `list` — list transactions

```
use-or-lose list --year YEAR [--json] [--show-transaction-ids] [--data-dir PATH]
```

Lists active transactions for the year; IDs are hidden unless `--show-transaction-ids` is passed. `--json` includes the year metadata (bounds, pay periods) followed by the transaction rows.

### `years` — leave years and categories

```
use-or-lose years [--json] [--data-dir PATH]
```

Lists valid and invalid leave-year files through the backend data boundary, with bounds and carryover eligibility, plus the visible categories.

### `set-day` — authoritative day values

```
use-or-lose set-day --date YYYY-MM-DD|today --authoritative --json
  [--annual HOURS] [--sick HOURS] [--credit HOURS] [--comp HOURS] [--travel-comp HOURS] [--overtime HOURS]
  [--ppl HOURS] [--fmla HOURS] [--acknowledge-fmla-overlap] [--data-dir PATH]
```

Authoritatively replaces active transactions for the supplied categories on that date. Positive values are earned or worked; negative are used; zero clears the active value for that category. `--ppl` supports positive earned / negative used; zero clears PPL use while retaining the earned entitlement. `--fmla` accepts negative usage only. Example:

```
use-or-lose set-day --date 2026-07-08 --annual -5 --credit 2 --authoritative --json
```

### `balance` — balances from the ledger

```
use-or-lose balance [--year YEAR] [--as-of YYYY-MM-DD|today|leave-year-end]
  [--project | --project-to YYYY-MM-DD|today|leave-year-end] [--use-or-lose] [--json] [--data-dir PATH]
```

`--as-of` defaults to today and `--year` is inferred when omitted. `--project-to` projects future annual and sick accruals through the target date; `--project` is the compatibility spelling. `--use-or-lose` prints projected annual carryover and annual leave lost above the carryover limit. `--json` emits balances, use-or-lose values, automatic accrual posting details, and the `parental` report. Walkthrough: [CLI manual — Chapter 4](Operator-Manual-CLI#4-read-balances-and-produce-reports).

### `use-or-lose` — year-end annual picture

```
use-or-lose use-or-lose [--year YEAR] [--json] [--data-dir PATH]
```

Year-end annual carryover and use-or-lose for the year; `--year` omitted → inferred from today. **Alias:** `use-or-lose use-or-loose` runs the same report (compatibility spelling for the pre-rename name). `--json` emits the same projected balance payload used by `balance --use-or-lose`.

### `pay-period` and `pay-periods`

```
use-or-lose pay-period --year YEAR --date YYYY-MM-DD|today [--daily] [--json] [--data-dir PATH]
use-or-lose pay-periods --year YEAR [--json] [--data-dir PATH]
```

`pay-period` reports earned/used, overtime worked, optional daily activity, and ending balances for the period containing the date. `pay-periods` repeats the table for every period in the year.

### `month` — one calendar month

```
use-or-lose month --year YEAR --month MONTH [--json] [--data-dir PATH]
```

Calendar days, leave entries, holidays, display lines, and pay-period totals for the month (`--month` 1–12), covering full Sunday-to-Saturday calendar weeks around the displayed month. `--json` adds month bounds, calendar bounds, pay days, pay-period-end dates, current and projected balances, and use-or-lose values.

### `activity` — one day

```
use-or-lose activity --year YEAR --date YYYY-MM-DD|today [--json] [--data-dir PATH]
```

Earned, used, and net activity for one date. `--json` emits the per-category mappings.

### `compare-leave-balances` — one category across years

```
use-or-lose compare-leave-balances --category CATEGORY [--json] [--data-dir PATH]
```

Compares the balance for one category across every leave year in the folder; `--json` returns the points and scale the yearly comparison charts consume.

### `export-data` — portable backup

```
use-or-lose export-data --output useorlose_backup.json [--data-dir PATH]
```

Exports config, every leave year, and the holiday cache to one portable JSON archive. Walkthrough: [CLI manual — Chapter 7](Operator-Manual-CLI#7-maintain-back-up-and-move-data).

### `import-data` — restore or import

```
use-or-lose import-data --input useorlose_backup.json [--merge | --overwrite] [--dry-run] [--json] [--data-dir PATH]
use-or-lose import-data --recover [--json] [--data-dir PATH]
```

Imports a schema-v1 archive or a single leave-year backup. `--dry-run` previews with no writes; the JSON preview includes `status`, `preview_fingerprint`, `changes`, `affected_years`, `warnings` and `conflicts`. A ready preview exits 0; a conflict exits 2 and preserves both copies. `--merge` stops on conflicting accounting; `--overwrite` replaces only the files included in the backup. Pass `--expected-fingerprint` from a preview to apply only the reviewed inputs. `--recover` restores the previous complete datastore after an interrupted import. Exit 1 = missing backup; exit 3 = unreadable JSON.

### `import-wms-http` — FRC-E WMS HTML report

```
use-or-lose import-wms-http --input path/to/FRC-E-WMS-leave-report.html [--data-dir PATH]
```

Imports the report and replaces matching leave transactions in the target year, preserving existing automatic accruals and leaving other categories untouched.

### `validate` — check the store

```
use-or-lose validate [--apply] [--json] [--data-dir PATH]
```

Validates leave-year JSON files. `--json` reports structured issue details. `--apply` applies the diagnosed safe repairs; a validation that found issues still exits 2, even when fixes were applied. Walkthrough: [CLI manual — Chapter 7](Operator-Manual-CLI#7-maintain-back-up-and-move-data).

### `snapshot` — read-only accounting snapshot

```
use-or-lose snapshot --year YEAR --json [--data-dir PATH]
```

Resolves explicit ancestry once and emits the canonical read-only snapshot consumed by the chart and analytics companions: schema version, year bounds, pay periods (with pay dates and accrual dates), categories, transactions, and computed series. Charts use this; it never writes.

### `rollover` — create a successor (create-only)

```
use-or-lose rollover --from-year YEAR --to-year YEAR [--preview] [--json] [--data-dir PATH]
```

The same category-aware create-only service as `init --from-year`. `--preview` never writes and returns the same plan fields (`carry_forward`, `forfeiture`, lot details, `preview_fingerprint`).

### `carryover-status` — staleness, read-only

```
use-or-lose carryover-status [--year YEAR] [--acknowledge] [--json] [--data-dir PATH]
```

Compares each linked year's stored creation fingerprint against the freshly computed source fingerprint. With no `--year`, walks every linked year. `--acknowledge` records the current fingerprint on the listed stale years (a reviewed decline) so the warning stays silent until the source changes again.

### `carryover-reconcile` — refresh generated carryovers

```
use-or-lose carryover-reconcile --year YEAR [--preview] [--json]
  [--expected-fingerprint HASH] [--repair-openings] [--recover] [--data-dir PATH]
```

Reconciles generated carryover records across all dependent successor years, preserving genuine transactions. Backs up revised files and journals multi-year apply so an interruption is recoverable. `--preview` is read-only. `--repair-openings` removes legacy mirrored opening rows without linking a manual year. `--recover` restores originals after an interrupted reconciliation. Walkthrough: [CLI manual — Chapter 5](Operator-Manual-CLI#5-close-a-year-and-maintain-balances).

### `types` — categories and directions

```
use-or-lose types [--which categories|directions|both] [--help]
```

Shows the supported leave categories and transaction directions (this command reads the core registry, so it takes no `--data-dir`).

### `holidays` — manage holiday data

```
use-or-lose holidays generate --year YEAR [--source python_holidays|opm_ics] [--data-dir PATH]
use-or-lose holidays fetch --year YEAR --file path/to/opm.ics [--data-dir PATH]
use-or-lose holidays list --year YEAR [--data-dir PATH]
use-or-lose holidays import-ics --year YEAR --file path/to/opm.ics [--data-dir PATH]
```

Generate from the built-in rules or the OPM ICS source, fetch OPM's ICS to a file, list the cached holidays, or import an `.ics` file you provide.

### `help`

```
use-or-lose help
```

Prints the full built-in help with examples. Equivalent to `use-or-lose --help` (which also accepts `--version`).

**Global notes:**

- Data directory: Linux `~/.local/share/use-or-lose`, or `$XDG_DATA_HOME/use-or-lose` if set. Windows `%LOCALAPPDATA%\use-or-lose`; if `LOCALAPPDATA` is unset or empty, `%XDG_DATA_HOME%\use-or-lose` when set, otherwise `~\AppData\Local\use-or-lose`. `--data-dir` overrides for one command.
- A default-store command checks for the pre-rename `fedleave` directory beside the default folder; automatic cutover is disabled, so it prints a `Default-store adoption: ... Automatic cutover is blocked` warning and refuses fallback writes. See [CLI manual — Chapter 1](Operator-Manual-CLI#1-install-launch-and-choose-a-ledger) for the manual migration.
- Backups: every modifying operation creates a timestamped backup of the JSON file first and writes atomically.
- Exit codes: `0` success · `1` general error · `2` syntax or usage error · `3` JSON validation error · `4` file read/write error · `8` rollover error · `9` holiday fetch/import/generation error.
## JSON Output Reference

This chapter documents the machine-readable output produced by commands that accept `--json`.
It is intended as a programming reference for scripts, agents, dashboards, and import/reconciliation workflows.

General rules:

- JSON is written to standard output as a single JSON document.
- JSON mode uses plain output rather than Rich formatting, so output can be parsed directly by tools such as `jq` or Python's `json` module.
- Diagnostic errors are still written as human-readable messages unless otherwise noted.
- A successful JSON command exits with code `0`.
- Validation failures, ambiguous commands, missing files, and usage errors keep the same exit codes documented elsewhere in this README.
- Commands that modify data still create backups and perform atomic writes exactly as they do in human-readable mode.
- Field names are stable for automation. New fields may be added in later versions, so consumers should ignore unknown fields.
- Hour values are JSON numbers and represent decimal hours.
- Date values are ISO `YYYY-MM-DD` strings. CLI date options also accept `today` as shorthand for the current local date. Timestamps are ISO date-time strings as produced by Python.
- Category and direction values use the same names as the CLI: for example `annual`, `sick`, `credit`, `earned`, `used`, `worked`, `forced_increase`, `forced_decrease`, and `starting_balance`.

Commands with native JSON output (verified against Use or Lose 1.1.1):

- `init` (preview or creation result)
- `add`
- `set-day`
- `accrual-change`
- `force-balance`
- `expirations`
- `expiration-extend`
- `check-for-updates`
- `reconcile`
- `correct`
- `void`
- `list`
- `years`
- `balance`
- `use-or-lose` (and its alias `use-or-loose`)
- `pay-period`
- `pay-periods`
- `month`
- `activity`
- `compare-leave-balances`
- `validate`
- `rollover`
- `carryover-status`
- `carryover-reconcile`
- `snapshot` (requires `--json`)
- `import-data` (dry-run preview and results)

Commands without `--json`:

- `starting-balance set`
- `export-data`
- `import-wms-http`
- `types`
- `holidays` (all subcommands)
- `help`

### Shared Objects

Transaction object:

```json
{
  "id": "20260310-001",
  "date": "2026-03-10",
  "category": "annual",
  "direction": "used",
  "hours": 4.0,
  "description": "Medical appointment",
  "status": "planned",
  "source": "manual",
  "created_at": "2026-06-30T01:00:00.000000",
  "updated_at": "2026-06-30T01:00:00.000000",
  "expiration_date": null,
  "expiration_pay_period": null,
  "earned_transaction_id": null
}
```

Transaction fields:

- `id`: Unique transaction ID, generated from transaction date plus a sequence number.
- `date`: Transaction date.
- `category`: Leave category.
- `direction`: Transaction direction.
- `hours`: Decimal hours.
- `description`: Free-text description.
- `status`: Transaction status.
- `source`: Transaction source, such as `manual`, `clocking-report`, `wms-http`, or `correction`.
- `created_at`: Creation timestamp.
- `updated_at`: Last update timestamp.
- `expiration_date`: Expiration date for expiring leave categories, or `null`.
- `expiration_pay_period`: Expiration pay period number, or `null`.
- `earned_transaction_id`: Linked earned transaction ID for expiration workflows, or `null`.

Legacy `void`, `void_reason`, `replaces_transaction_id`, `correction_reason`, and `reconcile_history` fields are removed automatically. Transactions marked as void are deleted from the active leave-year data file.

Balance map:

```json
{
  "admin": 0.0,
  "annual": 30.0,
  "comp": 0.0,
  "credit": 0.0,
  "sick": 36.0
}
```

Balance maps use category names as keys and decimal hour values as values. They may include all known categories, even when values are zero.

Activity object:

```json
{
  "earned": {
    "annual": 6.0,
    "sick": 4.0
  },
  "used": {
    "annual": 4.0
  },
  "worked": {},
  "net": {
    "annual": 2.0,
    "sick": 4.0
  }
}
```

Activity maps use category names as keys and decimal hour totals as values.

Pay period object:

```json
{
  "pay_period_number": 1,
  "start_date": "2026-01-11",
  "end_date": "2026-01-24",
  "accrual_date": "2026-01-24"
}
```

The pay period object comes from the leave-year file's `pay_periods` list.

### `add --json`

Command:

```bash
use-or-lose add --year 2026 --date 2026-03-10 --category annual --used 4 --description "Medical appointment" --json
```

Success output:

```json
{
  "action": "added",
  "year": 2026,
  "transaction_id": "20260310-001",
  "transaction": {
    "id": "20260310-001",
    "date": "2026-03-10",
    "category": "annual",
    "direction": "used",
    "hours": 4.0,
    "description": "Medical appointment",
    "status": "planned",
    "source": "manual",
    "created_at": "2026-06-30T01:00:00.000000",
    "updated_at": "2026-06-30T01:00:00.000000",
    "expiration_date": null,
    "expiration_pay_period": null,
    "earned_transaction_id": null
  },
  "replaced_transaction_ids": [],
  "automatic_accruals_posted": 0
}
```

Fields:

- `action`: Always `added`.
- `year`: Leave year file written.
- `transaction_id`: ID of the created transaction.
- `transaction`: Full created transaction object.
- `replaced_transaction_ids`: IDs removed by `--authoritative`. Empty when `--authoritative` does not replace anything.
- `automatic_accruals_posted`: Always `0` for `add`; included for consistency with workflow consumers.

### `reconcile --json`

Command:

```bash
use-or-lose reconcile --date 2026-03-10 --category credit --direction earned --hours 1.5 --reason "March clocking report" --json
```

Success output when a transaction is added:

```json
{
  "action": "added",
  "year": 2026,
  "transaction_id": "20260310-001",
  "date": "2026-03-10",
  "category": "credit",
  "direction": "earned",
  "hours": 1.5,
  "status": "reconciled",
  "source": "clocking-report",
  "reason": "March clocking report"
}
```

Success output when exactly one matching active transaction is updated:

```json
{
  "action": "updated",
  "year": 2026,
  "transaction_id": "20260310-001",
  "date": "2026-03-10",
  "category": "credit",
  "direction": "earned",
  "hours": 1.5,
  "status": "reconciled",
  "source": "clocking-report",
  "reason": "March clocking report"
}
```

Ambiguous output:

```json
{
  "action": "ambiguous",
  "year": 2026,
  "date": "2026-03-10",
  "category": "credit",
  "direction": "earned",
  "matching_transaction_ids": [
    "20260310-001",
    "20260310-002"
  ],
  "message": "Multiple active matching transactions found; rerun with --id."
}
```

Ambiguous output exits with code `2`. No data is written. Rerun with `--id TRANSACTION_ID` to update a specific matching transaction.

Fields:

- `action`: `added`, `updated`, or `ambiguous`.
- `year`: Leave year inferred from `date`.
- `transaction_id`: Added or updated transaction ID. Not present for `ambiguous`.
- `matching_transaction_ids`: Candidate IDs for ambiguous matches.
- `date`, `category`, `direction`, `hours`, `status`, `source`, `reason`: Reconciled transaction values.
- `message`: Human-readable explanation for ambiguous JSON results.

When `action` is `updated`, the existing transaction is updated in place. Prior values are not retained.

### `correct --json`

Command:

```bash
use-or-lose correct --id 20260310-001 --hours 3 --reason "Only used 3 hours" --json
```

Success output:

```json
{
  "action": "corrected",
  "year": 2026,
  "original_transaction_id": "20260310-001",
  "transaction_id": "20260310-001",
  "transaction": {
    "id": "20260310-001",
    "date": "2026-03-10",
    "category": "annual",
    "direction": "used",
    "hours": 3.0,
    "description": "Only used 3 hours",
    "status": "reconciled",
    "source": "correction",
    "created_at": "2026-06-30T01:00:00.000000",
    "updated_at": "2026-06-30T01:00:00.000000",
    "expiration_date": null,
    "expiration_pay_period": null,
    "earned_transaction_id": null
  },
  "reason": "Only used 3 hours"
}
```

Preview command:

```bash
use-or-lose correct --id 20260310-001 --hours 3 --reason "Only used 3 hours" --preview --json
```

Preview output:

```json
{
  "action": "preview",
  "original_transaction_id": "20260310-001",
  "replacement": {
    "date": "2026-03-10",
    "category": "annual",
    "direction": "used",
    "hours": 3.0
  },
  "would_update_transaction_id": "20260310-001"
}
```

Fields:

- `action`: `corrected` or `preview`.
- `year`: Leave year written. Present for applied corrections.
- `original_transaction_id`: Corrected transaction ID.
- `transaction_id`: ID preserved by the in-place correction.
- `transaction`: Full final transaction object.
- `replacement`: Preview of the final values retained for compatibility with existing preview consumers.
- `would_update_transaction_id`: ID that would be updated by a preview.
- `reason`: Sanitized correction reason.

### `void --json`

Command:

```bash
use-or-lose void --id 20260310-002 --reason "Entered in error" --json
```

Success output:

```json
{
  "action": "deleted",
  "year": 2026,
  "transaction_id": "20260310-002",
  "deleted_transaction_ids": [
    "20260310-002"
  ],
  "reason": "Entered in error",
  "file": "/home/user/.local/share/use-or-lose/leave_years/2026.json"
}
```

Fields:

- `action`: Always `deleted`.
- `year`: Leave year file containing the transaction.
- `transaction_id`: Deleted transaction ID.
- `deleted_transaction_ids`: List containing the deleted ID.
- `reason`: Optional compatibility input echoed in the result; it is not retained.
- `file`: Leave-year JSON file path that was written.

### `balance --json`

Command:

```bash
use-or-lose balance --year 2026 --as-of 2026-03-10 --json
```

Success output:

```json
{
  "year": 2026,
  "as_of": "2026-03-10",
  "projected": false,
  "project_to": null,
  "balances": {
    "admin": 0.0,
    "annual": 30.0,
    "comp": 0.0,
    "credit": 0.0,
    "sick": 36.0
  },
  "automatic_accruals_posted": 0,
  "automatic_accruals_posted_through": "2026-03-10",
  "use_or_lose": null
}
```

Use-or-lose command:

```bash
use-or-lose balance --year 2026 --use-or-lose --json
use-or-lose use-or-lose --year 2026 --json
```

Both commands return the same payload schema. The dedicated `use-or-lose` command always projects to the leave year end and is the path used by the month report graphic and GUI.

### `use-or-lose --json`

Command:

```bash
use-or-lose use-or-lose --year 2026 --json
```

Success output:

```json
{
  "year": 2026,
  "as_of": "2027-01-09",
  "projected": true,
  "project_to": "2027-01-09",
  "balances": {
    "annual": 166.0,
    "sick": 124.0
  },
  "automatic_accruals_posted": 0,
  "automatic_accruals_posted_through": "2027-01-09",
  "use_or_lose": {
    "carryover_limit": 240.0,
    "annual_carryover": 166.0,
    "use_or_lose": 0.0
  }
}
```

Fields:

- `year`: Requested leave year.
- `as_of`: Always the leave year end date.
- `projected`: Always `true`.
- `project_to`: Leave year end date.
- `balances`: Projected balances at leave year end.
- `automatic_accruals_posted`: Number of automatic annual/sick accrual transactions computed in memory before calculating the projection.
- `automatic_accruals_posted_through`: Leave year end date used for automatic accrual posting.
- `use_or_lose`: Use-or-lose payload with carryover limit, projected annual carryover, and projected annual leave lost above the limit.

### `pay-period --json`

Command:

```bash
use-or-lose pay-period --year 2026 --date 2026-01-20 --daily --json
```

Success output:

```json
{
  "year": 2026,
  "date": "2026-01-20",
  "pay_period": {
    "pay_period_number": 1,
    "start_date": "2026-01-11",
    "end_date": "2026-01-24",
    "accrual_date": "2026-01-24"
  },
  "activity": {
    "pay_period": {
      "pay_period_number": 1,
      "start_date": "2026-01-11",
      "end_date": "2026-01-24",
      "accrual_date": "2026-01-24"
    },
    "earned": {
      "annual": 6.0,
      "sick": 4.0
    },
    "used": {},
    "worked": {},
    "net": {
      "annual": 6.0,
      "sick": 4.0
    }
  },
  "daily_activity": [
    {
      "date": "2026-01-11",
      "earned": {},
      "used": {},
      "net": {}
    }
  ],
  "ending_balances": {
    "annual": 16.0,
    "sick": 24.0
  },
  "automatic_accruals_posted": 0,
  "automatic_accruals_posted_through": "2026-01-24"
}
```

Fields:

- `year`: Requested leave year.
- `date`: Date used to select the pay period.
- `pay_period`: Pay period containing `date`.
- `activity`: Activity object for the whole pay period. This object also includes `pay_period`.
- `daily_activity`: List of per-day activity objects when `--daily` is passed; otherwise `null`.
- `ending_balances`: Balance map through the pay period end date.
- `automatic_accruals_posted`: Number of automatic annual/sick accrual transactions computed in memory for the period. For leave years initialized with current versions, this is usually `0` because `init` creates the full year's accrual rows.
- `automatic_accruals_posted_through`: Period accrual date or end date used for automatic accrual posting.

### `pay-periods --json`

Command:

```bash
use-or-lose pay-periods --year 2026 --json
```

Success output:

```json
{
  "year": 2026,
  "pay_periods": [
    {
      "pay_period": {
        "pay_period_number": 1,
        "start_date": "2026-01-11",
        "end_date": "2026-01-24",
        "pay_date": "2026-01-30",
        "accrual_date": "2026-01-24"
      },
      "activity": {
        "pay_period": {
          "pay_period_number": 1,
          "start_date": "2026-01-11",
          "end_date": "2026-01-24",
          "pay_date": "2026-01-30",
          "accrual_date": "2026-01-24"
        },
        "earned": {
          "annual": 6.0,
          "sick": 4.0
        },
        "used": {},
        "worked": {},
        "net": {
          "annual": 6.0,
          "sick": 4.0
        }
      },
      "ending_balances": {
        "annual": 16.0,
        "sick": 24.0
      }
    }
  ],
  "automatic_accruals_posted": 0,
  "automatic_accruals_posted_through": "2027-01-09"
}
```

Fields:

- `year`: Requested leave year.
- `pay_periods`: List of pay period summaries in leave-year order.
- `pay_periods[].pay_period`: Pay period object, including `pay_date`. Older data files that do not contain `pay_date` are normalized in command output.
- `pay_periods[].activity`: Activity object for that pay period.
- `pay_periods[].ending_balances`: Balance map through that pay period's end date.
- `automatic_accruals_posted`: Number of automatic annual/sick accrual transactions computed in memory before producing the summary. For leave years initialized with current versions, this is usually `0` because `init` creates the full year's accrual rows.
- `automatic_accruals_posted_through`: Final pay period accrual date or end date.

### `month --json`

Command:

```bash
use-or-lose month --year 2026 --month 7 --json
```

Selected output:

```json
{
  "year": 2026,
  "month": 7,
  "today": "2026-07-07",
  "month_start": "2026-07-01",
  "month_end": "2026-07-31",
  "calendar_start": "2026-06-28",
  "calendar_end": "2026-08-01",
  "days": [
    {
      "date": "2026-07-17",
      "in_display_month": true,
      "holiday_name": null,
      "is_today": false,
      "is_payday": true,
      "is_pay_period_end": false,
      "entries": [],
      "display_lines": []
    }
  ],
  "pay_periods": [
    {
      "number": 14,
      "start": "2026-07-12",
      "end": "2026-07-25",
      "pay_date": "2026-07-31",
      "touches_display_month": true,
      "totals": {}
    }
  ],
  "pay_dates": ["2026-07-17", "2026-07-31"],
  "pay_period_end_dates": ["2026-07-11", "2026-07-25"],
  "balance_as_of_today": {
    "as_of": "2026-07-07",
    "balances": {
      "annual": 80.0,
      "sick": 64.0
    }
  },
  "projected_balance": {
    "project_to": "2027-01-09",
    "balances": {
      "annual": 152.0,
      "sick": 112.0
    },
    "use_or_lose": {
      "carryover_limit": 240.0,
      "annual_carryover": 152.0,
      "use_or_lose": 0.0
    }
  }
}
```

Fields:

- `year`: Requested leave year.
- `month`: Requested calendar month number.
- `today`: Local date when the command ran.
- `month_start` / `month_end`: First and last date in the requested month.
- `calendar_start` / `calendar_end`: Sunday-to-Saturday display range around the requested month.
- `days`: One object per calendar day in the display range.
- `days[].is_payday`: `true` on pay dates. By default, pay dates are Fridays in the week where the pay period does not end.
- `days[].is_pay_period_end`: `true` on pay period ending dates.
- `days[].is_today`: `true` on the local date when the command ran.
- `pay_periods`: Pay periods touching the calendar display range, including `pay_date` and period totals.
- `pay_dates`: Pay dates in the calendar display range.
- `pay_period_end_dates`: Pay period ending dates in the calendar display range.
- `balance_as_of_today`: Balance-map payload for today.
- `projected_balance`: Year-end projected balance payload, including use-or-lose values.
- `automatic_accruals_posted`: Number of automatic annual/sick accrual transactions computed in memory before producing the month.
- `automatic_accruals_posted_through`: Calendar display end date used for automatic accrual posting.

The `UseOrLoseMonthReportGraphic` companion application consumes this payload directly. For compatibility with older `use-or-lose` executables, it can still calculate balances with separate `balance --json` calls when the enriched balance fields are missing.

### `activity --json`

Command:

```bash
use-or-lose activity --year 2026 --date 2026-03-10 --json
```

Success output when activity exists:

```json
{
  "year": 2026,
  "date": "2026-03-10",
  "activity": {
    "earned": {},
    "used": {
      "annual": 4.0
    },
    "net": {
      "annual": -4.0
    }
  },
  "has_activity": true
}
```

Success output when no activity exists:

```json
{
  "year": 2026,
  "date": "2026-03-11",
  "activity": {
    "earned": {},
    "used": {},
    "net": {}
  },
  "has_activity": false
}
```

In JSON mode, no-activity results exit with code `0`. In human-readable mode, the command prints a no-activity message and exits with code `0`.

Fields:

- `year`: Requested leave year.
- `date`: Requested date.
- `activity`: Daily activity object. Daily activity includes `earned`, `used`, and `net`.
- `has_activity`: Boolean flag indicating whether any activity map has entries.

### `validate --json`

Command:

```bash
use-or-lose validate --json
```

Success output with no issues:

```json
{
  "ok": true,
  "results": [
    {
      "file": "2026.json",
      "year": 2026,
      "ok": true,
      "issues": [],
      "applied": false
    }
  ]
}
```

Output with issues:

```json
{
  "ok": false,
  "results": [
    {
      "file": "2026.json",
      "year": 2026,
      "ok": false,
      "issues": [
        {
          "type": "date",
          "path": "transactions[0].date",
          "message": "Non-canonical date: 2026-3-10",
          "fix": {
            "date": "2026-03-10"
          }
        }
      ],
      "applied": false
    }
  ]
}
```

Fields:

- `ok`: `true` only when all checked leave-year files have no issues.
- `results`: One object per leave-year JSON file.
- `results[].file`: File name.
- `results[].year`: Leave year from the file name.
- `results[].ok`: `true` when that file has no issues.
- `results[].issues`: List of validation issues.
- `results[].issues[].type`: Issue category, such as `date`, `category`, `direction`, or `starting_balances`.
- `results[].issues[].path`: JSON path-like location of the issue.
- `results[].issues[].message`: Human-readable issue message.
- `results[].issues[].fix`: Suggested automatic fix when available.
- `results[].applied`: `true` when `--apply --json` wrote automatic fixes for that file.
- `results[].write_error`: Present only when applying fixes failed.

Exit behavior:

- Exits `0` when `ok` is `true`.
- Exits `2` when `ok` is `false`.
- In JSON mode, the command never prompts interactively. It applies fixes only when `--apply` is passed.

### `rollover --json`

`use-or-lose rollover --from-year 2026 --to-year 2027 --preview --json` returns the
same accounting preview as `init --from-year 2026 --year 2027 --preview --json`.
See [`init`](#init-create-a-new-leave-year) in the detailed command notes for preview fields,
category policies, dates, fingerprints, create-only apply and reconciliation.
The historical annual/sick summary fields remain available. `created_file` is
null and `created_transaction_ids` is empty during preview; apply fills them.

### `init --json`

Preview (`--preview` required for a read-only pass; without it, `--json` reports the creation result):

```json
{
  "initialization_mode": "carryover",
  "source_leave_year": 2026,
  "from_year": 2026,
  "to_year": 2027,
  "source_start": "2026-01-11",
  "source_end": "2027-01-09",
  "leave_year_start": "2027-01-10",
  "leave_year_end": "2028-01-08",
  "pay_period_count": 26,
  "opening_balances": {"annual": 240.0, "sick": 284.0, "..."},
  "categories": {"annual": {...}},
  "adjustments": [{"category": "annual", "hours": 27.0, "reason": "cap", "..."}],
  "lots": [...],
  "warnings": [...],
  "source_fingerprint": "...",
  "preview_fingerprint": "...",
  "annual_balance": 267.0,
  "sick_balance": 284.0,
  "carryover_limit": 240.0,
  "carry_forward": 240.0,
  "forfeiture": 27.0,
  "created_file": null,
  "created_transaction_ids": [],
  "action": "preview"
}
```

Fields operators and scripts use: `initialization_mode` (`manual` or `carryover`), `opening_balances`, `adjustments` (cap reductions with category, hours, reason), `lots` (retained lots with origin dates and deadlines), `warnings`, `source_fingerprint`, `preview_fingerprint`, and `action` (`preview` or `applied`). On apply, `created_file` names the new leave-year file and `created_transaction_ids` lists the generated opening records.

### `set-day --json`

```json
{
  "action": "set-day",
  "year": 2026,
  "date": "2026-07-08",
  "authoritative": true,
  "changed": [
    {"category": "annual", "value": -5.0, "direction": "used", "hours": 5.0,
     "comment": "", "transaction_id": "20260708-001"}
  ],
  "removed_transaction_ids": [],
  "created_transaction_ids": ["20260708-001"]
}
```

`changed` lists each supplied category with its signed value, resulting direction and hours, and the transaction ID. `removed_transaction_ids` are the replaced entries; `created_transaction_ids` are the new ones.

### `snapshot --json`

The canonical read-only snapshot consumed by the chart and analytics companions. Top-level fields: `schema_version`, `leave_year`, `leave_year_start`, `leave_year_end`, `pay_period_count`, `pay_periods` (each with `pay_period_number`, `start_date`, `end_date`, `pay_date`, `accrual_date`), category series, and transactions. `snapshot --year YEAR --json` is the only form; it never writes.

### `carryover-status --json`

```json
{
  "ok": true,
  "stale": [
    {
      "year": 2027,
      "source_year": 2026,
      "state": "stale",
      "source_changed": true,
      "stored_source_fingerprint": "...",
      "current_source_fingerprint": "...",
      "acknowledged_source_fingerprint": null,
      "recomputed_opening_balances": {"annual": 240.0, "..."},
      "reductions": [{"category": "annual", "hours": 27.0, "reason": "cap", "..."}]
    }
  ]
}
```

`stale` lists each linked year whose stored creation fingerprint no longer matches the recomputed source; `recomputed_opening_balances` and `reductions` show the effect of the source change. An empty `stale` list means every linked year is current.

### `carryover-reconcile --json`

`--preview` returns the read-only plan: old and new openings and lots, removed lot IDs, changed years and every affected successor, plus a `preview_fingerprint`. Applying with `--expected-fingerprint` reports the same plan with the applied result. On an interrupted apply, the journal keeps the operation recoverable and the result reports `RECOVERY_REQUIRED`; run `carryover-reconcile --year YEAR --recover` before anything else.

### `years --json`

```json
{
  "years": [
    {"leave_year": 2026, "start_date": "2026-01-11", "end_date": "2027-01-09",
     "valid": true, "carryover_eligible": true}
  ],
  "visible_categories": ["annual", "comp", "credit", "overtime", "sick", "travel_comp"],
  "warnings": []
}
```

One entry per leave-year file, with validity and carryover eligibility; `visible_categories` are the categories with nonzero activity across the store.

### `compare-leave-balances --json`

```json
{
  "ok": true,
  "category": "annual",
  "title": "Annual Leave",
  "as_of": "2026-12-04",
  "y_axis": {"min": 0, "max": 400},
  "point_count": 2,
  "max_value_hours": 378.0,
  "years": [2026, 2027],
  "points": [
    {"year": 2026, "value": 249.0, "leave_year_start": "2026-01-11", "leave_year_end": "2027-01-09"}
  ]
}
```

The points and scale the yearly comparison charts render, one point per leave year.

### `expirations --json`

Top-level `parental` report plus the expiring-lot list. The `parental` report includes `as_of`, `ppl_available_hours`, `ppl_usable_hours` (null until FMLA history is reviewed), `ppl_windows` (grant, dates, scheduled and potential loss per window), `warnings` (for example `INCOMPLETE_FMLA_HISTORY`), and the `fmla` object with `balance`, `used_hours`, `remaining_hours`, `known_remaining_hours`, `limit_hours`, `limit_workweeks`, `weekly_hours`, `history_complete_from`, `history_status`, and `schedule_status`. The lots list carries each earned lot's remaining hours, inclusive expiration date, pay periods remaining, and needed use rate.

### `accrual-change --json` and `force-balance --json`

Both return the written result as named fields (year, category, effective date, hours, reason/comment, and the created or updated transaction details), in the same shape as their human-readable confirmation.

### `list --json`

Year metadata first — `schema_version`, `leave_year`, `leave_year_start`, `leave_year_end`, `pay_period_count`, `pay_periods` — followed by the active transaction rows with their IDs, dates, categories, directions, hours, descriptions, statuses and sources.

### `import-data --json`

`--dry-run` previews with no writes: `status`, `preview_fingerprint`, `changes`, `affected_years`, `warnings` and `conflicts`. A ready preview exits 0; a conflict exits 2 and preserves both copies. Applying with `--expected-fingerprint` reports the applied result; an interrupted import reports `RECOVERY_REQUIRED`, resolved with `import-data --recover`.
### Parsing Examples

Python example:

```python
import json
import subprocess

result = subprocess.run(
    [
        "use-or-lose",
        "balance",
        "--year",
        "2026",
        "--as-of",
        "2026-03-10",
        "--json",
    ],
    check=True,
    capture_output=True,
    text=True,
)

payload = json.loads(result.stdout)
annual_balance = payload["balances"]["annual"]
posted = payload["automatic_accruals_posted"]
```

Shell example:

```bash
use-or-lose balance --year 2026 --as-of 2026-03-10 --json | jq '.balances.annual'
```

Error-handling example:

```python
import json
import subprocess

result = subprocess.run(
    ["use-or-lose", "validate", "--json"],
    capture_output=True,
    text=True,
)

if result.stdout:
    payload = json.loads(result.stdout)
else:
    payload = None

if result.returncode == 0:
    print("valid")
elif result.returncode == 2 and payload is not None:
    for file_result in payload["results"]:
        for issue in file_result["issues"]:
            print(file_result["file"], issue["path"], issue["message"])
else:
    raise RuntimeError(result.stderr or result.stdout)
```

## Related pages

- Walkthroughs: [CLI Operator Manual](Operator-Manual-CLI) — install and launch (Ch. 1), starting a year (Ch. 2), recording and correcting activity (Ch. 3), balances and reports (Ch. 4), year-end and maintenance (Ch. 5), PPL/FMLA (Ch. 6), backup and move (Ch. 7), JSON and scripting (Ch. 8), troubleshooting (Ch. 9).
- Administrator track: [JSON file definitions](Admin-Manual-JSON-File-Definitions) for the datastore and portable archive structures; [File locations](Admin-Manual-File-Locations); [MCP administration](Admin-Manual-MCP-Administration) for the MCP server's policy and launch configuration.
- MCP tool catalog and `use-or-lose-mcp` launch options: [MCP Operator Manual](Operator-Manual-MCP).
- This reference was rebuilt against the supported release, Use or Lose 1.1.1, from the installed executables' own help output and verified example runs on disposable data.