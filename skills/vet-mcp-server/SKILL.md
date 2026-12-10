---
name: vet-mcp-server
description: Check an MCP server before it is added or allowed, and write the Claude Code permission rules that limit it. Use when someone is about to add an MCP server (claude mcp add, a new entry in .mcp.json or settings), asks whether an MCP server is safe, asks what an MCP server can read, write or delete, or wants to lock down the MCP servers in a config.
---

# Vet an MCP server

Use the `excellent-mcp-safety` MCP server from this plugin. Its tools only read Excellent's published research on MCP servers.

## One server

1. Call `get_mcp_server_safety` with the server's name (for example "Stripe" or "supabase").
2. Tell the person, briefly:
   - who maintains it (official or community) and how it signs in;
   - which tools write, and which can't be undone (send, pay, deploy, delete);
   - its built-in limits, such as a read-only mode;
   - the two or three risks that matter most for what they want to do.
3. Offer the `claude_code.settings_json` rules from the record: deny the tools they don't need, and set the rest of the risky ones to ask. Show the rules; change their settings only if they say so.
4. Give the record's `url` and its `checked_on` date, so they can read the sources.

If the tool finds no record, say so. Then vet it by hand: who publishes it, its tool list (`/mcp`), and deny or ask on any tool that writes, sends, pays, deploys or deletes.

## A whole config

1. Read the config (`.mcp.json`, `~/.claude.json`, Cursor or VS Code `mcp.json`, or Codex `config.toml`).
2. Remove values of env vars, headers and tokens before sending anything. Only server names, commands, args and URLs are needed.
3. Call `review_mcp_config` with the trimmed text.
4. Summarize per server: can't-be-undone tools and the suggested deny and ask rules. List the servers with no record separately.

## Finding a server

Use `search_mcp_servers` with a product name or a need ("database with a read-only mode"), or `list_mcp_categories` to browse. Prefer official servers, and ones with a read-only mode, when the person only needs to read.
