# Using the CLI

## Creating a New Leave Year

Choose **Manual Starting Balances** or **Carry Over From Previous Leave Year**.
Both are create-only: an existing destination is refused with `DESTINATION_EXISTS`.
The CLI is the sole writer of canonical `leave_years/*.json` ledgers. Calendar
uses its selected CLI executable and data directory for discovery, preview and
creation; chart companions and analytics consume the same read-only snapshots.

### Manual Starting Balances

Use manual mode for a fresh start, an independent baseline, or an unavailable or
incomplete older ledger. Legacy `init` remains manual by default, with no prompt
and no generic no-carryover warning. `--manual` is an optional explicit synonym:

```bash
use-or-lose init --year 2027 --leave-year-start 2027-01-10 --annual-start 120 --sick-start 600 --travel-comp-start 40 --data-dir /path/to/data --json
```

Manual mode never reads an older year, even if one exists or is corrupt. Its
`initialization` metadata records `mode=manual`, `method=manual` and
`source_leave_year=null`. This boundary remains authoritative when older files
are later discovered or edited. A successor explicitly carried from this manual
year starts with its eligible state; it never reaches across the manual boundary.
Unspecified balances default to zero. Values must be finite, nonnegative, and
compatible with the configured time increment (normally 0.25 hours).

A manual 40-hour travel-comp opening remains numerically 40 hours. It does not
invent a dated earning lot or expiration. Expiration reports identify
`MISSING_LOT_PROVENANCE`; enter valid original dated earning records as part of
an explicit baseline correction before relying on lot expiration tracking.
Do not add an earning credit on top of the same undated opening quantity.

Calendar's **Start New Leave Year** dialog defaults to manual mode with
**No Previous Leave Year**. The **GUI only** displays a confirmation warning that
previous-year balances, earned dates, earning/lot history and expiration
information will not be imported, even when there are no older files. Canceling
creates nothing. Ordinary manual CLI commands do not display that warning.

### Carry Over From Previous Leave Year

Select the immediately previous leave-year identifier explicitly. Preview first:

```bash
use-or-lose init --from-year 2026 --year 2027 --preview --json --data-dir /path/to/data
use-or-lose init --from-year 2026 --year 2027 --expected-fingerprint PREVIEW_FINGERPRINT --json --data-dir /path/to/data
```

Replace `PREVIEW_FINGERPRINT` with the value returned by the first command.
Applying directly without a fingerprint is also supported; the CLI computes and
validates its plan under the datastore writer lock. Calendar always submits the
reviewed fingerprint. A changed source, destination or policy rejects a reviewed
apply with `STALE_PREVIEW`; preview again. `rollover --from-year 2026 --to-year
2027` uses the same service and JSON accounting fields, including `--preview`.

Carryover cannot be combined with `--manual`, `--annual-accrual`, or any explicit
starting-balance flag, **including a zero-valued flag**. An explicitly supplied
`--leave-year-start` must equal the source end plus one day. Missing/corrupt,
noncontiguous or inconsistent source metadata is an error, never a zero balance
or a fallback to another datastore.

The source's actual pay periods determine its closing date. OPM's 2026 year ends
**2027-01-09**, so 2027 starts **2027-01-10**. The 2023 year has **27** periods and
ends **2024-01-13**; 2024 starts **2024-01-14**. January schedule counts are derived
from the biweekly grid. Agencies with different boundaries can explicitly use
`--pay-periods 26` or `--pay-periods 27`; every period must span 14 days and be
contiguous, correctly numbered and within the declared year bounds. Legacy
manual initialization with an arbitrary start retains a 26-period default.

Category policies come from the core registry and configured `rules`:

| Category | Carryover |
| --- | --- |
| Annual | Balance up to `carryover_limit_hours` (default 240); excess is itemized separately. |
| Sick | Full balance by default; a configured carryover limit takes precedence. |
| Credit | Balance up to `max_carryover_hours` (default 24); excess is itemized. |
| Comp, travel comp, restored annual | Remaining eligible original lots, preserving earning dates, original entitlement, expiration and approved extension metadata. Restored annual remains separate from annual. |
| Time-off award | Eligible lots, including nonexpiring awards; configured agency expiration rules apply. |
| Religious comp | A nonzero balance requires an explicit agency `rules.religious_comp.carryover_mode`; unsupported policy is reported. |
| Activity categories | Usage history remains in its original year; it creates no positive opening entitlement. |

Supported registry modes are `balance_carryover`, `lot_carryover`,
`usage_tracking`, and `noncarryable`. Unknown material categories or malformed
policies produce `UNSUPPORTED_CATEGORY_POLICY`. Reductions are reported with
category, hours and reason; they do not fabricate monetary payouts or unsupported
forfeiture rows. Annual 280/limit 240 yields opening 240 and reduction 40; sick
600 carries 600; credit 30/limit 24 yields opening 24 and reduction 6.

Every opening quantity is counted once. `starting_balances` is authoritative;
legacy mirrored `starting_balance` rows are excluded from balance arithmetic,
and `carryover_from_previous_year` is audit metadata. Generated lot records
credit only the remaining entitlement, never a new grant. Origin year/ID,
original earned amount/date, predecessor and chain remain traceable through
successive years. Creation writes only the destination and leaves the source's
historical lots and financial results unchanged. Older forward
`rolled_over_to_transaction_id` links do not hide historical lots.

Stored `expiration_date` is the **inclusive last eligible usage date**;
`expiration_effective_date` is the following day, when use is disallowed.
Original stored deadlines and approved extensions remain authoritative.
Comp/travel deadlines advance through actual 14-day periods; period numbering
uses real 26/27-period boundaries. Restored annual deadlines use successive
leave-year ends, including 27-period years. FIFO allocation rejects use before
earning or after eligibility, splits usage across eligible lots, and preserves
explicit lot links. Warning-only expiration removes availability and reports a
warning without inventing a disposal transaction. Configured expiration or
forfeiture takes effect in the ledger owning that date, once.

PPL uses these same snapshots with fixed calendar-month windows and special
overlap allocation. FMLA follows usage across the explicit ancestry without a
rollover credit. Neither entitlement renews at a leave-year boundary.

### Paid Parental Leave (PPL) and FMLA

Record PPL as a normal dated entitlement, then enter usage. The **earned date
stands for the qualifying birth/placement date** and starts the nonextendable
12-calendar-month use window. A September 1, 2026 grant is usable through
August 31, 2027; unused hours become unavailable September 1. There is no
automatic award, payout, separate event record, or service-obligation tracker.

```bash
use-or-lose add --year 2026 --date 2026-09-01 --category ppl --earned 480 --data-dir /path/to/data
use-or-lose add --year 2026 --date 2026-10-01 --category ppl --used 8 --data-dir /path/to/data
use-or-lose add --year 2026 --date 2026-10-15 --category fmla --used 8 --data-dir /path/to/data
use-or-lose balance --year 2027 --as-of 2027-03-01 --json --data-dir /path/to/data
use-or-lose expirations --year 2027 --category ppl --json --data-dir /path/to/data
```

PPL use consumes FMLA automatically. Enter manual `fmla used` only for
**additional non-PPL FMLA use**. Eight PPL hours and eight additional FMLA hours
produce a `-16` FMLA tracker and eight physical PPL absence hours. Standalone
FMLA adds no absence; record its underlying annual/sick/LWOP absence separately
when appropriate. Same-day manual FMLA and PPL require
`--acknowledge-fmla-overlap`; existing overlaps are retained with warnings.

Calendar's day editor provides the full category names, PPL **Earn/Use**, and
FMLA **Use only**. Switching a new PPL row to Earn suggests an editable 480-hour
standard full-time example; saved values are preserved. The CLI still requires
an explicit amount. The balance status and expiration dialog show window dates,
scheduled use, source identity, loss, FMLA period and coverage warnings. All
authoritative reads and writes use the selected CLI executable/data directory.

The limit is **12 administrative workweeks**, normally 480 hours for a 40-hour
week. A four-day, ten-hour tour remains 480; five ten-hour days give 600. The
configured workday, lunch and normal workdays determine the weekly conversion;
`rules.fmla.weekly_hours` permits an agency-confirmed alternate conversion.
FMLA periods start with first use, independently of PPL grant dates. Future and
unresolved usage is labeled provisional; confirmed periods are also reported.

Capacity is **N/A / JSON null** until prior FMLA history is reviewed and
`rules.fmla.history_complete_from` records its verified start in `config.json`.
Record the actual period origin and all relevant usage, including earlier-year
use. Missing explicitly linked files stop the query with an incomplete-history
error. Reports never create files or repair source history automatically.
These are employee-entered tracking results, not agency eligibility or approval.

See [the PPL/FMLA guide](docs/PARENTAL_LEAVE.md) for coverage, alternate schedules,
overlaps and audit fields. Policy references:
[OPM PPL](https://www.opm.gov/policy-data-oversight/pay-leave/leave-administration/fact-sheets/paid-parental-leave/),
[OPM FMLA](https://www.opm.gov/policy-data-oversight/pay-leave/leave-administration/fact-sheets/family-and-medical-leave/).

### Preview, source edits, and reconciliation

Preview is genuinely read-only, including legacy data: no ledger, backup,
configuration, holiday cache, directory or new lock file is created. Reports
normalize legacy history, resolve linked carryovers and compute missing accruals
on private copies. Existing JSON keys named `automatic_accruals_posted` are
retained for compatibility; during reports they count rows computed in memory.

The deterministic JSON preview includes `initialization_mode`,
`source_leave_year`, source/destination dates, `pay_period_count`,
`opening_balances`, `categories`, `adjustments`, individual `lots`, material
`warnings`, `source_fingerprint` and `preview_fingerprint`. Existing rollover
keys (`carry_forward`, `annual_balance`, `sick_balance`, `forfeiture`,
`created_file`, `created_transaction_ids`) remain available. `forfeiture` is the
legacy name for the reported annual cap reduction; it is not a posted payout.
Errors return a nonzero exit and `{"ok":false,"error":{"code":"...","message":"..."}}`.

An older-year correction, void, extension or applicable policy change can make
later openings stale. Reads recompute linked state in memory with
`STALE_CARRYOVER`; conflicts or missing source files produce an explicit error
instead of a falsely verified balance. Use Calendar’s **Tools > Reconcile Carryover** to review and explicitly apply the
full dependent chain through the selected CLI, or use the CLI commands directly:

```bash
use-or-lose carryover-reconcile --year 2027 --preview --json --data-dir /path/to/data
use-or-lose carryover-reconcile --year 2027 --expected-fingerprint PREVIEW_FINGERPRINT --json --data-dir /path/to/data
```

Reconciliation preserves genuine destination transactions and unknown additive
fields. It lists old/new openings, old/new lots, removed lot IDs, changed years
and all affected successors. Orphan links or usage exceeding the corrected
entitlement yield `CONFLICTING_CARRYOVER` for explicit resolution. Unchanged
reconciliation is a file-preserving no-op. Manual years cannot be silently
converted or linked. Legacy years without initialization metadata load with
unknown ancestry and are never automatically attached to an older file.

For legacy duplicated opening representations, an explicit repair is available:

```bash
use-or-lose carryover-reconcile --year 2027 --repair-openings --preview --json --data-dir /path/to/data
use-or-lose carryover-reconcile --year 2027 --repair-openings --json --data-dir /path/to/data
```

Revised existing files receive backups. Multi-year apply uses a recoverable
`carryover-reconciliation.json` journal; a write failure rolls back the original
ledgers where possible. An interruption leaves `RECOVERY_REQUIRED` rather than
claiming success. Restore the original state before re-previewing:

```bash
use-or-lose carryover-reconcile --year 2027 --recover --json --data-dir /path/to/data
```

Troubleshoot `DESTINATION_EXISTS` with reconciliation for a linked year, not
recreation; `MISSING_SOURCE_YEAR` by restoring the correct source;
`SOURCE_NOT_CONTIGUOUS`/`UNSUPPORTED_PAY_PERIODS` by checking actual schedules;
`MISSING_LOT_PROVENANCE` by correcting the undated baseline explicitly; and
`UNSUPPORTED_CATEGORY_POLICY` by supplying the applicable agency policy.


## Limitations

The program is entirely single user.  I suppose it could be made into a multiple user system with seperate data files for each user, but that has never been my use case.  At your own peril.

I would not be using this application for any thing critical.  For me, it's a fun little experiement.


## Commands

Run `use-or-lose --help` after installation.

Use `use-or-lose --version` to verify the installed backend version.

Date options accept either an ISO date such as `2026-03-10` or the keyword `today`. The `balance` command also accepts `leave-year-end` for `--as-of` and `--project-to`.

## Typical workflow

Initialize a leave year. The leave year start date should be the first day of pay period 1 for that leave year. Annual leave accrual is configured per pay period; sick leave accrues at 4 hours per pay period. Initialization creates the automatic annual and sick leave accrual transactions for the full leave year so future balances and charts can use them immediately.

```bash
use-or-lose init --year 2026 --leave-year-start 2026-01-11 --annual-accrual 6 --annual-start 120 --sick-start 180
```

Record leave usage and overtime as it happens:

```bash
use-or-lose add --date 2026-03-10 --category annual --used 4 --description "Medical appointment"
use-or-lose add --date 2026-03-12 --category overtime --worked 3 --description "Release support"
use-or-lose add --year 2026 --date 2026-03-10 --category annual --used 3 --status reconciled --authoritative --description "Actual leave used"
use-or-lose set-day --date 2026-07-08 --annual -5 --credit 2 --authoritative --json
```

Check balances. If no date is supplied, balances default to today and the leave year is inferred from today. Older data files that are missing automatic accrual rows are computed in memory through the balance date without modifying the ledger.

```bash
use-or-lose balance
use-or-lose balance --year 2026 --as-of 2026-06-01
use-or-lose balance --year 2026 --as-of leave-year-end
use-or-lose use-or-lose --year 2026
```

Check what was earned, used, and worked during the pay period containing a date:

```bash
use-or-lose pay-period --year 2026 --date 2026-06-01
use-or-lose pay-period --year 2026 --date 2026-06-01 --daily
use-or-lose pay-periods --year 2026
use-or-lose month --year 2026 --month 6 --json
```

Export or restore data:

```bash
use-or-lose export-data --output useorlose_backup.json
use-or-lose import-data --input useorlose_backup.json --data-dir /path/to/new_data
```

For an existing datastore, preview **Merge** before applying:

```bash
use-or-lose import-data --input useorlose_backup.json --merge --dry-run --json
use-or-lose import-data --input useorlose_backup.json --merge --expected-fingerprint REVIEWED_HASH
```

The preview does no writes. Its JSON includes `status`, `preview_fingerprint`, `changes`, `affected_years`, `warnings` and `conflicts`. A ready preview exits zero. A conflict exits 2, identifies the affected year and date where applicable, and preserves both copies. A missing backup exits 1 and an unreadable JSON file exits 3. Use `--overwrite` in place of `--merge` to review and explicitly replace only the files included in the backup. Use or Lose keeps pre-replacement copies in the datastore's backups directory. If an import is interrupted and Use or Lose reports `RECOVERY_REQUIRED`, run `use-or-lose import-data --recover` using the same data directory to restore the prior complete store.

Validate and normalize stored JSON data:

```bash
use-or-lose validate --data-dir ~/.local/share/use-or-lose --apply
```

Older leave-year files are migrated automatically. Voided transactions and stored audit-history fields are removed from the active data file on startup or when a custom data store is loaded; the normal pre-write backup is created first.


## Additional Command Examples

Correction (in place):

	use-or-lose correct --id TRANSACTION_ID --hours HOURS --reason "TEXT" [--json] [--show-transaction-ids] --data-dir /path/to/data

	Example:
		use-or-lose correct --id 20260310-001 --hours 3 --reason "Only used 3 hours"

Alternatively, you can correct by transaction date and type (more human-friendly):

	use-or-lose correct --search-date YYYY-MM-DD|today --search-type CATEGORY --hours HOURS --reason "TEXT" [--show-transaction-ids] --data-dir /path/to/data

	Example:
		use-or-lose correct --search-date 2026-06-01 --search-type annual --hours 3 --reason "Adjust entry" --data-dir ./.data

Delete a transaction (legacy `void` command name):

	use-or-lose void --id TRANSACTION_ID --reason "TEXT" [--json] [--show-transaction-ids] --data-dir /path/to/data

	Example:
		use-or-lose void --id 20260310-002 --reason "Entered in error"

Rollover preview/apply:

	use-or-lose rollover --from-year 2026 --to-year 2027 --preview [--json] --data-dir /path/to/data

Validation:

	use-or-lose validate [--apply] [--json] --data-dir /path/to/data

Holiday commands:

	use-or-lose holidays generate --year 2026 [--source python_holidays|opm_ics] --data-dir /path/to/data
	use-or-lose holidays import-ics --year 2026 --file opm-holidays.ics --data-dir /path/to/data
	use-or-lose holidays list --year 2026 --data-dir /path/to/data

Export/import:

	use-or-lose export-data --output useorlose_backup.json --data-dir /path/to/data
	use-or-lose import-data --input useorlose_backup.json --data-dir /path/to/new_data
	use-or-lose import-data --input useorlose_backup.json --merge --data-dir /path/to/data
	use-or-lose import-data --input useorlose_backup.json --overwrite --data-dir /path/to/data

Daily and as-of queries:

	# Current balance as of today
	use-or-lose balance --data-dir /path/to/data

	# Balance as of a specific date
	use-or-lose balance --year 2026 --as-of 2026-06-01 --data-dir /path/to/data
	use-or-lose balance --year 2026 --as-of leave-year-end --data-dir /path/to/data

	# Leave earned/used and overtime worked for the pay period containing a date
	use-or-lose pay-period --year 2026 --date 2026-06-01 --data-dir /path/to/data
	use-or-lose pay-period --year 2026 --date 2026-06-01 --daily --data-dir /path/to/data

	# Leave earned/used and ending balances for every pay period in a year
	use-or-lose pay-periods --year 2026 --data-dir /path/to/data

	# Project end-of-year balance including automatic annual/sick accrual
	use-or-lose balance --year 2026 --use-or-lose --data-dir /path/to/data

	# Project balance to a custom date
	use-or-lose balance --year 2026 --project-to 2026-12-15 --data-dir /path/to/data

	use-or-lose activity --year 2026 --date 2026-01-11 --data-dir /path/to/data