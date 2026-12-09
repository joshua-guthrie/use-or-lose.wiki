# Build and release

## Development Setup

If you want to work on the source tree directly, create a virtual environment and install the project in editable mode:

Linux / macOS:

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -e ".[dev]"
```

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
```

See [Development](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/DEVELOPMENT.md) for the standard quality, test, and
package commands, and [Architecture](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/ARCHITECTURE.md) for a map of the
source tree and dependency boundaries.

## Developer packaging

The commands below build from source for development and packaging.
They are separate from the prebuilt end-user installers
(see [Installation](Admin-Manual-Installation)).

Use or Lose now uses two platform entry scripts only:

- `scripts/LinuxInstall.sh`
- `scripts/WindowsInstall.bat`

These scripts handle build, install, repair, rollback, activation, and uninstall flows.

Linux interactive installation:

```bash
git clone https://github.com/joshua-guthrie/use-or-lose.git
cd use-or-lose
chmod +x scripts/LinuxInstall.sh
./scripts/LinuxInstall.sh
```

Windows interactive installation:

```bat
git clone https://github.com/joshua-guthrie/use-or-lose.git
cd use-or-lose
scripts\WindowsInstall.bat
```

After the Windows build completes, answer `y` to install the contents of
`dist\use-or-lose-Windows` in `C:\Program Files\UseOrLose` and create Use or Lose
Calendar shortcuts on the public Desktop and all-users Start Menu. Windows
will display its normal administrator approval prompt if the terminal is not
already elevated. Answering `n` leaves the completed bundle in `dist` without
changing the installed copy.

Automated and unattended installation:

```bash
./scripts/LinuxInstall.sh --unattended
```

```bat
scripts\WindowsInstall.bat --unattended
```

Build-only mode (no system install):

```bash
./scripts/LinuxInstall.sh --unattended --build-only --verbose
```

```bat
scripts\WindowsInstall.bat --unattended --build-only --verbose
```

Installed command names:

The installer creates command launchers using the exact names from `project.scripts`.
On Linux these wrappers are installed in `/usr/local/bin`.
On Windows these launchers are in the packaged output and keep the same names with `.exe`.

- `use-or-lose`
- `use-or-lose-mcp`
- `UseOrLoseCalendar`
- `UseOrLoseAnalytics`
- `AnnualLeaveChartForTheYear`
- `SickLeaveChartForTheYear`
- `CreditHoursChartForTheYear`
- `CompTimeChartForTheYear`
- `TravelCompChartForTheYear`
- `TimeOffAwardChartForTheYear`
- `AnnualLeaveYearlyComparison`
- `SickLeaveYearlyComparison`
- `CreditHoursYearlyComparison`
- `CompTimeYearlyComparison`
- `TravelCompYearlyComparison`
- `TimeOffAwardYearlyComparison`
- `OvertimeYearlyComparison`
- `UseOrLoseMonthReportGraphic`

Important: command names are case-sensitive on Linux. For example, `use-or-lose` and `UseOrLoseCalendar` are different commands.

## Continuous integration

Use or Lose runs automated checks on every change before it can be merged. The checks run in GitHub Actions — a GitHub service that executes the test and build jobs defined in the repository — and the job definitions live in the [`.github/workflows`](https://github.com/joshua-guthrie/use-or-lose/tree/master/.github/workflows) folder.

- **Every push.** When anyone uploads a change to `master` or to an `issue/*` branch, GitHub runs the desktop checks (formatting, linting, typing, and package build, plus the test suites on Ubuntu Linux and Windows) and the Android build checks (build, unit tests, and lint).
- **Pull requests.** When someone opens a pull request — a request to merge a branch into `master` — that also touches Android code, GitHub additionally runs the Android instrumented (on-device) test suite on a GitHub-hosted emulator. This run is software-emulated and therefore slow, and it is deliberately **not** a required check, so it can never block a merge. The release-gate device acceptance still runs on the owner's phone. The workflow file is named `android-connected.yml`.
- **Merge and release rules.** A change merges only after the owner's approving review and after the required *status checks* all pass. Status checks are the individual test and build results GitHub lists on a pull request; every required one must be green. Releases are started by the owner only — never automatically on a push.

The contributor workflow — issue, branch, pull request, and review — lives on the [How to contribute](Contributing) page.
