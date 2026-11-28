# Android development

The phone app is under active development in `android/` and is **not yet
published**. Status: milestones I01–I08 complete (project, Chaquopy bridge,
read-only core, private generation store, Calendar, year setup, carryover, day
editing) — 56 JVM and 87 device tests green against the pinned specification.

- The app is Kotlin + Jetpack Compose and runs the **same `src/useorlose/`
  accounting core** in-process via Chaquopy — no duplicated accounting code.
- The specification, mockups, acceptance cases and QA evidence live under
  `android/specification/`, `android/qa/` and `android/implementation/`.
- Build and test commands are in `android/README.md`.

Upcoming milestones cover history and corrections, reconciliation, force
balance, expirations, parental leave, the report families, backup share and
restore, settings, and the release rehearsal.
