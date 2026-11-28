# Calendar GUI

## GUI Application: Use or Lose Calendar

Use or Lose Calendar is a cross-platform PySide6 desktop GUI for the `use-or-lose` backend. It displays the current month, calendar day values, pay days, pay-period endings, pay-period summaries, and as-of-today balances using `use-or-lose month --json`.

The GUI does not read or edit leave JSON files directly. Reads and writes go through the selected `use-or-lose` executable. Day edits call `use-or-lose set-day --authoritative --json`, then the month is reloaded from the backend.

Calendar uses the stored start and end dates to find the ledger for a day. When Today or a selected future action needs a missing ledger, Calendar offers setup and resumes the original action after confirmed creation. The setup suggests the adjacent predecessor when carryover is available. Browsing a month performs a read. CLI callers create years explicitly with `use-or-lose init` or `use-or-lose rollover`. The desktop **Import Use or Lose Data** dialog previews Merge or Replace and explains blocking conflicts before offering a separate Replace review.

In packaged builds, the GUI looks for `use-or-lose` in the sibling `use-or-lose` application directory inside the same platform tree, or in any explicit backend path you configure.
On Windows, select the installed `use-or-lose.exe` as a custom backend. Batch (`.bat`/`.cmd`) backends are rejected because Windows can interpret their arguments through a shell. Linux executable scripts remain supported.

Screenshots:

![Use or Lose Calendar main window](examples/useorlose-calendar-main-screen.png)

![Use or Lose Calendar day editor](examples/useorlose-calendar-edit-leave.png)

![Use or Lose Calendar preferences](examples/useorlose-calendar-preferences.png)

![Use or Lose Calendar force balance dialog](examples/useorlose-calendar-force-balance.png)

![Use or Lose Calendar expiring leave dialog](examples/useorlose-calendar-expiring-leave.png)

![Use or Lose Calendar transactions dialog](examples/useorlose-calendar-transactions.png)

Current GUI features:

- Month navigation with Previous, Next, and Today
- Calendar grid based on the month report graphic layout
- Separate Type/Earned/Used/Balance tables for pay periods touching the displayed month
- As-of-today balance table
- Authoritative day editing with explicit Use/Earn controls and positive hour entry
- Analysis > Leave Charts launches the annual, sick, credit hours, comp time, travel comp, and time-off award chart companion apps in their own windows
- Analysis > Yearly Leave Comparison launches the annual, sick, credit hours, comp time, travel comp, time-off award, and overtime yearly comparison chart companion apps in their own windows
- Tools > Import From External App > FRC-E WMS HTTP Leave Report imports the WMS HTML report and asks before replacing matching leave transactions
- Leave chart windows include Save PNG, Save PDF, and Print actions
- Preferences for backend path, optional data directory, display toggles, font size, PDF folder, and automatic update checks
- Help and About dialogs
- Print preview, printer output, and PDF export now use the same landscape month-report graphic layout as `UseOrLoseMonthReportGraphic`
- Zero values suppressed in day cells, tables, and reports

Run from source:

```bash
pip install -e ".[gui]"
UseOrLoseCalendar
```

Consolidated build/install entry points:

```bash
./scripts/LinuxInstall.sh
```

```bat
scripts\WindowsInstall.bat
```

Build-only mode (useful for CI or local packaging validation):

```bash
./scripts/LinuxInstall.sh --unattended --build-only --verbose
./dist/use-or-lose-Ubuntu/UseOrLoseCalendar
```

```bat
scripts\WindowsInstall.bat --unattended --build-only --verbose
dist\use-or-lose-Windows\UseOrLoseCalendar.exe
```

The consolidated scripts build one suite per platform under `dist/`. All 17
application executables are at the suite root and use one shared `_internal`
runtime directory. Python, Qt, Pillow, and the other packaged dependencies are
therefore stored once instead of being duplicated in every companion app. The
GUI uses the sibling `use-or-lose` executable as its backend.
Use `--offline` with the Linux build-only command when all dependencies are
already installed in the build virtual environment.

Completed builds are published through a staging directory. On Windows, the
previous bundle is moved aside before the new bundle is activated, so a mapped
or antivirus-scanned `.pyd` in the previous build does not cause the completed
build to fail during recursive deletion. Cleanup is retried; if Windows still
holds an old file, the installer reports the uniquely named previous directory
as a warning and removes it on a later build after the lock is released.

Fast build-script validation without dependency installation or PyInstaller compilation:

```bash
./scripts/LinuxInstall.sh --unattended --smoke-test
python scripts/lib/common/installer_engine.py --platform windows --unattended --smoke-test
```

The smoke test parses every project entry point and packaging-manifest entry,
checks referenced modules and assets, writes each generated bootstrap, and
constructs the shared platform-specific PyInstaller command. The test suite executes
both platform configurations. A full build still remains the final packaging
validation before publishing an installer.

### Building packages locally

The authoritative version and application list come from `pyproject.toml`.
Inspect them and validate version conversion with:

```bash
python installer/package.py version
python installer/package.py numeric-version
```

Build and package Linux:

```bash
./scripts/LinuxInstall.sh --unattended --build-only --verbose
python installer/package.py validate-bundle --platform linux --bundle-dir dist/use-or-lose-Ubuntu
python installer/package.py linux-archive \
  --bundle-dir dist/use-or-lose-Ubuntu \
  --output-dir artifacts \
  --version "$(python installer/package.py version)"
shellcheck installer/linux/install.sh
```

Build Windows applications from `cmd.exe`:

```bat
scripts\WindowsInstall.bat --unattended --build-only --verbose
python installer\package.py validate-bundle --platform windows --bundle-dir dist\use-or-lose-Windows
```

After installing NSIS, compile the Windows installer from `cmd.exe`:

```bat
for /f %V in ('python installer\package.py version') do set VERSION=%V
for /f %V in ('python installer\package.py numeric-version') do set NUMERIC_VERSION=%V
mkdir artifacts
makensis /DVERSION=%VERSION% /DNUMERIC_VERSION=%NUMERIC_VERSION% /DSOURCE_DIR=%CD%\dist\use-or-lose-Windows /DOUTPUT_DIR=%CD%\artifacts installer\windows\Use or Lose.nsi
python installer\package.py checksum artifacts\UseOrLose-Setup-%VERSION%-Windows-x64.exe
```

Package validation fails if any command declared in `project.scripts`, its
PyInstaller executable, or its embedded support directory is absent.

### Build artifacts and releases

The Distribution workflow builds both platform packages only when manually
dispatched. A dispatch with a `release_version` builds and validates the desktop
packages; with `make_release` set it also publishes the tagged GitHub release
with the Windows installer/checksum, Linux archive/checksum, and `install.sh`.
No Android artifacts are published. Releases are created only when explicitly
requested, and installer binaries never enter the repository — only the tiny
`installers/BUILD.txt` build pointer is version controlled.

