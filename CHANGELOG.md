# Changelog

Versions follow the listing in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.moknah)
(`io.moknah/moknah`). The server is hosted, so there is nothing to upgrade on
your side: every client gets the current server.

## Unreleased — 2026-12-18

- Agent skills: one per service (text to speech, API, speech to text,
  WordPress plugin, voice cloning, voice changer, translation, PDF to Word,
  dubbing) next to the five Audio Studio skills. The entry skill is renamed
  `moknah` -> `moknah-guide`. All of them are published at
  `https://moknah.io/.well-known/agent-skills/index.json` and as MCP
  resources.
- Discovery: MCP Server Card at `https://moknah.io/mcp/server-card`,
  `/.well-known/ai-catalog.json`, `/.well-known/ard.json` and
  `/.well-known/api-catalog`.

## 1.0.1 — 2026-12-13

- Directories and scanners can now read the tool, prompt and resource lists
  without signing in. Running a tool still requires sign-in.
- The registry listing links this repository.

## 1.0.0 — 2026-12-09

- First listing in the official MCP Registry.
- Server card at `https://moknah.io/.well-known/mcp.json`.
