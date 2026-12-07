# Project organization

The repository root holds the shared accounting core, the desktop applications,
the packaging machinery and the Android project.

| Path | Contents |
| --- | --- |
| `src/useorlose/` | **The shared accounting core** — pure standard-library Python (no pydantic or compiled dependencies). Ledgers, accruals, expirations, carryover, pay periods, storage helpers, the pure models (`pure_models.py`, `transaction_model.py`), the shared day-editing operations (`editing.py`), and `commands/` (the CLI adapter layer) |
| `src/useorlose_gui/` | The Calendar GUI (PySide6) |
| `src/useorlose_analytics/` | The Analytics GUI |
| `src/useorlose_month_report_graphic/` | The month-report renderer shared by Calendar's PDF export |
| `src/<category>_chart/` and `src/yearly_leave_comparison_chart/` | The companion chart generators |
| `installer/` | The Linux bootstrap (`installer/linux/install.sh`), the Windows installer script (`installer/windows/UseOrLose.nsi`) and `package.py` (artifact validation) |
| `scripts/lib/common/` | The build engine, dependency inventory, runtime smoke tests, MCP smoke client |
| `android/` | The Android Gradle project, the phone specification, implementation briefs, QA reports, fixtures and evidence |
| `tests/` | The desktop behavioral suite — the compatibility gate (~1,300 tests) |
| `docs/` | Architecture, MCP and parental-leave references |
| `.github/workflows/` | `ci.yml` (tests on Linux and Windows) and `distribution.yml` (on-demand desktop builds/releases) |

## Key principles

- The accounting core is the single point of truth: the CLI, both desktop GUIs
  and the Android app all execute the same `src/useorlose/` code.
- The CLI is a thin shell over the core (`typer` options, console output,
  datastore locking); no accounting decisions live in the command layer.
- The Android bridge imports the same core in-process (Chaquopy); its modules
  are request/response adapters only.
- Behavior changes are gated by the unmodified desktop test suite.

See the [Architecture](Admin-Manual-Architecture) page for the data flow. The
classes that make up the accounting core are documented individually in the
[Class reference](Admin-Manual-Class-Reference).
