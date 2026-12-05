# Android Operator Manual

> **Status: in development — the Android app is not yet published.**
> This manual is a **draft** written against the named test-track candidate
> (`0.1.0-test-draft`, application ID `com.westmouthbay.useorlose`, compatible
> with desktop Use or Lose 1.1.1). It will be verified again against the
> approved distribution build before these instructions are published as
> operator guidance. Until then, treat every step as **to be confirmed on the
> approved build**, and treat the sections marked "not yet verified" as
> expected behavior, not promises. Development status and roadmap:
> [Admin manual — Android development](Admin-Manual-Android-Development).

**This manual is for** a phone user who wants a personal leave ledger on the phone, or who wants to move one between the phone and a desktop. It assumes you can install an app and use a phone keyboard. The app keeps your data **on the phone, offline**, in app-private storage — it never sends your leave data anywhere.

**First successful task (planned):** open the app, create or restore a leave year, enter leave for one day, and find the updated balance. That path is Chapters 1–3.

**Where to get help:** the app's offline **Help** screens and the About screen (version and build). For project support, use the [official project website](https://www.westmouthbay.com/UseOrLose-application/). For schedule, entitlement, or payroll questions, ask **your agency** — the app records and checks what you enter; it does not decide eligibility.

**Shared definitions** (leave year, pay period, balance date, leave category, accrual, carryover, expiration, planned vs. recorded activity, reconciliation) live in the [CLI Operator Manual's glossary](Operator-Manual-CLI#words-used-throughout-this-manual); the four manuals share them.

## 1. First launch and local data

### Welcome

The first launch shows **Welcome to Use or Lose** with two choices:

- **Set up leave year** — create a new ledger, either from opening balances or by carrying over from an adjacent year already on the phone.
- **Restore backup** — bring in a backup file you saved earlier (see [Chapter 7](#7-back-up-restore-or-move-a-ledger)).

### Set up a leave year

1. Choose **Set up leave year**. Enter the leave year and the **first day of pay period 1** from your agency's actual schedule (the OPM 2026 year starts 2026-01-11).
2. Choose the opening method the build offers: **Manual starting balances** (enter what you had when the year began) or **Carry over from [previous year]** when an adjacent year exists on the phone.
3. If the build offers **Balances as of Today**, you can start from the balances you hold **right now** instead of from the year opening — the app treats that date's balances as the baseline. Where it is offered, it shows the method choice and its review explicitly. **Blank entries use 0 h.**
4. Review the confirmation screen — it states what will be created before anything is written. Cancel creates nothing.
5. Confirm, and the new year opens in Calendar.

As with the desktop and CLI, a manual opening entered as plain numbers has no earning dates for comp and travel comp, so expiration tracking will warn until you record the original dated earnings.

### Find the new year

After setup, Calendar shows the new year. The bottom navigation has three tabs:

- **Calendar** — the month grid, balances, and day editing.
- **Reports** — charts and report views.
- **Settings** — data, backups, preferences, and Help.

### Your data and why a separate backup matters

The ledger lives in **app-private storage on the phone**. Android may clear that storage when the app is uninstalled or its data is reset, and nothing outside the app can read it. **Save a backup separately** (Share backup, Chapter 7) before a device switch, an app data reset, or an uninstall. A backup is a JSON file you keep in a place you control (your files, a cloud drive) — it is the only portable copy.

## 2. Navigate Calendar and read balances

### The month grid

- Swipe or use the month controls to move between months; the **Today** control returns to the current month and resets the balance date to today.
- Each day cell shows its number and nonzero entries; markers show pay days, pay-period endings, and holidays (when enabled). A blank cell means zero — not missing data.
- The app marks **expiring leave** on a lot's last eligible date when a known, usable lot has hours left and its deadline falls within your reminder thresholds (Settings). A marked date exposes the notation in its day detail and to TalkBack.

### The balance area

- The Calendar shows balances **As of today · [date]** — everything dated on or before today. The **Calendar date and the balance date are separate**: browse any month while the balance stays as of today; the full balance list and the date picker let you read a balance through any date you choose.
- **Pay-period details** show the earned, used, and ending balances for the periods touching the displayed month.
- **Projected** amounts (future accruals and your planned future entries) are labeled as projections; **unavailable** values (such as FMLA remaining before your history is reviewed) show as not available rather than as a made-up number.
- A January date can belong to the **previous leave year** — the year label follows the leave-year bounds (2026 runs through 2027-01-09).

### Read dates, hours, and labels

Hours are decimal: thirty minutes is 0.5. Earned and used hours appear with their category names; the Calendar's marker legend explains each abbreviation (A = Annual, S = Sick, PPL, FMLA, OT = Overtime, Comp, Cr = Credit, TC = Travel Comp, RA = Restored Annual, and so on). **Leave Category** is the app's term for the kind of leave; the day editor asks you to **Choose a leave category** when adding an entry.

## 3. Make and correct an entry

### Add an entry

1. Tap a date in Calendar.
2. Choose **Add entry**.
3. Pick the **Leave Category**, the **direction** (Use or Earn), and enter positive hours (thirty minutes is 0.5). Confirm with **Add entry**.
4. Review the change summary, then confirm the save. Calendar returns to the updated month and the day cell now shows the entry.

The same day screen supports **editing the day as a category-and-direction group**: choose **Leave Category and Direction** to change an existing pair's total (choose a leave category and direction first). Back or Cancel preserves the saved ledger — a canceled edit writes nothing.

### Correct or delete one entry

1. Open the day or the **Transactions** list (Calendar menu → **Transactions**).
2. Find the exact row — history shows each entry's date, category, hours, and status.
3. Choose **Correct entry**: enter the right hours and a reason, and review the exact row and change before saving. After saving you see the corrected entry only — it keeps its ID and history; the old value does not remain as a second row. **Correction is also the payroll check-off**: match an entry to your pay statement by correcting it to the statement's hours. (There is no separate "Reconcile entry" action on the phone.)
4. To remove an entry that should never have existed, delete it with its confirmation step.
5. Verify: the day cell, the transaction history, and the balance should all agree.

**Stale review:** if another change landed while you were reviewing, the app tells you the review is stale and saves nothing — reopen and review the refreshed state.

## 4. Close a year and maintain balances

### Carryover review

When the adjacent previous year exists on the phone, setup offers **Carry over from [year]**. Review the plan before confirming: opening hours per category, cap reductions, the retained lots with earning dates and deadlines, and any warnings. A manual setup stays independent — it never reads an older year.

### When the source year changes later

A correction in an earlier year can make a successor's stored opening stale. The app surfaces a **prior-year change notice** with the affected years; open **Carryover review** to see the refreshed openings and lots, then apply explicitly. If the store changed while you were reviewing, the app says so and saves nothing — review the refreshed numbers. If the source year is unavailable, the app says which year it needs rather than guessing.

### Independent-year maintenance

- **Opening balance correction:** set a year's opening balance for one category (Settings → data/maintenance where the build exposes it) with the right hours and reason — the fix for a wrong opening rather than compensating entries.
- **Accrual change:** change annual or sick accrual from an effective date forward; the change is recorded.
- **Force Balance:** record a dated adjustment so a category reads exactly the hours your statement shows on that date, with a comment. Use after tracing a mismatch to entries fails.
- **Expirations:** the Expiring leave screen lists each lot's remaining hours, last eligible date (inclusive), pay periods left, and needed use rate; an eligible extension shows the old and new deadlines and the reason before you confirm. PPL cannot be extended.
- **Diagnosed repair:** where the build exposes a diagnosed opening repair, it names the year and exactly what will change, and asks you to confirm **each fix individually** — there is no bulk approval.

## 5. Track PPL, FMLA, and accounting preferences

The app records employee-entered, agency-confirmed information. A displayed amount does **not** establish eligibility, approval, qualifying service, or an intermittent-use agreement — confirm those with your agency.

- **PPL grant:** on the qualifying date, add **Paid Parental Leave (PPL)** as **Earn** — the earned date starts the 12-calendar-month window. Enter the agency-confirmed hours.
- **PPL use:** enter PPL **Use** on the days taken. PPL use **consumes FMLA automatically**, exactly once.
- **Additional FMLA:** choose **Family and Medical Leave Act (FMLA)** only for additional non-PPL FMLA use; same-day combinations require the overlap review (acknowledge that the FMLA hours are additional, not a mirror). FMLA is a usage tracker, not paid leave.
- **Coverage and history:** FMLA remaining shows as unavailable until the relevant history is reviewed; expiration and balance views show window dates and provisional labels for future or unresolved use. Dates in the expiration and balance views follow the rules in the [CLI manual — Chapter 6](Operator-Manual-CLI#6-track-paid-parental-leave-and-fmla).

**Preferences that change what you see** (display): first day of week, payday offset, marker toggles, and similar display switches. **Preferences that can affect results** (accounting): carryover cap, holiday source, FMLA weekly-hours override, and other coverage settings — these change numbers, so the app requires a review or confirmation where they affect accounting. The screens label which is which.

## 6. Read and share reports

Open **Reports** and choose the year and category. Pick a view by what you want to know:

| Question | View |
| --- | --- |
| "How did my remaining hours change?" | Balance chart / lifecycle views |
| "When do I take leave?" | Seasonality, heatmaps |
| "How does this year compare with last year?" | Year-to-year comparison |
| "How much have I used so far?" | Cumulative usage |

Each view shows **exact values** alongside its chart; tap a value to see the **contributing entries** behind it. Expand a chart to landscape and back as the build supports. Sharesheet sharing hands a copy to the destination app, which then handles that copy under its own settings — check the account or recipient before sharing.

**Month PDF sharing** and **sharing a filtered report** are separate: Calendar's month report offers the PDF path where shipped; Reports shares the view you have filtered. Identify which formats each report offers in the approved build, and verify the attachment opens in a Sharesheet destination before relying on it. **The PDF/PNG shows results; the JSON backup (Chapter 7) carries restorable data.**

## 7. Back up, restore, or move a ledger

### Share backup (save)

**Settings → Share backup** prepares a complete portable archive — your records, including comments — and hands it to the Sharesheet. Choose a destination you control (your files, a cloud drive, a message to yourself) and **verify the JSON copy is actually there** before trusting it. Save a recognizable file name, and save one **before** a device switch, reset, or uninstall.

### Restore backup (bring back)

**Welcome → Restore backup** (or Settings). The system document picker opens; choose the saved JSON file. Review the **preview/apply choices and their effects** — what will be added, replaced, or preserved — and confirm. A canceled or failed handoff writes nothing. After a completed restore, **confirm the destination year range and a known dated balance**.

### Move between phone and desktop (the shared story)

Phone and desktop keep **separate copies**; transfers are explicit file moves. Desktop exports a backup archive ([Desktop manual — Chapter 7](Operator-Manual-Desktop#7-export-a-report-and-protect-your-ledger)); the phone restores it. From phone to desktop, use **Share backup** and get the file onto the computer (drive, cloud, message), then import it in Calendar or the CLI. After a transfer the copies are independent — edits on one side stay there until the next transfer.

- **A whole backup** is the primary path.
- **A single-year share** is narrower: it carries one leave year, and a linked year can also require its **source years** — bring them too.
- **Share leave year is an outbound option only after the shipped build and a receiving desktop app verify it.** Until that verification lands, treat it as not-yet-shipped and use Share backup for transfers.

### Conflict and interrupted restore

For existing data, the preview states what will be added, replaced, or preserved — keep an independent copy of the current ledger, and cancel if the conflict needs thought. A failed handoff or interrupted restore leaves your current data untouched; recover per Chapter 8.

## 8. Check data, recover, and get help

### Check data

**Settings → Data check** (labeled "Data check" or similar in the shipped build): validation **reads your data and reports problems; it never changes a file**. When a problem is found it names the affected **leave year**, including in visible and spoken error text. Checking is read-only.

### Recovery

If the app cannot open the current leave data, the **Recover leave data** screen offers the **verified saved copies** on the phone. Choose one, review which years it contains, and confirm **Open saved copy**. The app explains that a saved copy may be missing recent changes. If no complete saved copy exists on the phone, your files have been kept — use an **external backup** (the JSON file you shared in Chapter 7) via Restore backup.

### Accessibility and display

The shipped build targets TalkBack and keyboard navigation; labels exist where they clarify a gesture or target (for example the marked expiring-leave date announces in day detail). System text scaling is honored; verify a legible example at a larger text size on the approved build.

### Version, Help, and reporting a problem

**About** (in Settings) shows the version and build — quote both in any report. The offline **Help** screens document the installed behavior. To report a problem, use the project support route with: the version, your device and Android version, the steps you took, and the exact error wording — described with **sample or redacted data**. Keep real pay statements, personal comments, identifying screenshots, and full backups private.

## Publication gates (what must happen before this manual is operator guidance)

1. An **approved distribution build** exists (test-track promotion is owner-approved; signing and channel are confirmed).
2. Every step here is **re-verified against that build** — labels, screens, gestures, and Sharesheet behavior included.
3. The pending hardware checks pass: physical handset (TalkBack, large text, airplane mode, Sharesheet receivers) and the desktop↔phone round trips.
4. The **Share leave year** verification lands, or that feature is removed from this manual.

Until then: [development status](Admin-Manual-Android-Development) · [development README](https://github.com/joshua-guthrie/use-or-lose/blob/master/android/README.md).
