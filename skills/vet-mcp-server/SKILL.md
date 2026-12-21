---
name: vet-mcp-server
description: Check an MCP server before it is added or allowed, and draft the permission rules that limit it. Use when someone is about to add an MCP server, asks whether an MCP server is safe, asks what an MCP server can read, write or delete, or wants to review the MCP servers they already use.
---

# Vet an MCP server

Use the Excellent MCP Safety server that comes with this plugin. Its tools only read Excellent's published research on MCP servers. **Call a tool before answering.** Don't answer from memory: the records say who publishes each server, how it signs in, and which tools can't be undone, with sources and the date they were checked.

## One server

1. Call `get_mcp_server_safety` with the name the person used: a product name such as "Stripe" or "Supabase", or the server's package name.
2. Tell the person, briefly:
   - who maintains it (official or community) and how it signs in;
   - which tools only read, which write, and which can't be undone (send, pay, deploy, delete);
   - its built-in limits, such as a read-only mode;
   - the two or three risks that matter most for what they want to do.
3. Offer the permission rules from the record: deny the tools they don't need, and ask before the rest of the risky ones. Show the rules and let the person decide whether to apply them.
4. Point to the record's page and its checked date, so they can read the sources.

If the server isn't researched yet, the tool says so and returns the closest matches and a short checklist. Check whether one of the matches is the server they meant. If none is, walk them through the checklist: who publishes it, what its tools do, and which tools write, send, pay, deploy or delete.

## Several servers

1. Ask the person to paste the list of MCP servers they use, with only each server's name, command and arguments, or address. Ask them to leave out anything secret.
2. Call `review_mcp_config` with what they pasted.
3. Summarize per server: the tools that can't be undone and the suggested deny and ask rules. List the servers with no record separately.

## Finding a server

Use `search_mcp_servers` with a product name or a need ("database with a read-only mode"), or `list_mcp_categories` to browse. Prefer official servers, and ones with a read-only mode, when the person only needs to read.
