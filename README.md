# Excellent MCP Safety

Check an MCP server or an agent skill before you add it. This plugin adds:

- **The Excellent MCP Safety server**: Excellent's research on MCP servers, from their own repositories and vendor docs. What each can read, write and delete, how it signs in, its risks, and the permission rules that limit it. It also has automated records for the agent skills listed on skills.sh. Free, read-only, no account.
- **The vet-mcp-server skill**: Claude checks a server when you're about to add one, or reviews the servers you already use, and drafts the permission rules.

## Tools

| Tool | What it does |
| --- | --- |
| `search_mcp_servers` | Find servers by name, keyword or category. |
| `get_mcp_server_safety` | The full record for one server, with the rules that limit it. |
| `review_mcp_config` | Check every server in a pasted list. |
| `list_mcp_categories` | Browse the categories. |
| `get_skill_safety` | The automated record for one skill on skills.sh, by name, owner/repo/skill, repository or skills.sh link. |
| `search_skills` | Find skills by name, owner, grade or capability. |

Every tool only reads published records. The server stores nothing you send. A skill's grade says what its files ask an agent to do, not what its author meant, and it can be wrong.

## License

MIT
