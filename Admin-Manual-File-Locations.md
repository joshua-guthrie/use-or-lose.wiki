# File locations

## Installed programs

| Platform | Programs | Location |
| --- | --- | --- |
| Linux | The full suite (one shared runtime) | `/opt/use-or-lose/releases/<version>/` with `current` pointing at the active release; command links in `/usr/local/bin` |
| Windows | Installed apps | `C:\Program Files\UseOrLose` |

Linux upgrades keep earlier releases beneath `/opt/use-or-lose/releases/`; only
the `current` link switches. A pre-rename install (product name FedLeave) used
`/opt/fedleave`; upgrades from it are migrated automatically by the installer.

## User data

| Platform | Data directory |
| --- | --- |
| Linux | `$XDG_DATA_HOME/use-or-lose`, otherwise `~/.local/share/use-or-lose` |
| Windows | `%LOCALAPPDATA%\use-or-lose` |

A pre-rename installation kept the same data under `…/fedleave`; the new build
does not read that directory — copy it over if you still need it.

### Files in the data directory

| File | Purpose |
| --- | --- |
| `config.json` | User defaults, holiday policy and category rules (see the JSON definitions) |
| `leave_years/<year>.json` | One ledger per federal leave year |
| `holiday_cache/federal_holidays_<year>.json` | The downloaded federal holiday calendar |
| `backups/` | A backup of each ledger written before every modification |
| `reports/` | Your exported month reports and PDFs |
| `.useorlose.lock` | The local datastore lock (transient) |

## Android (in development)

The app keeps the same canonical files (`config.json`, `leave_years/*.json`,
`holiday_cache/*.json`) in app-private no-backup storage under `…/useorlose/`,
managed by a generation store: `generations/<tree-digest>/` holds complete
immutable snapshots, `active.json` points at the current one, and `candidates/`
stages writes before they become active. See the Android development page.
