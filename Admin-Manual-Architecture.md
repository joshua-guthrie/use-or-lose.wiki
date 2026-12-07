# Architecture

One accounting engine, three kinds of consumers.

```mermaid
flowchart LR
    Core[Shared accounting core<br/>src/useorlose — pure Python, no compiled deps]
    CLI[CLI: use-or-lose<br/>typer shell + console output + datastore lock]
    Calendar[Calendar GUI] --> CLI
    Analytics[Analytics GUI] --> CLI
    CLI --> Core
    Android[Android app<br/>Kotlin + Compose] --> Adapter[Typed Kotlin adapters<br/>Chaquopy in-process Python] --> Core
```

- **The core** owns every accounting rule: transaction eligibility, accrual,
  pay-period boundaries, category policy, lots, expiration, carryover,
  parental windows and reconciliation. It is pure standard-library Python and
  runs identically on Linux, Windows and Android.
- **The CLI** is an adapter over the core: it parses options, resolves the
  datastore, holds the write lock, and prints text or JSON. The desktop GUIs
  invoke the CLI executable for reads and writes — one canonical engine per
  platform, and the GUIs stay thin.
- **The Android app** imports the same core modules in-process through
  Chaquopy. Kotlin owns the UI, navigation, the app-private generation store
  and the publish contract; the Python side computes. The read facade
  (`read_api`) is read-only; writes go through the shared `editing.py` and
  creation/carryover builders, with the store publisher as the single writer.
- **Persistence** — desktop: the plain JSON files under the data directory.
  Android: the same canonical files inside an immutable generation store with
  an `active.json` pointer, staging candidates before activation.

Compatibility policy: the CLI's commands, arguments, output and error contracts
are the frozen baseline; the desktop test suite is the gate that proves no
behavior change.

The core's own classes — the models, the accounting engine, the storage
helpers, and the MCP server's public types — are documented class by class in
the [Class reference](Admin-Manual-Class-Reference).
