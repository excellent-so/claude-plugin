# Excellent MCP Safety

Check an MCP server before you connect it. This plugin adds:

- **The Excellent MCP Safety server**: Excellent's research on MCP servers, from their own repositories and vendor docs. What each can read, write and delete, how it signs in, its risks, and the permission rules that limit it. Free, read-only, no account.
- **The vet-mcp-server skill**: Claude checks a server when you're about to add one, or reviews the servers you already use, and drafts the permission rules.

## Tools

| Tool | What it does |
| --- | --- |
| `search_mcp_servers` | Find servers by name, keyword or category. |
| `get_mcp_server_safety` | The full record for one server, with the rules that limit it. |
| `review_mcp_config` | Check every server in a pasted list. |
| `list_mcp_categories` | Browse the categories. |

Every tool only reads published records. The server stores nothing you send.

## License

MIT
