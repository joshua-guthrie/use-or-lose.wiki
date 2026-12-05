# File locations

## Installed programs

| Platform | Programs | Location |
| --- | --- | --- |
| Linux | The full suite (one shared runtime) | `/opt/use-or-lose/releases/<version>/` with `current` pointing at the active release; command links in `/usr/local/bin` |
| Windows | Installed apps | `C:\Program Files\UseOrLose` |

Linux upgrades keep earlier releases beneath `/opt/use-or-lose/releases/`, and
the `current` link selects the active release. Upgrading installs the new
release under `/opt/use-or-lose` and updates the command links it manages.
This upgrades the programs, not your user data.

## User data

| Platform | Data directory |
| --- | --- |
| Linux | `$XDG_DATA_HOME/use-or-lose`, otherwise `~/.local/share/use-or-lose` |
| Windows | `%LOCALAPPDATA%\use-or-lose` |

### Files in the data directory

| File | Purpose |
| --- | --- |
| `config.json` | User defaults, holiday policy and category rules (see the JSON definitions) |
| `leave_years/<year>.json` | One ledger per federal leave year |
| `holiday_cache/federal_holidays_<year>.json` | The downloaded federal holiday calendar |
| `backups/` | A backup of each ledger written before every modification |
| `reports/` | Your exported month reports and PDFs |
| `.useorlose.lock` | The local datastore lock file; do not delete it |

## Android (in development)

The app keeps the same canonical files (`config.json`, `leave_years/*.json`,
`holiday_cache/*.json`) in app-private no-backup storage under `…/useorlose/`,
managed by a generation store: `generations/<tree-digest>/` holds complete
immutable snapshots, `active.json` points at the current one, and `candidates/`
stages writes before they become active. See the Android development page.
