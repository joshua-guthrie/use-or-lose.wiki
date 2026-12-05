# Android development

The phone app is under active development in `android/` and is **not yet
published**. Status: the milestone board **I01–I20 is complete** (calendar,
editing, history, maintenance, expirations, parental, preferences, reports,
charts, share, share backup and restore). The release sits at the owner gate:
the Play test-track manifest draft is at `deliverables/0.1.0-test-draft.md`,
and nothing has been signed or uploaded. Remediation rounds for rows 6–9 and
the Leave Category terminology task are in progress — see the repository
passdown for the current list.

- The app is Kotlin + Jetpack Compose and runs the **same `src/useorlose/`
  accounting core** in-process via Chaquopy — no duplicated accounting code.
- The specification, mockups, acceptance cases and QA evidence live under
  `android/specification/`, `android/qa/` and `android/implementation/`.
- Build and test commands are in `android/README.md`.

Remaining before the owner gate: the rows 6–9 remediation rounds (shared
save safeguards, expirations and settings data, reports and charts, calendar
lifecycle and walkthrough), the Leave Category terminology change, and the
release rehearsal.
