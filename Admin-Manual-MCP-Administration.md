# MCP administration

## AI assistants and automation through MCP

Both installers include **`use-or-lose-mcp`**, a local Model Context Protocol
server. It is a general-purpose interface to the full CLI for authorized
autonomous agents, assistants, and IDEs. Agents can discover every Use or Lose CLI
command, inspect balances and reports, modify/delete records, import/export
backups, apply rollover, and select alternate datastores. The tools and
their typed arguments are generated from the CLI, so they follow CLI upgrades.
All calculations and file updates still run through `use-or-lose`.

Configure your MCP client to launch `use-or-lose-mcp` over **stdio**. On Windows
the executable is `C:\Program Files\UseOrLose\use-or-lose-mcp.exe`; on Linux use
`/usr/local/bin/use-or-lose-mcp`. The client starts and stops it on demand. There is
no background service, network listener, separate Python installation, or
OpenClaw dependency.

**Launching without a policy selects `full_access`: the full CLI authority of
your OS user, including destructive operations, file access, and supported
network calls. No MCP approvals or separate permission switches are required.**
For example, a Linux client using `mcpServers` can connect with:

```json
{
  "mcpServers": {
    "use-or-lose-mcp": {"command": "/usr/local/bin/use-or-lose-mcp", "args": []}
  }
}
```

The ordinary CLI datastore default applies. Backups are available CLI/MCP
operations and remain the user's or agent's responsibility. For less authority,
use an optional local policy such as `{"mode":"read_only"}` and launch with
`["--config", "/absolute/path/policy.json"]`. Existing restricted `read_only`,
`unattended`, and `confirm_writes` policies retain their meanings, including
read-only computations without maintenance writes. Existing policy files without `mode`
remain read-only; users who relied on the old policy-free read-only default
must now configure it explicitly. MCP policy is not an OS sandbox.

See **[MCP setup and integration](https://github.com/joshua-guthrie/use-or-lose/blob/master/docs/MCP.md)** for complete Windows/Linux
configuration examples, standard SDK and Inspector clients, permissions,
concurrent access, troubleshooting, and developer integration.

For the supported **user** setup walkthrough, the plain-language access choices,
the launch reference, the tool catalog, and the operator tasks, link users to
the **[MCP Operator Manual](Operator-Manual-MCP)** — it is the operator-facing
counterpart of this administrator page.
