# Companion charts and comparisons

## Companion Applications

`use-or-lose` is the main application. Every application in this section is a
companion built on its CLI contract; none maintains a separate leave database.
These programs began as examples of how scripts and GUIs could consume the
backend, then proved useful enough to ship with the project.

The chart companion applications use the same styling, fonts, and color palette. Traditional leave balance charts use straight connections between pay-period points: current and historical data is solid, while future data is dashed in the same color and thickness. They scale their Y-axis from 0 to the maximum leave balance, rounded up to the nearest 10 hours, so the scale stays readable without clipping the highest point. The yearly comparison charts use the same visual style, but they round the Y-axis up to the nearest 10 hours for most categories and to the nearest 50 hours for annual and sick leave.

Supported leave chart apps:

- `AnnualLeaveChartForTheYear`
- `SickLeaveChartForTheYear`
- `CreditHoursChartForTheYear`
- `CompTimeChartForTheYear`
- `TravelCompChartForTheYear`
- `TimeOffAwardChartForTheYear`

Yearly comparison apps:

- `AnnualLeaveYearlyComparison`
- `SickLeaveYearlyComparison`
- `CreditHoursYearlyComparison`
- `CompTimeYearlyComparison`
- `TravelCompYearlyComparison`
- `TimeOffAwardYearlyComparison`
- `OvertimeYearlyComparison`

The chart apps are intentionally not provided for Holiday, Admin Leave, LWOP, Military Leave, Court Leave, Religious Comp, or Restored Annual.

### Companion Application: UseOrLoseAnalytics

`UseOrLoseAnalytics` is the read-only companion for seasonality, calendar
heatmaps, overtime, compensatory-time, credit-hour analysis, and cumulative
usage. Launch it directly, or choose **Analysis > Analytics...** in
`UseOrLoseCalendar`; the calendar passes its selected backend, leave year, font
size, PDF folder, and exact resolved data directory.

The pages are Summary, Seasonality, Calendar Heatmap, Overtime, Comp,
and Credit, and Cumulative Usage. The What-if Planner opens in its own window
from Analysis > Planning and is not part of the Analytics tab set. Monthly views combine horizontal bar charts with their supporting
tables. Time-based tables distinguish Through Today, Future Scheduled, and Full
Leave Year values; double-clicking a row opens its supporting transactions.
The application never modifies leave data or displays backend/data-directory
diagnostics in the user interface.

Summary provides the headline leave-use, overtime, comp-time, credit-hour, and
data-quality measures for the selected leave year:

![Use or Lose Analytics summary](examples/useorlose-analytics-main.png)

Seasonality compares leave use and work patterns by month, weekday, and pay
period, with a chart and the exact values shown together:

![Use or Lose Analytics seasonality](examples/useorlose-analytics-seasonality.png)

Calendar Heatmap shows when leave was used or time was earned. Its selector only
offers leave types and directions that have non-zero data. Choose **Year at a
Glance** for the continuous week-column heatmap, or **Monthly Calendars** to see
the whole leave year as separate month-by-month calendar grids:

![Use or Lose Analytics calendar heatmap](examples/useorlose-analytics-calendar-heatmap.png)

Overtime, Comp, and Credit explains earned, used, paid-out, forfeited, expired,
and outstanding hours, including monthly charts and supporting tables:

![Use or Lose Analytics overtime, comp, and credit analysis](examples/useorlose-analytics-overtime-comp-credit.png)

Double-click a table row to inspect the transactions supporting that result:

![Use or Lose Analytics supporting-transactions dialog](examples/useorlose-analytics-supporting-transactions.png)

```bash
UseOrLoseAnalytics --backend /path/to/use-or-lose --year 2026 \
    --data-dir /path/to/use-or-lose-data --pdf-folder /path/to/reports
```

#### Cumulative Usage

Open **Analysis > Analytics... > Cumulative Usage** in Calendar, or choose the
**Cumulative Usage** tab in Analytics. The global Leave Year selects the year;
choose one category or an explicit sum of absence categories. Annual is the
default. Sick and purpose-restricted leave are included only when selected;
overtime and FMLA entitlement tracking are excluded from physical absence.
Existing yearly balance-comparison commands retain their behavior.

The chart is the running total of effective `used` hours from the year start
through each date across the whole leave year. It uses all effective used
statuses; denied, cancelled and void rows are excluded. Earned hours, openings,
awards, adjustments, corrections, expirations and forfeitures are not absence.
Future dated entries are included, and planned/requested dates do not establish
attendance.

There is no cutoff, alignment, reference-year comparison or coverage
confirmation. The chart and its **Data Table** show the same cumulative totals.

**Open Chart** shows the daily table and offers PNG, PDF and Print for the graphic. Loading and
calculation run in workers; controls reuse the cached snapshot, Refresh reloads
the selected backend, and stale results are discarded after edits/cancellation.
No usage action changes leave data. File > Help/F1 opens the offline
instructions at this view.

#### What-if Planner

Choose **Analysis > Planning > What-if Planner...** in the calendar.
`UseOrLoseAnalytics --view planning` opens the same view directly; there is no
separate planner executable or CLI planning command.

The planner compares the unchanged **Scheduled baseline** with a session-only
scenario. Choose the cutoff, horizon, scenario name, and category. The cutoff
defaults to today, clamped to the selected leave year's bounds; the horizon
defaults to its actual end. Set an optional reserve for each category using
**Category** and **Reserve**. Equality with the reserve is allowed; a breach
means the daily closing balance is strictly below it. Categories are never
pooled into a combined bank. Purpose-restricted choices are labeled, and a
projected balance does not establish eligibility for their use.

Use **File > Help...** (or **F1**) in the planning window for detailed offline instructions
for the What-if Planner. Hover over buttons for
explanations. Help is included in source/wheel packages and installed bundles.

- **Scenario rows** is the single editor. Every eligible scheduled booking
  appears automatically as a **Scheduled** row with the operation **Unchanged**.
  Set the row's Operation to **Remove** to omit that original from the scenario,
  or **Replace** to substitute only its leave category through **Replacement
  Leave Type**. Original date and hours stay fixed, and the baseline and ledger
  retain every original. Removed or replaced Scheduled rows stay visible.
- **Add tentative use** creates a **Proposed** row with editable Date, Leave
  Type, Hours and Note. Proposed rows offer only **Add** or **Remove**; Remove
  discards that tentative addition. Click a Proposed Date cell to open a
  calendar, or press Space/Enter on it. Choose a day after the Starting Date
  through the horizon; Cancel preserves the original date. F2 still allows ISO
  date text. Choosing a date does not establish available workday capacity;
  inspect warnings and capacity results.
- **Undo selected changes** resets selected Scheduled rows to Unchanged and
  discards selected Proposed rows. **Reset all changes** returns every
  Scheduled row to Unchanged, removes all Proposed rows, and preserves name,
  Starting Date, horizon and reserves. Scheduled originals never disappear;
  neither action changes or cancels real bookings. Legacy scenarios that
  combine several originals in one operation are shown read-only with an
  explanation. Use **Reset all changes** to clear them.

For example, 100 hours at cutoff, an 8-hour accrual, and a scheduled 16-hour use
give a 92-hour baseline. Adding a later 24-hour use gives 68 hours and breaches
an 80-hour reserve on that later date. Replacing the scheduled 16 hours with
24 gives 84 hours; removing it gives 108. These are balance examples: entering
16 or 24 hours on one eight-hour workday also produces a separate capacity
conflict. The requested hours remain visible for analysis.

Charts show daily **closing** balances, a cutoff marker, an optional reserve
line, and distinct scheduled/tentative markers. Same-day event ordering does
not establish intraday availability. The Summary tab lists each leave type with
its balance on the horizon date, starting balance, minimum balance, and the
latest date on which that minimum occurs. Excused, holiday, LWOP, and any leave
type whose baseline balance is never positive are omitted. The **Daily closing
balances** tab uses the same calculated result. A scenario can end
positive yet have an earlier negative balance; the first shortfall and minimum
dates remain visible. Annual pre-cap balance, carryover, and prospective
forfeiture appear only when the horizon reaches the actual leave-year end.
Unknown metrics show **N/A**, rather than zero.

Capacity uses configured workdays and start/end/lunch hours, cached observed
nonworking holidays, and scheduled absences across categories. Irregular rosters
are not reconstructed. Missing schedule/holiday context makes affected capacity
unknown. Canonical accrual posting dates and rate changes apply once; expiring
lots retain explicit links and use earliest eligible expiration first. Scenario
changes recalculate derived disposals. Missing original lot provenance or
unsupported policy produces warnings and unknown affected metrics.

**Recorded Through Cutoff** describes effective dated rows in the current
snapshot. Past planned/requested rows are unresolved, not proof of attendance.
A historical cutoff uses presently available records. The displayed history
reflects the current snapshot.

**Open Chart** displays the projection and its supporting daily table.
Drafts stay in the planning window and are discarded when it closes.
The planner reads existing leave data to calculate projections. Enter real
bookings separately through Calendar or the CLI.

Edits reuse the cached snapshot. **Refresh** reads current backend data and
revalidates references. Stale rows remain visible so you can review the updated
originals, resolve their references, or undo the affected draft operation.
Old worker results are discarded after edits, source changes, cancellation, or
close.

#### Seasonality

Seasonality has exactly two selectors: **Analysis** and **Leave Type**. The
default is **Leave Used by Month** + **All Leave Used**, preserving the original
absence totals. Choose a type such as **Comp Time — Used**, **Travel Comp —
Earned**, or **Paid Parental Leave (PPL) — Earned** to inspect that activity by
month, weekday, or actual pay period. Supported types remain selectable with
zero activity, and a missing selection after refresh safely returns to All Leave
Used. PPL choices appear when supported by the selected backend.

The original five Analysis options remain in the same order. Leave Type is
enabled for the first three date groupings, and disabled for **Overtime Worked
by Month** and **Net Leave Accumulation by Month**; those calculations retain
their existing behavior. Returning to a leave grouping restores the type choice.
The selected type/activity appears in the chart title, supporting table,
drilldown and popup chart. Saved chart filenames distinguish selections.

Earned views include genuine new comp, travel-comp, credit-hour, award, restored
annual and PPL credits. Annual and sick earned/accrual choices are excluded.
Rollover lots, openings and balance adjustments are not new earnings, even when
a carried lot has an `earned` direction. Documented legacy credit `worked` rows
count as credits; suspected duplicate worked/earned pairs warn and exclude the
uncertain worked row. Unverified carryover provenance is excluded with source-ID
warnings instead of inflating totals. Restored annual is labeled **Restored**.

**Recorded Through Cutoff** includes effective past planned/requested entries
and does not assert attendance. Used views label later entries **Future
Scheduled**; earned views label them **Future Dated**. FMLA, when available,
appears only as **FMLA Tracking — Used** and includes derived PPL consumption;
All Leave Used excludes FMLA tracking so physical absence is counted once.
Unknown/incomplete totals carry diagnostics and `N/A` rather than a verified
zero. Charts use the cached CLI snapshot and never write source ledgers.

Calendar Heatmap, Summary and the Overtime/Comp/Credit tab retain their existing
controls and data; the new Leave Type selector applies only to Seasonality.

### Companion Application: AnnualLeaveChartForTheYear

A companion application that generates a PNG chart of annual leave balances throughout the leave year. It polls data from the `use-or-lose` application and renders a visual representation with:

- Annual leave balance line chart
- Pay period markers on the X-axis
- Use-or-lose threshold line (240 hours)
- Grid lines for easy reading
- Straight balance connections, solid through today and dashed for future data

Sample output:

![Annual leave chart sample](examples/annual-leave-chart-sample.png)

### Usage

```bash
AnnualLeaveChartForTheYear --year 2026 --outputFile chart.png
AnnualLeaveChartForTheYear --year 2026 --outputFile chart.png --resolution 3220
```

### Options

- `--year YYYY`: Leave year (required if no current leave year can be inferred)
- `--outputFile PATH`: Output PNG file path (required; must end with `.png`)
- `--resolution PIXELS`: Image width in pixels; height is scaled maintaining aspect ratio (default: 1610). Common values: 1610 (standard), 3220 (double resolution), 805 (half resolution)
- `--data-dir PATH`: Optional use-or-lose data directory override. If omitted, the chart app uses the same default data directory as `use-or-lose`: `~/.local/share/use-or-lose` on Linux/macOS, or `%LOCALAPPDATA%\use-or-lose` on Windows.

### Requirements

The `AnnualLeaveChartForTheYear` application requires `use-or-lose` to be in one of the following locations:

1. Same directory as the executable
2. In the system PATH
3. Beside the companion executable in the shared distribution suite

If `use-or-lose` cannot be found, the application exits with a helpful error explaining that the current Use or Lose suite and its companion applications must remain together.

### Companion Application: SickLeaveChartForTheYear

A companion application that generates a PNG chart of sick leave balances throughout the leave year. Like AnnualLeaveChartForTheYear, it polls data from the `use-or-lose` application and renders a visual representation with:

- Sick leave balance line chart
- Pay period markers on the X-axis
- Straight balance connections, solid through today and dashed for future data
- Dynamic Y-axis scaling from 0 to the maximum balance rounded up to the nearest 10 hours

Sample output:

![Sick leave chart sample](examples/sick-leave-chart-sample.png)

### Usage

```bash
SickLeaveChartForTheYear --year 2026 --outputFile sick_chart.png
SickLeaveChartForTheYear --year 2026 --outputFile sick_chart.png --resolution 3220
```

### Options

- `--year YYYY`: Leave year (required if no current leave year can be inferred)
- `--outputFile PATH`: Output PNG file path (required; must end with `.png`)
- `--resolution PIXELS`: Image width in pixels; height is scaled maintaining aspect ratio (default: 1610). Common values: 1610 (standard), 3220 (double resolution), 805 (half resolution)
- `--data-dir PATH`: Optional use-or-lose data directory override. If omitted, the chart app uses the same default data directory as `use-or-lose`: `~/.local/share/use-or-lose` on Linux/macOS, or `%LOCALAPPDATA%\use-or-lose` on Windows.

### Requirements

The `SickLeaveChartForTheYear` application requires `use-or-lose` to be in one of the following locations:

1. Same directory as the executable
2. In the system PATH
3. Beside the companion executable in the shared distribution suite

If `use-or-lose` cannot be found, the application exits with a helpful error explaining that the current Use or Lose suite and its companion applications must remain together.

### Companion Application: CreditHoursChartForTheYear

A companion application that generates a PNG chart of credit hour balances throughout the leave year. It uses the same styling, fonts, colors, and Y-axis scaling rules as the annual and sick chart applications.

Sample output:

![Credit hours chart sample](examples/credit-hours-chart-sample.png)

### Usage

```bash
CreditHoursChartForTheYear --year 2026 --outputFile credit_hours_chart.png
CreditHoursChartForTheYear --year 2026 --outputFile credit_hours_chart.png --resolution 3220
```

### Options

- `--year YYYY`: Leave year (required if no current leave year can be inferred)
- `--outputFile PATH`: Output PNG file path (required; must end with `.png`)
- `--resolution PIXELS`: Image width in pixels; height is scaled maintaining aspect ratio (default: 1610). Common values: 1610 (standard), 3220 (double resolution), 805 (half resolution)
- `--data-dir PATH`: Optional use-or-lose data directory override. If omitted, the chart app uses the same default data directory as `use-or-lose`: `~/.local/share/use-or-lose` on Linux/macOS, or `%LOCALAPPDATA%\use-or-lose` on Windows.

### Requirements

The `CreditHoursChartForTheYear` application requires `use-or-lose` to be in one of the following locations:

1. Same directory as the executable
2. In the system PATH
3. Beside the companion executable in the shared distribution suite

If `use-or-lose` cannot be found, the application exits with a helpful error explaining that the current Use or Lose suite and its companion applications must remain together.

### Companion Application: CompTimeChartForTheYear

A companion application that generates a PNG chart of comp time balances throughout the leave year. It uses the same styling, fonts, colors, and Y-axis scaling rules as the annual and sick chart applications.

Sample output:

![Comp time chart sample](examples/comp-time-chart-sample.png)

### Usage

```bash
CompTimeChartForTheYear --year 2026 --outputFile comp_time_chart.png
CompTimeChartForTheYear --year 2026 --outputFile comp_time_chart.png --resolution 3220
```

### Options

- `--year YYYY`: Leave year (required if no current leave year can be inferred)
- `--outputFile PATH`: Output PNG file path (required; must end with `.png`)
- `--resolution PIXELS`: Image width in pixels; height is scaled maintaining aspect ratio (default: 1610). Common values: 1610 (standard), 3220 (double resolution), 805 (half resolution)
- `--data-dir PATH`: Optional use-or-lose data directory override. If omitted, the chart app uses the same default data directory as `use-or-lose`: `~/.local/share/use-or-lose` on Linux/macOS, or `%LOCALAPPDATA%\use-or-lose` on Windows.

### Requirements

The `CompTimeChartForTheYear` application requires `use-or-lose` to be in one of the following locations:

1. Same directory as the executable
2. In the system PATH
3. Beside the companion executable in the shared distribution suite

If `use-or-lose` cannot be found, the application exits with a helpful error explaining that the current Use or Lose suite and its companion applications must remain together.

### Companion Application: TravelCompChartForTheYear

A companion application that generates a PNG chart of travel comp balances throughout the leave year. It uses the same styling, fonts, colors, and Y-axis scaling rules as the annual and sick chart applications.

Sample output:

![Travel comp chart sample](examples/travel-comp-chart-sample.png)

### Usage

```bash
TravelCompChartForTheYear --year 2026 --outputFile travel_comp_chart.png
TravelCompChartForTheYear --year 2026 --outputFile travel_comp_chart.png --resolution 3220
```

### Options

- `--year YYYY`: Leave year (required if no current leave year can be inferred)
- `--outputFile PATH`: Output PNG file path (required; must end with `.png`)
- `--resolution PIXELS`: Image width in pixels; height is scaled maintaining aspect ratio (default: 1610). Common values: 1610 (standard), 3220 (double resolution), 805 (half resolution)
- `--data-dir PATH`: Optional use-or-lose data directory override. If omitted, the chart app uses the same default data directory as `use-or-lose`: `~/.local/share/use-or-lose` on Linux/macOS, or `%LOCALAPPDATA%\use-or-lose` on Windows.

### Requirements

The `TravelCompChartForTheYear` application requires `use-or-lose` to be in one of the following locations:

1. Same directory as the executable
2. In the system PATH
3. Beside the companion executable in the shared distribution suite

If `use-or-lose` cannot be found, the application exits with a helpful error explaining that the current Use or Lose suite and its companion applications must remain together.

### Companion Application: TimeOffAwardChartForTheYear

A companion application that generates a PNG chart of time-off award balances throughout the leave year. It uses the same styling, fonts, colors, and Y-axis scaling rules as the annual and sick chart applications.

Sample output:

![Time-off award chart sample](examples/time-off-award-chart-sample.png)

### Usage

```bash
TimeOffAwardChartForTheYear --year 2026 --outputFile time_off_award_chart.png
TimeOffAwardChartForTheYear --year 2026 --outputFile time_off_award_chart.png --resolution 3220
```

### Options

- `--year YYYY`: Leave year (required if no current leave year can be inferred)
- `--outputFile PATH`: Output PNG file path (required; must end with `.png`)
- `--resolution PIXELS`: Image width in pixels; height is scaled maintaining aspect ratio (default: 1610). Common values: 1610 (standard), 3220 (double resolution), 805 (half resolution)
- `--data-dir PATH`: Optional use-or-lose data directory override. If omitted, the chart app uses the same default data directory as `use-or-lose`: `~/.local/share/use-or-lose` on Linux/macOS, or `%LOCALAPPDATA%\use-or-lose` on Windows.

### Requirements

The `TimeOffAwardChartForTheYear` application requires `use-or-lose` to be in one of the following locations:

1. Same directory as the executable
2. In the system PATH
3. Beside the companion executable in the shared distribution suite

If `use-or-lose` cannot be found, the application exits with a helpful error explaining that the current Use or Lose suite and its companion applications must remain together.

## Yearly Comparison Companion Applications

These companion applications compare one leave category across every leave year with data. They use the same visual style as the regular chart apps, but their X-axis is the leave year and the selected date is controlled by `--as-of`.

Shared options:

- `--as-of YYYY-MM-DD|today`: Comparison date; defaults to today.
- `--outputFile PATH`: Output PNG file path (required; must end with `.png`)
- `--resolution PIXELS`: Image width in pixels; height is scaled maintaining aspect ratio (default: 1610). Common values: 1610 (standard), 3220 (double resolution), 805 (half resolution)
- `--data-dir PATH`: Optional use-or-lose data directory override.

The yearly comparison charts round their Y-axis up to the nearest 10 hours for most categories and to the nearest 50 hours for annual and sick leave.

### Companion Application: AnnualLeaveYearlyComparison

A companion application that compares annual leave balances across every leave year with data.

Sample output:

![Annual yearly comparison chart sample](examples/annual-leave-yearly-comparison-sample.png)

Usage:

```bash
AnnualLeaveYearlyComparison --as-of 2026-07-14 --outputFile annual_yearly_comparison.png
```

### Companion Application: SickLeaveYearlyComparison

A companion application that compares sick leave balances across every leave year with data.

Sample output:

![Sick yearly comparison chart sample](examples/sick-leave-yearly-comparison-sample.png)

Usage:

```bash
SickLeaveYearlyComparison --as-of 2026-07-14 --outputFile sick_yearly_comparison.png
```

### Companion Application: CreditHoursYearlyComparison

A companion application that compares credit hour balances across every leave year with data.

Sample output:

![Credit hours yearly comparison chart sample](examples/credit-hours-yearly-comparison-sample.png)

Usage:

```bash
CreditHoursYearlyComparison --as-of 2026-07-14 --outputFile credit_hours_yearly_comparison.png
```

### Companion Application: CompTimeYearlyComparison

A companion application that compares comp time balances across every leave year with data.

Sample output:

![Comp time yearly comparison chart sample](examples/comp-time-yearly-comparison-sample.png)

Usage:

```bash
CompTimeYearlyComparison --as-of 2026-07-14 --outputFile comp_time_yearly_comparison.png
```

### Companion Application: TravelCompYearlyComparison

A companion application that compares travel comp balances across every leave year with data.

Sample output:

![Travel comp yearly comparison chart sample](examples/travel-comp-yearly-comparison-sample.png)

Usage:

```bash
TravelCompYearlyComparison --as-of 2026-07-14 --outputFile travel_comp_yearly_comparison.png
```

### Companion Application: TimeOffAwardYearlyComparison

A companion application that compares time-off award balances across every leave year with data.

Sample output:

![Time off award yearly comparison chart sample](examples/time-off-award-yearly-comparison-sample.png)

Usage:

```bash
TimeOffAwardYearlyComparison --as-of 2026-07-14 --outputFile time_off_award_yearly_comparison.png
```

### Companion Application: OvertimeYearlyComparison

A companion application that compares overtime worked across every leave year with data.

Sample output:

![Overtime yearly comparison chart sample](examples/overtime-yearly-comparison-sample.png)

Usage:

```bash
OvertimeYearlyComparison --as-of 2026-07-14 --outputFile overtime_yearly_comparison.png
```

### Companion Application: UseOrLoseMonthReportGraphic

A companion application that generates a landscape 16:9 graphical month report. It treats `use-or-lose` as the data source, calls the public CLI commands, and does not read leave-year data files directly. PNG is the primary output format and SVG is also supported.

The report includes:

- Calendar grid with leave entries, holidays, pay days, pay-period-end markers, and today marker
- Pay-period table for periods touching the displayed month, including earned, used, and ending balance columns
- As-of-today balance table with use-or-lose values
- Leave category abbreviation table covering all supported leave types

The report queries `use-or-lose use-or-lose` directly for the year-end projection used in the balance table. That keeps the use-or-lose value independent from the month payload’s projected balance field.

Transaction IDs, descriptions, sources, statuses, and data file paths are intentionally omitted from the report.

Sample output:

![Month report graphic sample](examples/month-report-sample.png)

### Usage

```bash
UseOrLoseMonthReportGraphic --year 2026 --month July --outputFile july-report.png
UseOrLoseMonthReportGraphic --year 2026 --month 7 --outputFile july-report.svg
UseOrLoseMonthReportGraphic --outputFile current-month.png --resolution 3840
```

If both `--year` and `--month` are omitted, the current local year and month are used. If either one is provided, both are required.

### Options

- `--outputFile PATH`: Output file path (required; must end with `.png` or `.svg`)
- `--year YYYY`: Calendar year to report
- `--month MONTH`: Month number (`1` through `12`) or full English month name such as `July`
- `--resolution PIXELS`: Output image width in pixels; height is 16:9 landscape (default: 1920, minimum: 800, maximum: 7680)
- `--data-dir PATH`: Optional `use-or-lose` data directory override
- `--use-or-lose PATH`: Explicit path to the `use-or-lose` executable
- `--overwrite`: Replace an existing output file
- `--verbose`: Print diagnostic information after rendering
- `--quiet`: Suppress non-error output

### Requirements

The `UseOrLoseMonthReportGraphic` application requires `use-or-lose` to be available in one of these locations:

1. Same directory as the executable
2. In the system PATH
3. Beside the companion executable in the shared distribution suite

If `use-or-lose` cannot be found, pass `--use-or-lose PATH` or install/build the main `use-or-lose` executable.

### Pay Days

New leave-year files store a `pay_date` on each pay period. Existing leave-year files remain supported; when `pay_date` is missing, use-or-lose infers it as six days after the pay period end date, which matches the every-other-Friday pay date for the standard Sunday-through-Saturday biweekly pay periods generated from the OPM leave-year schedule. OPM notes that some agency payroll systems use different pay-period schedules, so manually edited or imported data may provide explicit `pay_date` values when needed.
