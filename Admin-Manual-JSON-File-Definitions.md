# JSON file definitions

All files are UTF-8 JSON. Key order is not significant on disk; comparisons use
canonical (sorted-key) serialization.

## config.json

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `schema_version` | int | 1 | Config schema |
| `user.display_name` | str | `User` | Display name |
| `user.timezone` | str | `America/New_York` | Calendar time zone |
| `defaults.annual_leave_accrual_hours` | float | 6.0 | Annual accrual per pay period |
| `defaults.sick_leave_accrual_hours` | float | 4.0 | Sick accrual per pay period |
| `defaults.time_increment_hours` | float | 0.25 | Entry increment |
| `defaults.workday_start/end`, `lunch_start/end` | str | `07:00`/`15:30`/`11:30`/`12:00` | Work tour |
| `defaults.normal_workdays` | list[str] | mon–fri | Weekly schedule |
| `holidays.enabled/country/source_preference/ics_url/cache_enabled/cache_dir/allow_manual_override/include_observed_dates/mark_actual_and_observed/fail_if_holidays_unavailable` | mixed | US, OPM ICS, cache on | Holiday policy |
| `rules` | dict | `DEFAULT_RULES` | Per-category rules (carryover caps, expiration windows, extensions, reminders) |

## leave_years/<year>.json — the ledger

| Field | Type | Meaning |
| --- | --- | --- |
| `schema_version` | int | 1 |
| `leave_year` | int | The federal leave year (e.g. 2026) |
| `leave_year_start` / `leave_year_end` | ISO date | Inclusive year bounds |
| `pay_period_count` | int | 26 or 27 |
| `pay_periods` | list | Each: `pay_period_number`, `start_date`, `end_date`, `pay_date`, `accrual_date` |
| `annual_leave_accrual_hours` / `sick_leave_accrual_hours` | float | Base accrual rates |
| `starting_balances` | dict | Authoritative opening quantities per category |
| `carryover_from_previous_year` | dict | Audit metadata: the carried quantities |
| `transactions` | list | The rows below |
| `holidays` | list | The year's federal holidays |
| `initialization` | dict | Lineage: `mode`, `method`, `source_leave_year`, `source_cutoff`, `source_fingerprint`, `acknowledged_source_fingerprint`, `baseline_as_of` |
| `rollover_status` | dict | `rolled_from_previous_year`, `rolled_to_next_year`, `rollover_completed_at` |

### A transaction row

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | str | Date-based unique id, e.g. `20260116-001` |
| `date` | ISO date | Effective date |
| `category` | str | annual, sick, credit, comp, travel_comp, restored_annual, time_off_award, ppl, fmla, religious_comp, overtime, admin, lwop, military, court, excused, holiday, flex, other |
| `direction` | str | earned, used, worked, adjusted, expired, forfeited, paid_out, starting_balance, restored, corrected, reconciled, forced_increase, forced_decrease |
| `hours` | float | Nonnegative hours |
| `description` | str | Free text |
| `status` | str | planned, requested, approved, denied, worked, submitted, certified, reconciled, cancelled |
| `source` | str | manual, set-day, forced-balance, auto_accrual, expiration-rollover, correction, expiration-engine, … |
| `created_at` / `updated_at` | str | Audit timestamps |
| `expiration_date` | ISO date or null | **Inclusive** last eligible usage date for expiring lots |
| `expiration_pay_period` | int or null | Alternative period-based expiry |
| `earned_transaction_id` | str or null | Links usage to its earned lot |
| `expiration_extension_reason` / `expiration_extended_at` | mixed | Approved extension provenance |
| *(extras)* | any | Preserved unknown fields (carryover chain, origin metadata, allocations) |

Generated rows keep their provenance: carryover lots carry
`origin_leave_year`, `origin_transaction_id`, `origin_earned_hours`,
`carried_from_transaction_id`, `carryover_chain`, and `carryover_generated: true`.

## holiday_cache/federal_holidays_<year>.json

The federal holiday list with `generated_at`; the calendar only marks holidays
from this cache (or the bundled rules).

## The export archive (export-data)

One JSON document: `{"schema_version": 1, "exported_at": …, "config": …,
"leave_years": {"<year>": …}, "holiday_cache": {…}}`. `import-data` accepts it
plus single leave-year backups.

## Android generation store

| File | Meaning |
| --- | --- |
| `active.json` | `{schema_version, generation_id, committed_at, fingerprint}` — the pointer |
| `generations/<tree-digest>/` | Complete immutable store snapshots (same canonical files) |
| `candidates/` | Staged candidate before activation |
| `recovery.json` | Recovery state after an interrupted publish |
