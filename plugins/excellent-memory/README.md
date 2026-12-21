# Excellent Memory

Search what your agents did and said in past sessions. Memory is a feature of Excellent. This plugin adds:

- **The Excellent Memory server**: Connects Claude Code to Excellent's local memory engine on your computer. Searches your past agent sessions by words, with a citation for every match. Free, local, no account, and no AI model used for indexing.
- **The search-past-sessions skill**: Claude searches past sessions first for prior decisions, why something changed, what failed before, and what a teammate did, checks the newest session for values that change, reads around the best match, and cites the session.

## Requirements

This plugin connects to Excellent's local engine and session index on your computer (Apple silicon Mac or Linux). It does not install the engine by itself. Before using the plugin, install the Excellent Mac app or set up Excellent's standalone Recall installer as described in the plugin documentation.

## Tools

| Tool | What it does |
| --- | --- |
| `recall_context` | Gather dated, cited passages from past sessions for one question. |
| `recall_search` | Find past session turns by words, with a citation for each match. |
| `recall_read` | Open a session around a citation to read the surrounding turns. |
| `recall_grep` | Find exact text or a pattern in past sessions. |
| `recall_sessions` | List past sessions, optionally filtered by query or date. |
| `recall_state` | Pick up where a project left off: open to-dos, recent test runs, changed files, and branch state. |
| `recall_team_status` | Check whether team memory is available for the current project. |

The search tools listed above are read-only and read the local index on your computer. Newer versions of the Excellent engine may also provide additional tools for indexing project reference material or coordinating between local agents. Excellent removes recognized keys and tokens before storing text in the index. What Claude reads from the tools is sent to Claude's model like anything else in your conversation.

## License

MIT
