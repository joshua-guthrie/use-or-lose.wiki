# Getting started

Use or Lose is an offline leave ledger for U.S. federal employees. Three ways to
run it:

| Surface | Command |
| --- | --- |
| CLI | `use-or-lose` |
| Calendar GUI | `UseOrLoseCalendar` |
| Analytics GUI | `UseOrLoseAnalytics` |

## Install

**Linux:** `curl -fsSL https://raw.githubusercontent.com/joshua-guthrie/use-or-lose/master/installer/linux/install.sh | bash`

**Windows:** run the `UseOrLose-Setup-<version>-Windows-x64.exe` wizard from the
[latest release](https://github.com/joshua-guthrie/use-or-lose/releases/latest).

Details, upgrade and uninstall steps: [Admin manual — Installation](Admin-Manual-Installation).

## First leave year

The ledger starts empty. Create a year with **manual starting balances** (you
enter what you had when the year began) or **carry over from the previous year**
(the ending balances, caps and expiring lots become the new year's starting
state). Walk-throughs: [Using the CLI](User-Manual-Using-the-CLI).

## Where your data lives

Offline, on your own machine: `~/.local/share/use-or-lose` (Linux) or
`%LOCALAPPDATA%\use-or-lose` (Windows). Everything — ledgers, config, holiday
cache, backups — is plain JSON. See [Admin manual — File locations](Admin-Manual-File-Locations).

## The two GUIs

- **Calendar** — the month grid, the balance card, day editing, year setup and
  carryover review, and PDF month reports. [Guide](User-Manual-Calendar-GUI)
- **Analytics** — seasonality, heatmaps, cumulative usage and yearly
  comparisons. [Guide](User-Manual-Analytics-GUI)
