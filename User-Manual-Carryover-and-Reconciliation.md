# Carryover and reconciliation

The starting balance of a linked year comes from the previous year's closing
balance. Two workflows matter in practice:

1. **Creating the successor** — `use-or-lose init --from-year SOURCE --year TARGET`
   (or the Calendar's carryover setup). It applies the category caps, carries
   eligible lots with their earning dates and deadlines, and reports every
   reduction. See [Using the CLI](User-Manual-Using-the-CLI).

2. **When the source changes later** — if you edit the previous year after the
   successor exists, the successor's starting balance can go stale.
   `use-or-lose carryover-status --year YEAR --json` reports it read-only, and
   `use-or-lose carryover-reconcile` previews and applies the refreshed
   generated carryover while preserving genuine activity. The Calendar and the
   Android app surface the same review with the exact recomputed numbers.
