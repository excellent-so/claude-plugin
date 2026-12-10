# Excellent MCP Safety for Claude

Check an MCP server before you connect it. This plugin adds:

- **The Excellent MCP server** (`https://www.excellent.so/api/mcp`): Excellent's research on MCP servers, from their own repositories and vendor docs. What each can read, write and delete, how it signs in, its risks, and the Claude Code and Codex settings that limit it. Free, read-only, no account.
- **The `vet-mcp-server` skill**: Claude checks a server when you're about to add one, or reviews every server in your config, and drafts the permission rules.

## Install

In Claude Code:

```text
/plugin marketplace add excellent-so/claude-plugin
/plugin install excellent-mcp-safety@excellent-software
```

Or add only the server:

```bash
claude mcp add --transport http excellent-mcp-safety https://www.excellent.so/api/mcp
```

## Tools

| Tool | What it does |
| --- | --- |
| `search_mcp_servers` | Find servers by name, keyword or category. |
| `get_mcp_server_safety` | The full record for one server, with Claude Code rules and Codex config. |
| `review_mcp_config` | Check every server in a pasted config. |
| `list_mcp_categories` | Browse the categories. |

Every tool only reads published records. The server stores nothing you send. Docs: https://www.excellent.so/docs/mcp-connector · Privacy: https://www.excellent.so/privacy#mcp-connector · Support: help@excellent.so

## License

MIT
