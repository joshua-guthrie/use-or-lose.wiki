# Backups and interchange

- **Export:** `use-or-lose export-data --output backup.json` writes one portable
  archive with the config, every leave year and the holiday cache.
- **Import:** `use-or-lose import-data --input backup.json` restores into a
  datastore; `--merge` combines, and the command previews conflicts before
  writing. See the [CLI command reference](Admin-Manual-CLI-Command-Reference)
  for every option.
- **WMS clocking reports:** `use-or-lose import-wms-http` maps the FRC-E WMS
  HTTP Leave Report HTML into ledger entries.

The archive members and the schema are defined in the
[Admin manual — JSON file definitions](Admin-Manual-JSON-File-Definitions).
