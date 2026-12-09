# Class Reference

This page is the API reference for the Use or Lose software suite's own
classes. It is written for the same audience as the rest of the
**Software Administrator Manual**: someone maintaining, extending, or
integrating against the shared accounting engine. It is not an operator
guide; for how to *use* the software see the
[CLI Operator Manual](Operator-Manual-CLI), the
[Desktop Applications Operator Manual](Operator-Manual-Desktop), the
[Android Operator Manual](Operator-Manual-Android), and the
[MCP Operator Manual](Operator-Manual-MCP).

## Scope and conventions

### What is documented

The **accounting core**, the package `src/useorlose/`, is documented in full.
This is the single point of truth that the CLI, both desktop GUIs, the MCP
server, and the Android app all execute. It covers five domains:

1. **Pure models** — the validated, persistable value objects (`pure_models`,
   `transaction_model`, `transaction_effects`, `categories`).
2. **Configuration** — the `config.json` schema and the per-category policy
   rule models (`config_models`, `config`).
3. **Accounting** — balances, accruals, pay periods, expirations, carryover,
   parental leave, planning, and history (`ledger`, `payperiods`, `expirations`,
   `cross_year`, `parental`, `planning`, `history`, `usage_comparison`,
   `accounting_settings`, `credit_caps`, `allocation`).
4. **Storage and editing** — datastore access, locking, import/export, WMS
   import, and the shared day-editing operations (`storage`, `storage_guard`,
   `default_store`, `locking`, `import_storage`, `importing`, `exporting`,
   `editing`, `wms_import`, `read_api`, `validation`).
5. **Adapters and helpers** — the chart companions (`charting`, `chart_style`),
   the read-only facade (`read_api`), and the MCP server's public classes
   (`mcp.catalog`, `mcp.policy`, `mcp.execution`).

### What is deliberately not documented

- **GUI widget internals.** The desktop layers — `src/useorlose_gui/`
  (Calendar, PySide6), `src/useorlose_analytics/` (Analytics), and the
  `src/useorlose_month_report_graphic/`, `src/<category>_chart/`, and
  `src/yearly_leave_comparison_chart/` renderers — are presentation code. An
  industry-standard API reference for an application suite documents the
  public domain model thoroughly and does not dump every widget. These layers
  are thin consumers of the core; their module layout is described on the
  [Project organization](Admin-Manual-Project-Organization) page. If you need
  to change a screen, read that page and the core classes here.
- **The Typer command layer.** `src/useorlose/commands/` and the `cli.py` /
  `cli_app.py` registrations are command adapter functions (Typer/Click
  callbacks), not classes. Their public surface is the command syntax
  documented in the [CLI command reference](Operator-Manual-CLI-Command-Reference)
  and the [MCP Administration](Admin-Manual-MCP-Administration) page.
- **Standard-library and third-party types.** `typer`, `PySide6`, `dataclasses`,
  `enum`, `portalocker`, `jsonschema`, `PIL`, `rich`, and the like are named
  only in prose where a base class or a parameter type matters. Only Use or
  Lose's own classes have entries.

### Notation

- **Qualified name** — `module.ClassName`, relative to the `src/useorlose/`
  package (for example `pure_models.PureModel`). The MCP classes are relative
  to `src/useorlose/`, so `mcp.policy.Policy`.
- **Base classes** — the immediate superclass, then its ancestors. Most model
  classes derive from `PureModel`, which supplies construction, validation
  tracking, and serialization; `@dataclass(frozen=True)` marks immutable value
  types.
- **Attributes** — the table lists instance attributes (for `dataclass` models,
  these are the declared fields). Required fields have no default; the table
  shows the default for optional fields.
- **Public methods** — every method whose name does not begin with `_`.
  Signatures use the source's own annotations (`str | None`, `tuple[str, ...]`,
  keyword-only markers as in the code). "Raised" lists the exceptions a caller
  can expect in normal use; Python built-ins such as `TypeError` from misuse are
  omitted.
- **State invariants** — the guarantees the class or its producers maintain,
  stated after the methods where they are non-obvious.

## Class index

### Pure models and effects
- [FieldValidationError](#fieldvalidationerror) · [PureModel](#puremodel) ·
  [Transaction](#transaction) · [BalanceEffect](#balanceeffect)

### Configuration
- [UserConfig](#userconfig) · [DefaultsConfig](#defaultsconfig) ·
  [HolidaysConfig](#holidaysconfig) · [Config](#config) ·
  [AnnualRules](#annualrules) · [SickRules](#sickrules) ·
  [CompRules](#comprules) · [TravelCompRules](#travelcomprules) ·
  [CreditRules](#creditrules) · [TimeOffAwardRules](#timeoffawardrules) ·
  [RestoredAnnualRules](#restoredannualrules) ·
  [ReligiousCompRules](#religiouscomprules) · [LeaveYear](#leaveyear) ·
  [CategoryPolicy](#categorypolicy)

### Accounting settings
- [SettingsView](#settingsview) · [SettingsPlan](#settingsplan)

### Carryover and cross-year
- [AccountingError](#accountingerror) · [Snapshot](#snapshot)

### Parental leave
- [WriteIssue](#writeissue) · [ParentalQuestion](#parentalquestion) ·
  [ParentalWriteCheck](#parentalwritecheck)

### Planning (what-if)
- [PlanningWarning](#planningwarning) ·
  [PlanningValidationError](#planningvalidationerror) ·
  [ScenarioOperation](#scenariooperation) · [Scenario](#scenario) ·
  [CategoryProjection](#categoryprojection) ·
  [CategoryComparison](#categorycomparison) · [DailyBalance](#dailybalance) ·
  [CapacityDay](#capacityday) · [ProjectionEvent](#projectionevent) ·
  [LotEffect](#loteffect) · [ProjectionResult](#projectionresult)

### History and comparison
- [HistoricalYear](#historicalyear) ·
  [CumulativeParameters](#cumulativeparameters) ·
  [CumulativeUsage](#cumulativeusage)

### Storage and locking
- [UnsafeStore](#unsafestore) · [DefaultSession](#defaultsession) ·
  [Selection](#selection) · [SessionIdentity](#sessionidentity) ·
  [RestrictedWriteError](#restrictedwriteerror) ·
  [LockedCommand](#lockedcommand)

### Import and WMS
- [ImportPlan](#importplan) · [WmsImportError](#wmsimporterror) ·
  [WmsTransactionSpec](#wmstransactionspec) ·
  [WmsImportReport](#wmsimportreport)

### Read API
- [ReadApiError](#readapierror)

### Charting
- [LeaveChartSpec](#leavechartspec) ·
  [ComparisonChartSpec](#comparisonchartspec) ·
  [ChartDimensions](#chartdimensions)

### MCP server
- [CatalogError](#catalogerror) · [Parameter](#parameter) ·
  [Command](#command) · [PolicyError](#policyerror) · [Policy](#policy) ·
  [Executor](#executor)

---

## Class diagrams

Each domain below opens with a UML class diagram showing how the classes in
that domain relate to one another. Read a diagram for **structure** — which
class inherits from which, and which class holds or references another as a
field — then read the per-class tables that follow for every attribute and
method. The diagrams do not repeat those tables.

The arrow shapes mean the same thing on every diagram:

- `A <|-- B` — **B inherits from A** (the triangle points at the base class).
- `A *-- B` — **A holds B as a field** (the filled diamond sits on the holder).
- `A --> B` — **A references B** (for example, a list or tuple field).
- `A ..> B` — **A raises or uses B** (a dashed dependency).

Boxes marked `<<external>>` are standard-library or third-party base classes
(`object`, `ValueError`, `dict`, `OSError`, `RuntimeError`, or `typer`'s
`TyperCommand`). They are shown only so inheritance stays explicit, and they
are not documented here.

The canonical Mermaid sources live in the source repository under `docs/uml/`
— one `.mmd` file per diagram, plus a `README.md`. Each diagram below is an
inline copy of its source file, because GitHub wiki pages cannot pull files in
from the source repository. When a class or relationship changes, edit the
`docs/uml/` copy first, then update the matching block on this page.

| Diagram source | Classes covered |
| --- | --- |
| [`docs/uml/pure-models.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/pure-models.mmd) | Pure models and effects |
| [`docs/uml/configuration.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/configuration.mmd) | Configuration |
| [`docs/uml/accounting-settings.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/accounting-settings.mmd) | Accounting settings, carryover and cross-year, parental leave |
| [`docs/uml/planning.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/planning.mmd) | Planning (what-if) |
| [`docs/uml/history-comparison.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/history-comparison.mmd) | History and comparison |
| [`docs/uml/storage-editing.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/storage-editing.mmd) | Storage and locking, import and WMS, read API |
| [`docs/uml/adapters-mcp.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/adapters-mcp.mmd) | Charting and the MCP server |

---

## Pure models and effects

### Diagram

The four pure-model value objects and their base classes. `Transaction` is the
validated, persistable event; `BalanceEffect` is the signed effect a
transaction has on a balance.

```mermaid
%% Use or Lose — UML class diagram: Pure models and effects
%% Covers pure_models.FieldValidationError, pure_models.PureModel,
%% transaction_model.Transaction, transaction_effects.BalanceEffect.
%% Source of truth: docs/uml/pure-models.mmd (rendered inline in
%% Admin-Manual-Class-Reference.md on the wiki).
classDiagram
    direction TB

    class PureModel {
        <<base class>>
    }
    class Transaction {
        <<frozen via init=False>>
    }
    class FieldValidationError {
        <<exception>>
    }
    class BalanceEffect {
        <<enumeration>>
    }

    class object {
        <<external stdlib>>
    }
    class ValueError {
        <<external stdlib>>
    }

    object <|-- PureModel
    PureModel <|-- Transaction
    ValueError <|-- FieldValidationError
    Transaction ..> FieldValidationError : "raises on invalid field"
```

Source: [`docs/uml/pure-models.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/pure-models.mmd).

### FieldValidationError

`pure_models.FieldValidationError` — **Purpose:** a single-field validation
failure carrying the field name, so the CLI can render it as `"<field>: <message>"`
exactly as the former pydantic reformatting did.

**Base class:** `ValueError`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `field` | `str` | The model field that failed validation. |
| `message` | `str` | The human-readable reason. |

**Methods**

- `__init__(self, field: str, message: str) -> None` — stores `field` and
  `message`; the exception's string value is `message` alone.

### PureModel

`pure_models.PureModel` — **Purpose:** base class for pure models, replacing
pydantic's small surface with standard-library behavior: recursive
`model_dump()` serialization and construction-time validation with
explicitly-provided-field tracking. Subclasses are declared
`@dataclass(init=False)` so this base owns construction.

**Base class:** `object`.

**Class attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `__extra__` | `str` | `"allow"` (default): unknown keyword arguments are kept as attributes and included in `model_dump()`. `"forbid"`: unknown keywords raise `ValueError`. |

**Methods**

- `__init__(self, **kwargs) -> None` — applies defaults and `default_factory`
  values for declared dataclass fields, records which fields were explicitly
  supplied in `model_fields_set`, keeps or rejects unknown keywords per
  `__extra__`, then runs the subclass `__post_init__` validators. Raises
  `TypeError` for a missing required field; `ValueError` for unknown fields when
  `__extra__ == "forbid"`.
- `model_dump(self) -> dict[str, Any]` — returns the pydantic-style recursive
  dump of every declared field plus any extras. `Path` becomes `str`,
  `datetime` becomes ISO text, and tuples stay tuples (JSON conversion happens
  afterwards by the caller).
- `model_copy(self, *, update: dict[str, Any] | None = None)` — returns a
  re-validated copy of the same type, optionally applying field updates.

**Invariant:** `model_dump(model.model_copy(update=X))` equals
`model_dump(model)` with `X` merged, and any subclass `__post_init__`
validators run again on the copy.

### Transaction

`transaction_model.Transaction` — **Purpose:** the validated, persistable event
that changes or describes leave hours. Validation runs at construction and is
the single boundary for category, direction, status, date, and hour rules.

**Base class:** `PureModel`; declared `@dataclass(init=False)`, `__extra__ = "allow"`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `id` | `str` | — | Date-based unique identifier (`YYYYMMDD-NNN`). |
| `date` | `str` | — | ISO date the event applies to; normalized to `YYYY-MM-DD`. |
| `category` | `str` | — | Leave category (one of `TRANSACTION_CATEGORIES`). |
| `direction` | `str` | — | One of `TRANSACTION_DIRECTIONS` (e.g. `earned`, `used`). |
| `hours` | `float` | — | Nonnegative, finite hours (coerced to `float`). |
| `description` | `str` | `""` | Free-text note. |
| `status` | `str` | `"planned"` | One of `TRANSACTION_STATUSES`. |
| `source` | `str` | `"manual"` | Provenance tag (e.g. `auto_accrual`, `set-day`). |
| `created_at` | `str` | now | ISO timestamp (default factory). |
| `updated_at` | `str` | now | ISO timestamp (default factory). |
| `expiration_date` | `str \| None` | `None` | Inclusive last eligible usage date. |
| `expiration_pay_period` | `int \| None` | `None` | Pay-period number of `expiration_date`. |
| `earned_transaction_id` | `str \| None` | `None` | Link to the earning lot. |
| `expiration_extension_reason` | `str \| None` | `None` | Approved extension reason. |
| `expiration_extended_at` | `str \| None` | `None` | ISO timestamp of the extension. |

**Methods**

- `model_validate(cls, value: dict) -> Transaction` (classmethod) — validates
  and constructs from a dict (pydantic classmethod shape). Raises `ValueError`
  if `value` is not a dict.
- `model_dump(self) -> dict` — pydantic-style dump of every field plus extras.

**Validation (via `__post_init__`)** raises `FieldValidationError` for an
invalid `category`, `direction`, `status`, non-finite or negative `hours`, or an
unparsable `date`; and `ValueError` for an FMLA transaction that is not `used`,
or a PPL transaction whose direction is not `earned`/`used` (except an
expiration-engine `expired` row).

### BalanceEffect

`transaction_effects.BalanceEffect` — **Purpose:** the signed effect a
transaction has on a balance.

**Base class:** `enum.Enum`.

**Members**

| Member | Value | Meaning |
| --- | --- | --- |
| `INCREASE` | `1` | Adds hours (earned, worked, starting balance, etc.). |
| `DECREASE` | `-1` | Removes hours (used, expired, forfeited, etc.). |
| `NEUTRAL` | `0` | No effect on the balance. |

---

## Configuration

The persisted `config.json` file is described by the models in this section.
`UserConfig`, `DefaultsConfig`, and `HolidaysConfig` are nested inside `Config`;
the per-category rule models in `config.py` are the Python shapes for the
`rules` table whose canonical defaults live in `rule_defaults.DEFAULT_RULES`.

### Diagram

`Config` holds the three nested config models and maps each leave category to
one of the eight `*Rules` policy models. All of them, and `LeaveYear`, derive
from `PureModel`. `CategoryPolicy` (a plain frozen dataclass) is the resolved
carryover mode and cap for one category.

```mermaid
%% Use or Lose — UML class diagram: Configuration
%% Covers config_models.UserConfig, DefaultsConfig, HolidaysConfig, Config;
%% config.AnnualRules, SickRules, CompRules, TravelCompRules, CreditRules,
%% TimeOffAwardRules, RestoredAnnualRules, ReligiousCompRules, LeaveYear;
%% categories.CategoryPolicy.
%% Source of truth: docs/uml/configuration.mmd (rendered inline in
%% Admin-Manual-Class-Reference.md on the wiki).
classDiagram
    direction TB

    class PureModel {
        <<base class>>
    }
    class Config
    class UserConfig
    class DefaultsConfig
    class HolidaysConfig
    class AnnualRules
    class SickRules
    class CompRules
    class TravelCompRules
    class CreditRules
    class TimeOffAwardRules
    class RestoredAnnualRules
    class ReligiousCompRules
    class LeaveYear
    class CategoryPolicy {
        <<frozen dataclass>>
    }

    PureModel <|-- Config
    PureModel <|-- UserConfig
    PureModel <|-- DefaultsConfig
    PureModel <|-- HolidaysConfig
    PureModel <|-- AnnualRules
    PureModel <|-- SickRules
    PureModel <|-- CompRules
    PureModel <|-- TravelCompRules
    PureModel <|-- CreditRules
    PureModel <|-- TimeOffAwardRules
    PureModel <|-- RestoredAnnualRules
    PureModel <|-- ReligiousCompRules
    PureModel <|-- LeaveYear

    Config *-- UserConfig : "user"
    Config *-- DefaultsConfig : "defaults"
    Config *-- HolidaysConfig : "holidays"

    note for Config "rules maps each category to one of the eight *Rules models"
    note for CategoryPolicy "CATEGORY_POLICIES maps each category to its CategoryPolicy"
```

Source: [`docs/uml/configuration.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/configuration.mmd).

### UserConfig

`config_models.UserConfig` — **Purpose:** user-facing identity and time-zone
preferences.

**Base class:** `PureModel`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `display_name` | `str` | `"User"` | Display name. |
| `timezone` | `str` | `"America/New_York"` | IANA time-zone name. |

### DefaultsConfig

`config_models.DefaultsConfig` — **Purpose:** default accrual, schedule, and
time-entry settings.

**Base class:** `PureModel`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `annual_leave_accrual_hours` | `float` | `6.0` | Annual accrual per pay period. |
| `sick_leave_accrual_hours` | `float` | `4.0` | Sick accrual per pay period. |
| `time_increment_hours` | `float` | `0.25` | Entry increment. |
| `workday_start` | `str` | `"07:00"` | Workday start (`HH:MM`). |
| `workday_end` | `str` | `"15:30"` | Workday end (`HH:MM`). |
| `lunch_start` | `str` | `"11:30"` | Lunch start (`HH:MM`). |
| `lunch_end` | `str` | `"12:00"` | Lunch end (`HH:MM`). |
| `normal_workdays` | `list[str]` | mon–fri | Weekday tokens. |

### HolidaysConfig

`config_models.HolidaysConfig` — **Purpose:** holiday source, caching, and
display policy.

**Base class:** `PureModel`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` | Whether holidays affect capacity. |
| `country` | `str` | `"US"` | Country selector. |
| `source_preference` | `str` | `"opm_ics_then_python_holidays"` | Preferred source. |
| `ics_url` | `str` | OPM URL | ICS feed location. |
| `cache_enabled` | `bool` | `True` | Whether to cache. |
| `cache_dir` | `str` | `"holiday_cache"` | Cache directory name. |
| `allow_manual_override` | `bool` | `True` | Manual overrides permitted. |
| `include_observed_dates` | `bool` | `True` | Include observed dates. |
| `mark_actual_and_observed` | `bool` | `False` | Mark both actual and observed. |
| `fail_if_holidays_unavailable` | `bool` | `False` | Fail instead of degrade. |

### Config

`config_models.Config` — **Purpose:** the complete schema for the persisted
`config.json` file.

**Base class:** `PureModel`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `schema_version` | `int` | `1` | Config schema version. |
| `user` | `UserConfig` | new `UserConfig` | Identity preferences. |
| `defaults` | `DefaultsConfig` | new `DefaultsConfig` | Accrual and schedule. |
| `holidays` | `HolidaysConfig` | new `HolidaysConfig` | Holiday policy. |
| `rules` | `dict[str, object]` | deepcopy of `DEFAULT_RULES` | Per-category rules. |

**Methods**

- `model_validate(cls, value: dict) -> Config` (classmethod) — validates and
  constructs from a dict. Raises `ValueError` if `value` is not a dict.

### AnnualRules

`config.AnnualRules` — **Purpose:** annual-leave carryover and use-or-lose
policy.

**Base class:** `PureModel`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `carryover_limit_hours` | `float` | `240.0` | Annual carryover cap. |
| `track_use_or_lose` | `bool` | `True` | Track use-or-lose. |
| `allow_restored_leave` | `bool` | `True` | Restored leave permitted. |

### SickRules

`config.SickRules` — **Purpose:** sick-leave carryover and expiration policy.

**Base class:** `PureModel`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `carryover_limit_hours` | `float \| None` | `None` | Sick carryover cap (unlimited when `None`). |
| `expires` | `bool` | `False` | Whether sick leave expires. |

### CompRules

`config.CompRules` — **Purpose:** compensatory-time expiration and reminder
policy.

**Base class:** `PureModel`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `expires` | `bool` | `True` | Comp time expires. |
| `expiration_pay_periods_after_earned` | `int` | `26` | Pay periods before expiry. |
| `expiration_action` | `str` | `"warn"` | `warn` or a disposal action. |
| `allow_payout_tracking` | `bool` | `True` | Payout tracking. |
| `allow_forfeiture_tracking` | `bool` | `True` | Forfeiture tracking. |
| `allow_extension` | `bool` | `True` | Extensions permitted. |
| `reminder_pay_periods` | `list[int]` | `[1, 3, 6, 12]` | Reminder offsets. |

### TravelCompRules

`config.TravelCompRules` — **Purpose:** travel-comp expiration, extension, and
reminder policy.

**Base class:** `PureModel`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `expires` | `bool` | `True` | Travel comp expires. |
| `expiration_pay_periods_after_earned` | `int` | `26` | Pay periods before expiry. |
| `expiration_action` | `str` | `"forfeit"` | Disposal action. |
| `allow_extension` | `bool` | `True` | Extensions permitted. |
| `extension_pay_periods` | `int` | `26` | Extension length. |
| `reminder_pay_periods` | `list[int]` | `[1, 3, 6, 12]` | Reminder offsets. |

### CreditRules

`config.CreditRules` — **Purpose:** credit-hour earning, use, balance, and
carryover limits.

**Base class:** `PureModel`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `enabled` | `bool` | `True` | Credit tracking enabled. |
| `max_carryover_hours` | `float` | `24.0` | Credit carryover cap. |
| `max_earn_per_day_hours` | `float \| None` | `None` | Daily earning cap. |
| `max_earn_per_pay_period_hours` | `float \| None` | `None` | Period earning cap. |
| `max_balance_hours` | `float` | `24.0` | Balance ceiling. |
| `usable_when` | `str` | `"next_day"` | Availability rule. |
| `same_day_use_allowed` | `bool` | `False` | Same-day use. |
| `same_pay_period_use_allowed` | `bool` | `True` | Same-period use. |
| `expires` | `bool` | `False` | Credit expires. |
| `forfeit_excess_at_pay_period_rollover` | `bool` | `True` | Forfeit excess. |
| `requires_flexible_work_schedule` | `bool` | `True` | Flexible schedule required. |

### TimeOffAwardRules

`config.TimeOffAwardRules` — **Purpose:** time-off-award expiration and
extension policy.

**Base class:** `PureModel`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `expires` | `bool` | `False` | Award leave expires. |
| `expiration_days_after_earned` | `int \| None` | `None` | Days before expiry. |
| `agency_policy_required` | `bool` | `True` | Agency policy required. |
| `expiration_action` | `str` | `"forfeit"` | Disposal action. |
| `allow_extension` | `bool` | `True` | Extensions permitted. |
| `reminder_pay_periods` | `list[int]` | `[1, 3, 6, 12]` | Reminder offsets. |

### RestoredAnnualRules

`config.RestoredAnnualRules` — **Purpose:** restored annual-leave expiration and
extension policy.

**Base class:** `PureModel`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `expires` | `bool` | `True` | Restored annual expires. |
| `expiration_leave_years_after_restored` | `int` | `2` | Leave years before expiry. |
| `expiration_action` | `str` | `"forfeit"` | Disposal action. |
| `allow_extension` | `bool` | `True` | Extensions permitted. |
| `reminder_pay_periods` | `list[int]` | `[1, 3, 6, 12]` | Reminder offsets. |

### ReligiousCompRules

`config.ReligiousCompRules` — **Purpose:** religious compensatory-time policy
flags.

**Base class:** `PureModel`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `expires` | `bool` | `False` | Religious comp expires. |
| `agency_policy_required` | `bool` | `True` | Agency policy required. |

### LeaveYear

`config.LeaveYear` — **Purpose:** the persisted ledger metadata and transactions
for one federal leave year.

**Base class:** `PureModel`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `schema_version` | `int` | `1` | Ledger schema version. |
| `leave_year` | `int` | — | Leave-year identifier. |
| `leave_year_start` | `str` | — | First day (`YYYY-MM-DD`). |
| `leave_year_end` | `str` | — | Last day (`YYYY-MM-DD`). |
| `pay_period_count` | `int` | — | Number of pay periods (26/27). |
| `annual_leave_accrual_hours` | `float` | — | Annual accrual per period. |
| `sick_leave_accrual_hours` | `float` | — | Sick accrual per period. |
| `starting_balances` | `dict[str, float]` | — | Opening balances by category. |
| `carryover_from_previous_year` | `dict[str, float]` | — | Carried openings by category. |
| `transactions` | `list[dict]` | `[]` | Transaction rows. |
| `pay_periods` | `list[dict]` | `[]` | Pay-period rows. |
| `holidays` | `list[dict]` | `[]` | Holiday rows. |
| `rollover_status` | `dict[str, object]` | see below | Rollover state flags. |

`rollover_status` defaults to
`{"rolled_from_previous_year": False, "rolled_to_next_year": False, "rollover_completed_at": None}`.

### CategoryPolicy

`categories.CategoryPolicy` — **Purpose:** the canonical carryover mode and cap
resolution for one leave category.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `mode` | `str` | — | `balance_carryover`, `lot_carryover`, `usage_tracking`, or `noncarryable`. |
| `cap_key` | `str \| None` | `None` | Rule key holding the carryover cap. |
| `requires_policy` | `bool` | `False` | Category needs an explicit `carryover_mode`. |

The canonical registry `CATEGORY_POLICIES` maps each leave category to its
`CategoryPolicy`; `category_policy(category, rules)` resolves overrides.

---

## Accounting settings

### Diagram

This one diagram covers the three related sections that follow —
**Accounting settings**, **Carryover and cross-year**, and **Parental leave**.
`SettingsPlan` and `ParentalWriteCheck` both collect `WriteIssue` failures, and
`ParentalQuestion` is the one acknowledged-blocking subclass of `WriteIssue`.

```mermaid
%% Use or Lose — UML class diagram: Accounting settings, cross-year, and parental leave
%% Covers accounting_settings.SettingsView, SettingsPlan;
%% cross_year.AccountingError, Snapshot; parental.WriteIssue,
%% ParentalQuestion, ParentalWriteCheck.
%% Source of truth: docs/uml/accounting-settings.mmd (rendered inline in
%% Admin-Manual-Class-Reference.md on the wiki).
classDiagram
    direction TB

    class SettingsView {
        <<frozen dataclass>>
    }
    class SettingsPlan {
        <<frozen dataclass>>
    }
    class AccountingError {
        <<exception>>
    }
    class Snapshot
    class WriteIssue {
        <<frozen dataclass>>
    }
    class ParentalQuestion
    class ParentalWriteCheck {
        <<frozen dataclass>>
    }

    class ValueError {
        <<external stdlib>>
    }
    class dict {
        <<external stdlib>>
    }

    ValueError <|-- AccountingError
    dict <|-- Snapshot
    WriteIssue <|-- ParentalQuestion

    SettingsPlan --> WriteIssue : "errors"
    ParentalWriteCheck --> WriteIssue : "hard_blocks"
    ParentalWriteCheck --> ParentalQuestion : "questions"
```

Source: [`docs/uml/accounting-settings.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/accounting-settings.mmd).

### SettingsView

`accounting_settings.SettingsView` — **Purpose:** a read-only projection of the
editable accounting settings, with per-field values and origins, separate from
unrelated imported policy.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `fields` | `dict[str, dict[str, Any]]` | Per-field `{"value": ..., "origin": "default" \| "override"}`. |
| `read_only` | `dict[str, Any]` | The `rules` and `defaults` subtrees with editable fields removed. |

### SettingsPlan

`accounting_settings.SettingsPlan` — **Purpose:** the result of atomically
planning accounting-setting edits without touching saved history.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `errors` | `list[WriteIssue]` | Validation failures (sorted by field order). |
| `updated_config` | `dict \| None` | Proposed config when changes exist, else `None`. |
| `review` | `list[dict]` | Before/after rows for accepted changes. |

---

## Carryover and cross-year

### AccountingError

`cross_year.AccountingError` — **Purpose:** the shared error type for the
accounting domain, carrying a machine-readable code.

**Base class:** `ValueError`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `code` | `str` | Upper-case error code (e.g. `STALE_PREVIEW`). |

**Methods**

- `__init__(self, code: str, message: str) -> None` — stores `code`; the
  exception's string value is `"<code>: <message>"`.

The `code` is the contract CLI callers and MCP tool results key on. Common codes
include `STALE_PREVIEW`, `SOURCE_NOT_CONTIGUOUS`, `CONFLICTING_CARRYOVER`,
`DESTINATION_EXISTS`, `RECOVERY_REQUIRED`, and `MISSING_SOURCE_YEAR`.

### Snapshot

`cross_year.Snapshot` — **Purpose:** a JSON-compatible leave-year state with
operation-only configuration and warnings attached as attributes rather than
serialized keys.

**Base class:** `dict`.

**Attributes** (Python attributes, not dict keys — they are excluded from the
dict serialization)

| Name | Type | Meaning |
| --- | --- | --- |
| `config` | `dict` | The resolved configuration used for this snapshot. |
| `warnings` | `list[dict]` | Non-fatal accounting warnings. |
| `entitlement_history` | `list[dict]` | Resolved PPL/FMLA ancestor events. |

Because `Snapshot` subclasses `dict`, it still behaves as the ledger mapping in
`fingerprint(...)` and balance calculations. The three attributes ride alongside
and are never part of `model_dump()` output.

---

## Parental leave

### WriteIssue

`parental.WriteIssue` — **Purpose:** one structured parental-leave validation
failure.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `code` | `str` | Upper-case issue code (e.g. `INVALID_PARENTAL_HOURS`). |
| `field` | `str` | The field the issue concerns. |
| `message` | `str` | Human-readable reason. |

### ParentalQuestion

`parental.ParentalQuestion` — **Purpose:** a blocking question raised when a
write needs explicit acknowledgment (the same-day PPL/FMLA overlap).

**Base class:** `WriteIssue`.

**Attributes** (in addition to `WriteIssue`'s)

| Name | Type | Meaning |
| --- | --- | --- |
| `date` | `str` | The date of the overlapping entries. |
| `transaction_ids` | `list[str]` | The transactions involved. |

### ParentalWriteCheck

`parental.ParentalWriteCheck` — **Purpose:** the result of validating and
reviewing one raw ledger edit for parental-leave correctness.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `hard_blocks` | `list[WriteIssue]` | Unconditional failures. |
| `questions` | `list[ParentalQuestion]` | Pending acknowledgments. |
| `review_id` | `str \| None` | Hash identifying this reviewed state. |
| `ledger` | `dict \| None` | The stamped, publishable copy (or `None`). |

---

## Planning (what-if)

### Diagram

The what-if value graph. `Scenario` holds the operations, and `ProjectionResult`
assembles the comparisons, daily balances, capacity rows, events, lot effects,
and warnings produced by running a scenario against a source year.

```mermaid
%% Use or Lose — UML class diagram: Planning (what-if)
%% Covers planning.PlanningWarning, PlanningValidationError, ScenarioOperation,
%% Scenario, CategoryProjection, CategoryComparison, DailyBalance, CapacityDay,
%% ProjectionEvent, LotEffect, ProjectionResult.
%% Source of truth: docs/uml/planning.mmd (rendered inline in
%% Admin-Manual-Class-Reference.md on the wiki).
classDiagram
    direction TB

    class PlanningWarning {
        <<frozen dataclass>>
    }
    class PlanningValidationError {
        <<exception>>
    }
    class ScenarioOperation {
        <<frozen dataclass>>
    }
    class Scenario {
        <<frozen dataclass>>
    }
    class CategoryProjection {
        <<frozen dataclass>>
    }
    class CategoryComparison {
        <<frozen dataclass>>
    }
    class DailyBalance {
        <<frozen dataclass>>
    }
    class CapacityDay {
        <<frozen dataclass>>
    }
    class ProjectionEvent {
        <<frozen dataclass>>
    }
    class LotEffect {
        <<frozen dataclass>>
    }
    class ProjectionResult {
        <<frozen dataclass>>
    }

    class ValueError {
        <<external stdlib>>
    }

    ValueError <|-- PlanningValidationError

    Scenario *-- ScenarioOperation : "operations"
    CategoryComparison *-- CategoryProjection : "baseline, scenario"
    ProjectionResult *-- CategoryComparison : "categories"
    ProjectionResult *-- DailyBalance : "daily"
    ProjectionResult *-- CapacityDay : "capacity"
    ProjectionResult *-- ProjectionEvent : "events"
    ProjectionResult *-- LotEffect : "lots"
    ProjectionResult *-- PlanningWarning : "warnings"
    ProjectionResult --> ScenarioOperation : "operations"
```

Source: [`docs/uml/planning.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/planning.mmd).

### PlanningWarning

`planning.PlanningWarning` — **Purpose:** one non-fatal projection warning.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `code` | `str` | — | Warning code. |
| `message` | `str` | — | Human-readable detail. |
| `category` | `str \| None` | `None` | Related leave category. |
| `date` | `str \| None` | `None` | Related date. |
| `transaction_id` | `str \| None` | `None` | Related transaction. |
| `row_id` | `str \| None` | `None` | Related scenario row. |
| `branch` | `str \| None` | `None` | `baseline` or `scenario`. |

### PlanningValidationError

`planning.PlanningValidationError` — **Purpose:** invalid projection input,
distinct from a valid but infeasible projection.

**Base class:** `ValueError`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `errors` | `list[dict[str, str]]` | Per-field validation errors. |

**Methods**

- `__init__(self, errors: list[dict[str, str]]) -> None` — stores `errors`; the
  exception's string joins each entry as `"row_id or field: message"`.

### ScenarioOperation

`planning.ScenarioOperation` — **Purpose:** one what-if operation (add, replace,
or remove) inside a scenario.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `row_id` | `str` | — | Scenario-only row identifier. |
| `operation` | `Literal["add","replace","remove"]` | — | Operation kind. |
| `date` | `str \| None` | `None` | Tentative date. |
| `category` | `str \| None` | `None` | Leave category. |
| `hours` | `float` | `0.0` | Tentative hours. |
| `note` | `str` | `""` | Free-text note. |
| `original_ids` | `tuple[str, ...]` | `()` | Targeted original transaction IDs. |
| `original_fingerprints` | `dict[str, str]` | `{}` | Material fingerprints at creation. |
| `earned_transaction_id` | `str \| None` | `None` | Optional lot reference. |

### Scenario

`planning.Scenario` — **Purpose:** the validated, versioned definition of one
what-if projection.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `name` | `str` | — | Scenario name (1–200 chars). |
| `source` | `dict[str, Any]` | — | Source leave-year identity. |
| `cutoff` | `str` | — | Cutoff date. |
| `horizon` | `str` | — | Horizon date. |
| `operations` | `tuple[ScenarioOperation, ...]` | `()` | Operations. |
| `reserves` | `dict[str, float]` | `{}` | Reserve thresholds. |
| `assumptions` | `dict[str, Any]` | `{}` | Assumptions. |
| `schema_version` | `int` | `1` | Scenario schema version. |

**Methods**

- `to_dict(self) -> dict[str, Any]` — returns the scenario as a plain dict
  (`operations` expanded via `asdict`).

### CategoryProjection

`planning.CategoryProjection` — **Purpose:** the summary metrics of one leave
category's projection.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes** (all `float | None` or `str | None`, `None` when the metric is
unknown for that category)

| Name | Type | Meaning |
| --- | --- | --- |
| `cutoff_balance` | `float \| None` | Balance at cutoff. |
| `horizon_balance` | `float \| None` | Balance at horizon. |
| `minimum_balance` | `float \| None` | Lowest balance in the window. |
| `minimum_date` | `str \| None` | Date of the minimum. |
| `first_reserve_breach` | `str \| None` | First date below reserve. |
| `reserve_shortfall` | `float \| None` | Shortfall at the breach. |
| `earliest_negative_date` | `str \| None` | First negative date. |
| `negative_shortfall` | `float \| None` | Shortfall at first negative. |
| `annual_pre_cap_balance` | `float \| None` | Annual pre-cap (annual only). |
| `annual_carryover` | `float \| None` | Projected annual carryover. |
| `prospective_forfeiture` | `float \| None` | Projected use-or-lose. |

### CategoryComparison

`planning.CategoryComparison` — **Purpose:** baseline versus scenario projection
for one leave category.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `category` | `str` | Leave category. |
| `reserve` | `float \| None` | Configured reserve threshold. |
| `baseline` | `CategoryProjection` | Baseline metrics. |
| `scenario` | `CategoryProjection` | Scenario metrics. |

### DailyBalance

`planning.DailyBalance` — **Purpose:** one day's baseline and scenario balance
for one category.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `date` | `str` | Date. |
| `category` | `str` | Leave category. |
| `baseline` | `float \| None` | Baseline balance. |
| `scenario` | `float \| None` | Scenario balance. |
| `delta` | `float \| None` | Scenario minus baseline. |

### CapacityDay

`planning.CapacityDay` — **Purpose:** one day's scheduled work-hour capacity and
proposed absence.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `date` | `str` | Date. |
| `work_hours` | `float \| None` | Scheduled work hours. |
| `baseline_scheduled` | `float` | Baseline scheduled absence. |
| `scenario_scheduled` | `float` | Scenario scheduled absence. |
| `tentative_by_category` | `dict[str, float]` | Tentative absence by category. |
| `remaining_capacity` | `float \| None` | Capacity remaining. |
| `total_proposed_absence` | `float` | Total proposed absence. |
| `excess_hours` | `float \| None` | Hours above capacity. |

### ProjectionEvent

`planning.ProjectionEvent` — **Purpose:** one effective event in a projection
branch.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `id` | `str` | Event identifier (real or synthetic). |
| `branch` | `str` | `baseline` or `scenario`. |
| `date` | `str` | Date. |
| `category` | `str` | Leave category. |
| `direction` | `str` | Direction. |
| `hours` | `float` | Absolute hours. |
| `signed_hours` | `float` | Signed balance effect. |
| `timing` | `str` | Timing classification. |
| `status` | `str` | Status. |
| `original_transaction_id` | `str \| None` | Original transaction. |
| `scenario_row_id` | `str \| None` | Scenario row. |
| `targeted_ids` | `tuple[str, ...]` | Targeted originals. |
| `earned_transaction_id` | `str \| None` | Lot link. |
| `explanation` | `str` | Description text. |

### LotEffect

`planning.LotEffect` — **Purpose:** one expiring lot's projected effect.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `branch` | `str` | `baseline` or `scenario`. |
| `transaction_id` | `str` | Lot identifier. |
| `category` | `str` | Leave category. |
| `earned_date` | `str` | Original earned date. |
| `last_eligible_usage_date` | `str \| None` | Deadline. |
| `remaining_hours` | `float \| None` | Remaining hours. |
| `disposed_hours` | `float \| None` | Disposed hours. |

### ProjectionResult

`planning.ProjectionResult` — **Purpose:** the complete result of one what-if
projection.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `source` | `dict[str, Any]` | — | Source identity. |
| `cutoff` | `str` | — | Cutoff date. |
| `horizon` | `str` | — | Horizon date. |
| `scenario_name` | `str` | — | Scenario name. |
| `assumptions` | `dict[str, Any]` | — | Applied assumptions. |
| `categories` | `tuple[CategoryComparison, ...]` | — | Per-category comparison. |
| `daily` | `tuple[DailyBalance, ...]` | — | Daily balances. |
| `capacity` | `tuple[CapacityDay, ...]` | — | Capacity rows. |
| `events` | `tuple[ProjectionEvent, ...]` | — | Events (baseline + scenario). |
| `lots` | `tuple[LotEffect, ...]` | — | Lot effects. |
| `warnings` | `tuple[PlanningWarning, ...]` | — | Warnings. |
| `schema_version` | `int` | `1` | Schema version. |
| `method_version` | `str` | `"daily-closing-canonical-v1"` | Method version. |
| `operations` | `tuple[ScenarioOperation, ...]` | `()` | The scenario's operations. |

**Methods**

- `to_dict(self) -> dict[str, Any]` — returns the result as a plain dict
  (`asdict`).

---

## History and comparison

### Diagram

The schedule-derived exposure view (`HistoricalYear`) and the cumulative
used-hours curve (`CumulativeUsage`, which holds its `CumulativeParameters`).

```mermaid
%% Use or Lose — UML class diagram: History and comparison
%% Covers history.HistoricalYear, usage_comparison.CumulativeParameters,
%% usage_comparison.CumulativeUsage.
%% Source of truth: docs/uml/history-comparison.mmd (rendered inline in
%% Admin-Manual-Class-Reference.md on the wiki).
classDiagram
    direction TB

    class HistoricalYear {
        <<frozen dataclass>>
    }
    class CumulativeParameters {
        <<frozen dataclass>>
    }
    class CumulativeUsage {
        <<frozen dataclass>>
    }

    CumulativeUsage *-- CumulativeParameters : "parameters"
```

Source: [`docs/uml/history-comparison.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/history-comparison.mmd).

### HistoricalYear

`history.HistoricalYear` — **Purpose:** the prepared historical view of one leave
year for schedule-derived exposure metrics.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `year` | `int` | Leave year. |
| `start` | `str` | First day. |
| `end` | `str` | Last day. |
| `source_key` | `str` | Coverage key. |
| `periods` | `tuple[dict, ...]` | Represented periods. |
| `covered` | `frozenset[str]` | Confirmed dates. |
| `calendar` | `dict[str, float \| None]` | Daily work exposure. |
| `transactions` | `tuple[dict, ...]` | Eligible usage rows. |
| `invalid_dates` | `dict[str, frozenset[str]]` | Invalid dates by category. |
| `warnings` | `tuple[dict, ...]` | Warnings. |
| `schedule_assumption` | `str` | Which schedule basis was used. |

**Methods**

- `observation(self, category: str, month: int | None = None) -> dict` — returns
  the usage/exposure/rate for one category (and optional month), with `eligible`
  and `exclusion_reason` explaining when a rate cannot be estimated.

### CumulativeParameters

`usage_comparison.CumulativeParameters` — **Purpose:** the selected absence
categories for the cumulative usage curve.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `categories` | `tuple[str, ...]` | `("annual",)` | Absence categories. |

### CumulativeUsage

`usage_comparison.CumulativeUsage` — **Purpose:** the cumulative effective
used-hours curve for one leave year.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `parameters` | `CumulativeParameters` | — | Selected categories. |
| `source` | `dict` | — | Source identity. |
| `summary` | `dict` | — | Totals and counts. |
| `points` | `tuple[dict, ...]` | — | Per-day running totals. |
| `transactions` | `tuple[dict, ...]` | — | Included usage rows. |
| `warnings` | `tuple[dict, ...]` | — | Warnings. |
| `schema_version` | `int` | `1` | Schema version. |
| `method_version` | `str` | `"cumulative-usage-2"` | Method version. |

---

## Storage and locking

### Diagram

This diagram covers the three storage-related sections that follow —
**Storage and locking**, **Import and WMS**, and **Read API**. It shows the
guard and lock exceptions, the GUI startup selection boundary
(`Selection` → `DefaultSession` → `SessionIdentity`), the import plan and WMS
report shapes, and the read facade's error type.

```mermaid
%% Use or Lose — UML class diagram: Storage and editing
%% Covers default_store.UnsafeStore, DefaultSession, Selection, SessionIdentity;
%% storage_guard.RestrictedWriteError; locking.LockedCommand;
%% importing.ImportPlan; wms_import.WmsImportError, WmsTransactionSpec,
%% WmsImportReport; read_api.ReadApiError.
%% Source of truth: docs/uml/storage-editing.mmd (rendered inline in
%% Admin-Manual-Class-Reference.md on the wiki).
classDiagram
    direction TB

    class UnsafeStore {
        <<exception>>
    }
    class DefaultSession {
        <<dataclass>>
    }
    class Selection {
        <<frozen dataclass>>
    }
    class SessionIdentity {
        <<frozen dataclass>>
    }
    class RestrictedWriteError {
        <<exception>>
    }
    class LockedCommand
    class ImportPlan {
        <<dataclass>>
    }
    class WmsImportError {
        <<exception>>
    }
    class WmsTransactionSpec {
        <<frozen dataclass>>
    }
    class WmsImportReport {
        <<frozen dataclass>>
    }
    class ReadApiError {
        <<exception>>
    }

    class OSError {
        <<external stdlib>>
    }
    class RuntimeError {
        <<external stdlib>>
    }
    class ValueError {
        <<external stdlib>>
    }
    class TyperCommand {
        <<external typer>>
    }

    OSError <|-- UnsafeStore
    RuntimeError <|-- RestrictedWriteError
    ValueError <|-- WmsImportError
    ValueError <|-- ReadApiError
    TyperCommand <|-- LockedCommand

    Selection --> DefaultSession : "session"
    DefaultSession ..> SessionIdentity : "encodes stamp"
    WmsImportReport *-- WmsTransactionSpec : "specs"
```

Source: [`docs/uml/storage-editing.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/storage-editing.mmd).

### UnsafeStore

`default_store.UnsafeStore` — **Purpose:** raised when the selected default
directory is unsafe or unreadable.

**Base class:** `OSError`. No extra attributes or methods.

### DefaultSession

`default_store.DefaultSession` — **Purpose:** the creation identity shared across
Calendar backend rebuilds so only the child that created an absent root can
supply its initial identity under the lock.

**Base class:** `object`; declared `@dataclass` (mutable).

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `stamp` | `str` | Encoded session identity. |

### Selection

`default_store.Selection` — **Purpose:** the result of the GUI startup
datastore-selection boundary.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `path` | `Path` | — | Selected data directory. |
| `default` | `bool` | `False` | Whether it is the default directory. |
| `session` | `DefaultSession \| None` | `None` | Session identity. |
| `write_error` | `str \| None` | `None` | Write refusal detail. |

### SessionIdentity

`default_store.SessionIdentity` — **Purpose:** the observed parent/root identity
of a default store, encoded for session verification.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `parent` | `tuple \| None` | Parent directory identity. |
| `root` | `tuple \| None` | Root directory identity. |

**Methods**

- `encode(self) -> str` — returns a compact JSON string of the identity.

### RestrictedWriteError

`storage_guard.RestrictedWriteError` — **Purpose:** raised when a nominal read
attempts a migration/backfill or a forbidden write, or a write escapes its
authorized roots.

**Base class:** `RuntimeError`. No extra attributes or methods.

### LockedCommand

`locking.LockedCommand` — **Purpose:** the Typer command class that selects and
locks the store before any store-dependent command runs.

**Base class:** `typer.core.TyperCommand`.

**Methods**

- `invoke(self, ctx) -> None` — resolves the data directory, determines whether
  the command is read-only, enters the store namespace and (where required) the
  leaf lock, then invokes the underlying command. Raises `AccountingError` and
  `typer.Exit(75)` on lock timeout or refusal.

---

## Import and WMS

### ImportPlan

`importing.ImportPlan` — **Purpose:** the classified, validated plan for a
canonical import; it never publishes on its own.

**Base class:** `object`; declared `@dataclass` (mutable).

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `mode` | `str` | — | `merge`, `replace`, or `create`. |
| `preview_fingerprint` | `str` | — | Preview hash. |
| `writes` | `dict[str, dict]` | `{}` | Files to write. |
| `changes` | `list[dict]` | `[]` | Per-file change summary. |
| `warnings` | `list[dict]` | `[]` | Non-blocking warnings. |
| `conflicts` | `list[dict]` | `[]` | Blocking conflicts. |
| `decisions` | `list[dict]` | `[]` | Pending decisions. |
| `affected_years` | `list[int]` | `[]` | Affected leave years. |
| `archive_kind` | `str` | `"archive"` | `archive` or `single leave-year backup`. |
| `defaults_staged` | `bool` | `False` | First-use defaults staged. |
| `write_origins` | `dict[str, RestoreWriteOrigin]` | `{}` | Per-file write origin. |
| `file_texts` | `dict[str, str]` | `{}` | Exact file texts. |

**Methods**

- `summary(self) -> dict` — returns `status` (`blocked`, `needs_decision`, or
  `ready`) plus mode, fingerprint, affected years, changes, warnings, conflicts,
  and decisions.
- `decide(self, code: str, year: int, *, fields: list[str], options: list[str], message: str) -> None` — records a pending decision.
- `block(self, code: str, message: str, **details) -> None` — records a blocking conflict.
- `discard_writes(self) -> None` — clears `writes`, `write_origins`, `file_texts`, and the `defaults_staged` flag.

### WmsImportError

`wms_import.WmsImportError` — **Purpose:** a WMS import failure carrying safe,
copyable diagnostic context.

**Base class:** `ValueError`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `details` | `dict[str, Any]` | Structured diagnostic fields. |

**Methods**

- `__init__(self, message: str, *, details: dict[str, Any] | None = None) -> None` — stores `details`.
- `support_report(self, input_path: Path | None = None) -> str` — returns a
  multi-line diagnostic suitable for pasting into a GitHub issue.

### WmsTransactionSpec

`wms_import.WmsTransactionSpec` — **Purpose:** normalized transaction fields
derived from one supported WMS row.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `date` | `str` | — | ISO date. |
| `category` | `str` | — | Use or Lose category. |
| `direction` | `str` | — | Direction. |
| `hours` | `float` | — | Hours. |
| `description` | `str` | — | Description. |
| `status` | `str` | `"reconciled"` | Status. |
| `source` | `str` | `"wms-http"` | Source tag. |

### WmsImportReport

`wms_import.WmsImportReport` — **Purpose:** parsed WMS report metadata and its
normalized transaction specifications.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `leave_year` | `int` | Leave year. |
| `leave_year_start` | `str` | Report start date. |
| `leave_year_end` | `str` | Report end date. |
| `generated_by` | `str \| None` | Report generator. |
| `generated_date` | `str \| None` | Report generation date. |
| `specs` | `list[WmsTransactionSpec]` | Normalized rows. |
| `ignored_rows` | `int` | Count of ignored rows. |

---

## Read API

The diagram for this section is at the top of
[Storage and locking](#storage-and-locking).

### ReadApiError

`read_api.ReadApiError` — **Purpose:** a structured read failure with a
machine-readable code and field.

**Base class:** `ValueError`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `code` | `str` | Error code (e.g. `LEAVE_YEAR_NOT_FOUND`). |
| `field` | `str` | The field concerned. |

**Methods**

- `__init__(self, code: str, field: str, message: str) -> None` — stores `code`
  and `field`.

The `read_api` facade's `read(files, request, *, local_date)` dispatches every
read operation and wraps failures in `ReadApiError`; see
[MCP Administration](Admin-Manual-MCP-Administration) for the full operation
list.

---

## Charting

### Diagram

This diagram covers **Charting** and the **MCP server** sections that follow.
The three chart specs and the coordinate scaler are plain value objects; the
MCP side shows the catalog's `Parameter` and `Command` pair, the trusted
`Policy` (a `PureModel`), and the `Executor` that authorizes and runs each call.

```mermaid
%% Use or Lose — UML class diagram: Adapters and MCP server
%% Covers charting.LeaveChartSpec, ComparisonChartSpec, ChartDimensions;
%% mcp.catalog.CatalogError, Parameter, Command; mcp.policy.PolicyError, Policy;
%% mcp.execution.Executor.
%% Source of truth: docs/uml/adapters-mcp.mmd (rendered inline in
%% Admin-Manual-Class-Reference.md on the wiki).
classDiagram
    direction TB

    class LeaveChartSpec {
        <<frozen dataclass>>
    }
    class ComparisonChartSpec {
        <<frozen dataclass>>
    }
    class ChartDimensions
    class CatalogError {
        <<exception>>
    }
    class Parameter {
        <<dataclass>>
    }
    class Command {
        <<dataclass>>
    }
    class PolicyError {
        <<exception>>
    }
    class Policy {
        <<frozen via init=False>>
    }
    class Executor

    class PureModel {
        <<base class>>
    }
    class ValueError {
        <<external stdlib>>
    }

    PureModel <|-- Policy
    ValueError <|-- CatalogError
    ValueError <|-- PolicyError

    Command *-- Parameter : "parameters"
    Executor --> Policy : "policy"
    Executor ..> Command : "resolves tool"
```

Source: [`docs/uml/adapters-mcp.mmd`](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/uml/adapters-mcp.mmd).

### LeaveChartSpec

`charting.LeaveChartSpec` — **Purpose:** static identity and data selection for
one balance-chart companion executable.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `app_name` | `str` | — | Executable name. |
| `title` | `str` | — | Chart title. |
| `category` | `str` | — | Leave category. |
| `product` | `str` | — | Product label. |
| `point_field` | `str` | `"balance_hours"` | Field name in the JSON point. |

### ComparisonChartSpec

`charting.ComparisonChartSpec` — **Purpose:** static identity and scale policy
for one comparison-chart companion executable.

**Base class:** `object`; declared `@dataclass(frozen=True)`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `app_name` | `str` | — | Executable name. |
| `title` | `str` | — | Chart title. |
| `category` | `str` | — | Leave category. |
| `product` | `str` | — | Product label. |
| `value_field` | `str` | `"balance_hours"` | Field name in the JSON point. |
| `y_rounding` | `int` | `10` | Y-axis rounding. |

### ChartDimensions

`charting.ChartDimensions` — **Purpose:** scale the common chart coordinate
system to an output resolution.

**Base class:** `object`.

**Methods**

- `__init__(self, width_pixels: int = BASE_WIDTH, y_max: Decimal = Decimal("10")) -> None` — computes `height`, `plot_left`, `plot_top`, `plot_right`, `plot_bottom`, and `scale` from the width and the module's fixed plot constants.

**Attributes** (set in `__init__`)

| Name | Type | Meaning |
| --- | --- | --- |
| `width` | `int` | Output width in pixels. |
| `height` | `int` | Output height in pixels. |
| `plot_left` / `plot_top` / `plot_right` / `plot_bottom` | `int` | Scaled plot box. |
| `y_min` | `Decimal` | Lower bound (`0`). |
| `y_max` | `Decimal` | Upper bound. |
| `scale` | `float` | Width ratio. |

---

## MCP server

The diagram for this section is at the top of [Charting](#charting).

### CatalogError

`mcp.catalog.CatalogError` — **Purpose:** raised when a CLI parameter cannot be
represented faithfully in the MCP schema.

**Base class:** `ValueError`. No extra attributes or methods.

### Parameter

`mcp.catalog.Parameter` — **Purpose:** one CLI parameter and its JSON schema.

**Base class:** `object`; declared `@dataclass`.

**Attributes**

| Name | Type | Meaning |
| --- | --- | --- |
| `key` | `str` | Logical parameter name. |
| `scope` | `tuple[str, ...]` | Command path scope. |
| `click` | `Any` | The underlying Click parameter. |
| `schema` | `dict[str, Any]` | JSON Schema fragment. |

**Properties and methods**

- `option` (property) — `True` when the parameter is an option (has `is_flag`).
- `inventory(self) -> dict` — returns the parameter's discovery record (name,
  CLI name, scope, aliases, type, schema, default, required, multiple, nargs,
  flag/eager/callback/prompt/help metadata).

### Command

`mcp.catalog.Command` — **Purpose:** one discovered MCP tool: its name, path,
parameters, and JSON Schema, plus the logic to validate arguments and build
argv.

**Base class:** `object`; declared `@dataclass`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `name` | `str` | — | Tool name (`use_or_lose_...`). |
| `path` | `tuple[str, ...]` | — | CLI command path. |
| `parameters` | `list[Parameter]` | — | Parameters. |
| `description` | `str` | — | Help text. |
| `schema` | `dict[str, Any]` | — | JSON Schema. |
| `special` | `str \| None` | `None` | Special argv prefix (e.g. `--version`). |

**Methods**

- `values(self, supplied: dict) -> dict` — validates strict JSON types against
  the schema and returns defaults merged with the supplied values. Raises
  `CatalogError` on non-finite numbers or schema violations.
- `argv(self, supplied: dict) -> list[str]` — builds the literal CLI argv from
  validated values (options, repeated flags, positionals, and scope-qualified
  order).
- `inventory(self) -> dict` — returns the tool's discovery record, including its
  side-effect `classification` and whether it is JSON-capable.

### PolicyError

`mcp.policy.PolicyError` — **Purpose:** raised when a tool invocation exceeds the
administrator's configured permissions.

**Base class:** `ValueError`. No extra attributes or methods.

### Policy

`mcp.policy.Policy` — **Purpose:** the trusted MCP policy — full CLI authority by
default, with optional launch-time restrictions on mode, datastore, file roots,
tools, and runtime limits.

**Base class:** `PureModel`; declared `@dataclass(init=False, frozen=True)`,
`__extra__ = "forbid"`.

**Attributes**

| Name | Type | Default | Meaning |
| --- | --- | --- | --- |
| `mode` | `str` | `"full_access"` | `full_access`, `read_only`, `unattended`, or `confirm_writes`. |
| `data_dir` | `Path` | default dir | Default datastore. |
| `allowed_data_dirs` | `tuple[Path, ...]` | `()` | Additional datastores. |
| `file_read_roots` | `tuple[Path, ...]` | `()` | Read roots. |
| `file_write_roots` | `tuple[Path, ...]` | `()` | Write roots. |
| `allowed_tools` | `tuple[str, ...] \| None` | `None` | Allowlist. |
| `denied_tools` | `tuple[str, ...]` | `()` | Denylist. |
| `allow_high_impact` | `bool` | `False` | High-impact permitted. |
| `allow_imports` | `bool` | `False` | Imports permitted. |
| `allow_file_output` | `bool` | `False` | File output permitted. |
| `allow_network` | `bool` | `False` | Network permitted. |
| `executable` | `Path \| None` | `None` | Explicit CLI path. |
| `timeout_seconds` | `float` | `60` | Per-call timeout. |
| `lock_timeout_seconds` | `float` | `30` | Lock timeout. |
| `max_output_bytes` | `int` | `1048576` | Output cap. |
| `audit_log` | `Path \| None` | `None` | Audit log path. |

**Methods**

- `load(cls, path: Path | None) -> Policy` (classmethod) — loads a policy file;
  an explicit policy without a `mode` defaults to `read_only` for backwards
  compatibility.
- `authorize(self, command, supplied, *, protected=()) -> tuple` — validates and
  authorizes a call, returning `(arguments, base, effect)`; raises `PolicyError`
  when the call exceeds the policy.
- `child_environment(self, base, effect) -> dict` — builds the environment for
  the CLI child process, applying datastore pinning and write guards.

### Executor

`mcp.execution.Executor` — **Purpose:** bounded, cancellable CLI subprocess
execution for the MCP server.

**Base class:** `object`.

**Methods**

- `__init__(self, catalog, policy: Policy, config_path: Path | None = None) -> None` — stores the catalog, policy, and config path.
- `async call(self, name: str, arguments: dict) -> dict` — resolves the tool,
  validates and authorizes the arguments, runs the CLI subprocess, and returns a
  result envelope (`ok`, `error`, `exit_code`, `stdout`, `stderr`, `format`, and
  optional `data`).
- `audit(self, name: str, result: dict) -> None` — logs a concise outcome record
  (time, tool, pid, ok, exit code, error, and any record IDs), never complete
  descriptions or responses.

---

## See also

- [Project organization](Admin-Manual-Project-Organization) — the module layout
  these classes live in.
- [Architecture](Admin-Manual-Architecture) — how the core, CLI, GUIs, MCP, and
  Android app share these classes.
- [JSON file definitions](Admin-Manual-JSON-File-Definitions) — the persisted
  shapes these models produce.
- [MCP administration](Admin-Manual-MCP-Administration) — the `Policy` and
  `Executor` classes in use.
