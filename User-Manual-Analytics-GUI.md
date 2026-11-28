# Analytics GUI

`UseOrLoseAnalytics` is the read-only analysis companion: it opens one leave year
through the CLI and renders seasonality, heatmaps, cumulative usage and yearly
comparisons. All calculations come from the shared accounting core; the app
never edits your ledger.

Launch it with `UseOrLoseAnalytics`, pick a leave year, and choose the **Analytics**
view for seasonality and heatmaps, **Planning** for the what-if planner, or
**Comparison** for year-over-year numbers.

Every report value traces back to the CLI (`snapshot`, `list`, `balance`); the
[CLI command reference](Admin-Manual-CLI-Command-Reference) documents those
outputs field by field.
