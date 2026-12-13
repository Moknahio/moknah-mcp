# Client configuration examples

Moknah is a hosted server at `https://moknah.io/mcp` (Streamable HTTP, OAuth).
Add it to your client, then sign in to your Moknah account in the browser window
the client opens. You never paste an API key.

| Client | Where it goes | Example |
| --- | --- | --- |
| Claude (claude.ai, Desktop, mobile) | Settings → Connectors → **Add custom connector** → `https://moknah.io/mcp` | — |
| ChatGPT | Settings → Apps & Connectors → developer mode → **Create** → `https://moknah.io/mcp`, OAuth | — |
| Claude Code | `claude mcp add --transport http moknah https://moknah.io/mcp`, then `/mcp` to sign in | — |
| Codex CLI | `~/.codex/config.toml`, then `codex mcp login moknah` | [codex.config.toml](codex.config.toml) |
| Cursor | `~/.cursor/mcp.json` or `.cursor/mcp.json` in a project | [cursor.mcp.json](cursor.mcp.json) |
| VS Code | `.vscode/mcp.json` in a workspace, or *MCP: Add Server* | [vscode.mcp.json](vscode.mcp.json) |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` | [windsurf.mcp_config.json](windsurf.mcp_config.json) |
| Gemini CLI | `~/.gemini/settings.json`, then `/mcp auth moknah` | [gemini-cli.settings.json](gemini-cli.settings.json) |
| Clients that only run local servers | Any `mcpServers` config, through the `mcp-remote` bridge | [mcp-remote.json](mcp-remote.json) |

Client settings screens change often. If a step above no longer matches your
client, its own MCP documentation has the current place to add a remote server.

## Try it without an assistant

The MCP Inspector lists Moknah's tools and lets you call them after signing in:

```bash
npx @modelcontextprotocol/inspector
```

Choose **Streamable HTTP**, enter `https://moknah.io/mcp`, and connect.
