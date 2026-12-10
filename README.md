# Records MCP Server

A personal knowledge store for AI agents — notes, decisions, research, bookmarks and
references — built as an [MCP](https://modelcontextprotocol.io) server and gated through the
[Human Agency Protocol](https://humanagencyprotocol.org).

> **@humanagencyp/records-mcp** — on npm

## Tools

| Tool | Kind | Description |
|---|---|---|
| `search_records` | read | Full-text search across all records, ranked by relevance; filter by type and tags |
| `get_record` | read | Get a single record by ID |
| `list_records` | read | List records, filter by type; paginated |
| `export_records` | read | Export all records as JSON |
| `create_record` | write | Create a record (`type`, `title`, optional content and tags) |
| `update_record` | write | Change a record; only records created within the last 24 hours |
| `delete_record` | delete | Permanently delete a record; only records created within the last 24 hours |
| `archive_record` | archive | Archive a record; it stays readable |

Record types: `note`, `decision`, `research`, `bookmark`, `reference`.

`create_record` and `update_record` declare `ticket_id` in their schema; the gateway fills
it, agents do not set it. (Before 1.1.0 the argument was named `receipt_id`; see
[CHANGELOG](CHANGELOG.md).)

## Usage

```bash
npx @humanagencyp/records-mcp
```

Starts the MCP server over stdio.

### With Suveren's gateway

Records is a built-in connector. Go to **Connectors** in the gateway UI and activate
**Records**. The gateway pins this package by exact version in its connector manifest and
starts it for you. The gateway does not offer `update_record` and `export_records` to the
agent.

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | No | A `postgres://` or `postgresql://` URL uses Postgres (needs the optional `pg` peer dependency). Any other non-empty value is used as the SQLite file path |
| `HAP_DATA_DIR` | No | Directory for the SQLite file `records.db`; default `~/.hap`. The gateway sets it |

With SQLite, a copy `records.backup.db` is written at start when the last one is older than
a day.

## HAP Profile

This server is gated through the `records` profile (newest:
`github.com/humanagencyprotocol/hap-profiles/records@0.6`):

- **Action types** — `write`, `delete`, `archive`
- **Bounds** — `read_access` (unlimited / none), `write_daily_max`, `delete_access`
  (allowed / none), `archive_access` (allowed / none)
- **Scope** — none

## License

MIT (the `license` field in `package.json`).

See [humanagencyprotocol.org](https://humanagencyprotocol.org) for the full protocol specification.
