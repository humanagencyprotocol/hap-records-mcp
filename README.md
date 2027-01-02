# HAP Records MCP Server

A store of structured records for AI agents, built as an [MCP](https://modelcontextprotocol.io) server and gated through the [Human Agency Protocol](https://humanagencyprotocol.org).

> **@humanagencyp/records-mcp** — on npm

## Tools

| Tool | What it does |
|---|---|
| `search_records` | Search records |
| `list_records` | List records |
| `get_record` | Read one record |
| `create_record` | Create a record |
| `update_record` | Change a record |
| `archive_record` | Archive a record |
| `delete_record` | Delete a record |
| `export_records` | Export records |

## Quick Start

With Suveren's gateway: Records is a built-in connector. Open **Connectors** in the gateway and turn on **Records**.

Standalone, Node.js 22 or newer:

```bash
npx @humanagencyp/records-mcp
```

The server speaks MCP over stdio.

## Where the data is

By default a SQLite file `records.db` in the folder named by `HAP_DATA_DIR` (without it: `~/.hap`). Suveren's gateway sets `HAP_DATA_DIR` when it starts the connector. `DATABASE_URL` set to a `postgres://` address uses Postgres instead.

## HAP Profile

Suveren's gateway gates this server through the `records` profile. The gateway fills the tool argument `ticket_id` (called `receipt_id` before 1.1.0, see the [changelog](CHANGELOG.md)).

## License

MIT

See [humanagencyprotocol.org](https://humanagencyprotocol.org) for the protocol specification.
