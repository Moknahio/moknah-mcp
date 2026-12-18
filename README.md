<p align="center">
  <img src="https://moknah.io/static/assets/img/favicon/android-chrome-512x512.png" width="96" alt="Moknah logo">
</p>

<h1 align="center">Moknah MCP Server</h1>

<p align="center">
  Text to speech, audiobooks and AI voices in 130+ languages, run from your AI assistant.<br>
  Works with Claude, ChatGPT, Cursor, VS Code and any MCP client.
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=io.moknah"><img src="https://img.shields.io/badge/MCP%20Registry-io.moknah%2Fmoknah-5b4bdb" alt="MCP Registry"></a>
  <img src="https://img.shields.io/badge/transport-Streamable%20HTTP-0a7ea4" alt="Streamable HTTP">
  <img src="https://img.shields.io/badge/auth-OAuth%202.1-2ea44f" alt="OAuth 2.1">
  <img src="https://img.shields.io/badge/tools-55-555" alt="55 tools">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://mcptry.com/servers/io.moknah/moknah"><img src="https://mcptry.com/badge/io.moknah/moknah" alt="mcptry status and score"></a>
  <a href="https://mcpbeat.com/mcp-servers/moknah/moknah/"><img src="https://mcpbeat.com/badge/moknah/moknah.svg?style=badge&metric=uptime" alt="mcpbeat uptime"></a>
  <a href="https://glimind.com/server/mcp-registry%2Fio.moknah%2Fmoknah?ref=badge"><img src="https://glimind.com/badge/mcp-registry%2Fio.moknah%2Fmoknah.svg" alt="Glimind MCP server status"></a></p>

<p align="center">
  <a href="https://moknah.io/en/ai-mcp-server/">Website</a> ·
  <a href="https://moknah.io/docs/md/mcp/overview.md">Developer docs</a> ·
  <a href="docs/tools.md">All tools</a> ·
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=io.moknah">Official MCP Registry</a>
</p>

---

Moknah is a hosted, remote MCP server. There is nothing to install or run: add the address
below to your AI assistant, sign in to your Moknah account, and ask for what you want.

| | |
| --- | --- |
| Server address | `https://moknah.io/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with PKCE and dynamic client registration. No API key to copy. |
| Registry name | `io.moknah/moknah` |
| Server card | [`/.well-known/mcp.json`](https://moknah.io/.well-known/mcp.json) |

## What you can ask for

- **"Read this paragraph aloud in a warm female voice."** Text to speech with a library voice or your own cloned voice, in 130+ languages, including natural Arabic.
- **"Turn this book into an audiobook."** Your assistant builds an Audio Studio project from a document, splits it into chapters and lines, picks voices, renders the audio and gives you the files.
- **"Which voices do you have for Spanish? Play me a sample."** Browse and preview voices.
- **"How much will this cost?"** Your assistant estimates the cost and checks your balance before it spends credits.
- **"How do I use the Moknah API?"** Built-in documentation tools answer questions about Moknah with current prices and limits.

## Connect

### Claude (claude.ai and Claude Desktop)

Settings → Connectors → **Add custom connector** → paste `https://moknah.io/mcp` → sign in to Moknah.

### ChatGPT

Settings → Apps & Connectors → enable developer mode → **Create** → paste `https://moknah.io/mcp` with OAuth → sign in to Moknah.

### Cursor, VS Code, Windsurf and other clients

Clients that support remote servers:

```json
{
  "mcpServers": {
    "moknah": {
      "url": "https://moknah.io/mcp"
    }
  }
}
```

Clients that only run local servers can use the `mcp-remote` bridge, which opens the Moknah sign-in in your browser:

```json
{
  "mcpServers": {
    "moknah": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://moknah.io/mcp"]
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http moknah https://moknah.io/mcp
```

Ready-made config files for Cursor, VS Code, Windsurf, Codex CLI and Gemini CLI are in
[`examples/`](examples/). Step-by-step screens for each assistant are in the Moknah
dashboard under **AI Assistant**.

## Tools

| Group | What it does | Spends credits |
| --- | --- | --- |
| Text to speech | Speak a text with any voice, play the result, transcribe audio | Yes |
| Voices | List voices, play samples | No |
| Audio Studio projects | Create, read and delete projects; import documents | No |
| Authoring | Chapters, lines, voice settings, review status | No |
| Generation | Render lines and chapters, jobs, exports (MP3, WAV, subtitles) | Yes |
| Cost | Estimates and credit balance | No |
| Documentation | Search and read Moknah docs, pricing and limits | No |

Every tool, what it costs and which plan it needs: [docs/tools.md](docs/tools.md).
Text to speech, voices, cost and documentation work on every plan. Audio Studio tools need a plan that includes Audio Studio. See [pricing](https://moknah.io/en/pricing/).

## Documentation

| | |
| --- | --- |
| [Tools](docs/tools.md) | All 55 tools, credits and plan for each |
| [Prompts and resources](docs/prompts-and-resources.md) | Ready-made prompts and the guides your assistant can read |
| [Sign-in and authorization](docs/authentication.md) | OAuth flow, scopes, bearer tokens for integrations |
| [Troubleshooting](docs/troubleshooting.md) | Error codes and what to do |
| [Agent skills](skills/) | 15 `SKILL.md` files: [moknah-guide](skills/moknah-guide/SKILL.md) to start, then one per service (text to speech, API, speech to text, WordPress plugin, voice cloning, voice changer, translation, PDF to Word, dubbing) and five for Audio Studio production. Also published at [moknah.io/.well-known/agent-skills/index.json](https://moknah.io/.well-known/agent-skills/index.json) |
| [Client examples](examples/) | Config files for each client |
| [Changelog](CHANGELOG.md) | Versions as published in the MCP Registry |

## Safety and control

- The assistant acts only as the user who signed in, on that user's own and team content. Administrator privileges never apply over MCP.
- Cost tools give an estimate before any work, and the larger actions (text to speech, AI review, one-call audiobooks) need explicit confirmation to spend. Work is refused if the balance is short.
- Delete tools need an explicit confirmation argument.
- Every call is logged and visible to the user in the Moknah dashboard.
- Report vulnerabilities privately: [SECURITY.md](SECURITY.md).
- Security details: [Trust Center](https://moknah.io/en/trust/) · [Privacy](https://moknah.io/en/privacy/).

## Also from Moknah

- [REST and WebSocket API](https://moknah.io/docs/md/api/overview.md) for text to speech and speech to text.
- [WordPress plugin](https://moknah.io/docs/md/products/article-studio.md) that adds spoken audio to your articles.
- [llms.txt](https://moknah.io/llms.txt) with the full documentation index for AI agents.

## Support

Questions or problems: support@moknah.io or [open an issue](../../issues) in this repository.

This repository holds documentation and examples, under the [MIT license](LICENSE). The server itself is
operated by Moknah at `https://moknah.io/mcp`; its code is not open source.
