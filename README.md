<p align="center">
  <img src="https://moknah.io/static/assets/img/favicon/android-chrome-512x512.png" width="96" alt="Moknah logo">
</p>

<h1 align="center">Moknah MCP Server</h1>

<p align="center">
  Text to speech, audiobooks and AI voices in 130+ languages, run from your AI assistant.<br>
  Works with Claude, ChatGPT, Cursor, VS Code and any MCP client.
</p>

<p align="center">
  <a href="https://moknah.io/en/ai-mcp-server/">Website</a> ·
  <a href="https://moknah.io/docs/md/mcp/overview.md">Developer docs</a> ·
  <a href="https://moknah.io/docs/md/mcp/tools.md">All tools</a> ·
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
- **"How much will this cost?"** Every tool that spends credits shows an estimate first and only runs after you agree.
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

Step-by-step screens for each assistant are in the Moknah dashboard under **AI Assistant**.

## Tools

| Group | What it does | Spends credits |
| --- | --- | --- |
| Text to speech | Speak a text with any voice, play the result | Yes, after confirmation |
| Voices | List voices, play samples | No |
| Audio Studio projects | Create, read and delete projects; import documents | No |
| Authoring | Chapters, lines, voice settings, review status | No |
| Generation | Render lines and chapters, jobs, exports (MP3, WAV, subtitles) | Yes, after confirmation |
| Cost | Estimates and credit balance | No |
| Documentation | Search and read Moknah docs, pricing and limits | No |

Full list with parameters: [MCP tools](https://moknah.io/docs/md/mcp/tools.md).
Text to speech, voices, cost and documentation work on every plan. Audio Studio tools need a plan that includes Audio Studio. See [pricing](https://moknah.io/en/pricing/).

## Safety and control

- The assistant acts only as the user who signed in, on that user's own content.
- Tools that spend credits return an estimate first and need explicit confirmation.
- Delete tools need an explicit confirmation argument.
- Every call is logged and visible to the user in the Moknah dashboard.
- Security details: [Trust Center](https://moknah.io/en/trust/) · [Privacy](https://moknah.io/en/privacy/).

## Also from Moknah

- [REST and WebSocket API](https://moknah.io/docs/md/api/overview.md) for text to speech and speech to text.
- [WordPress plugin](https://moknah.io/docs/md/products/article-studio.md) that adds spoken audio to your articles.
- [llms.txt](https://moknah.io/llms.txt) with the full documentation index for AI agents.

## Support

Questions or problems: support@moknah.io or [open an issue](../../issues) in this repository.

This repository holds documentation only. The server is operated by Moknah at `https://moknah.io/mcp`.
