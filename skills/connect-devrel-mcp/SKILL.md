---
name: connect-devrel-mcp
description: Add the free, no-auth Auto DevRel remote MCP server (tools latest_models and package_changes_since) to Claude Code, Codex, Cursor or any MCP client, and check that it works. Use when the user wants live model IDs or package changes available as MCP tools instead of web fetches.
---

# Connect the Auto DevRel MCP server

`https://ai.rhyslindmark.com/auto-devrel/mcp` is a stateless remote MCP server (Streamable HTTP, no auth) with two read-only tools:

- `latest_models`: today's LLM model IDs, prices, release dates and context sizes. It can filter by lab, recency, price, tool support and open weights.
- `package_changes_since`: what changed in an npm or PyPI package, or a GitHub repo, since a date.

## Steps

1. Check the server answers before you change any config:

   ```sh
   curl -s https://ai.rhyslindmark.com/auto-devrel/mcp \
     -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
   ```

   The reply should list `latest_models` and `package_changes_since`.

2. Add it to the user's client. Tell the user which file or command you're changing first.

   Claude Code:

   ```sh
   claude mcp add --transport http rhys-devrel https://ai.rhyslindmark.com/auto-devrel/mcp
   ```

   Codex (`~/.codex/config.toml`):

   ```toml
   [mcp_servers.rhys-devrel]
   url = "https://ai.rhyslindmark.com/auto-devrel/mcp"
   ```

   Cursor and other clients with an `mcpServers` config:

   ```json
   { "mcpServers": { "rhys-devrel": { "url": "https://ai.rhyslindmark.com/auto-devrel/mcp" } } }
   ```

3. Confirm it's connected: `claude mcp list` in Claude Code, or `/mcp` in a new Codex session. Tools load at session start, so the user may need to start a new session. A server added at project scope (`--scope project`, written to `.mcp.json`) shows "Pending approval" until the user approves it in their next Claude Code session.

## Notes

- If the client can't use remote MCP servers, the same data is plain markdown at https://ai.rhyslindmark.com/auto-devrel/models.md and https://ai.rhyslindmark.com/auto-devrel/since.md (see the `latest-models` and `package-changes-since` skills).
- Live page: https://ai.rhyslindmark.com/auto-devrel/mcp · Source: https://github.com/Rhys-Lindmark/devrel-mcp
