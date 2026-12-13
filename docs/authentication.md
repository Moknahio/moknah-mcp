# Sign-in and authorization

| | |
| --- | --- |
| Server | `https://moknah.io/mcp` |
| Transport | Streamable HTTP, stateless, JSON responses |
| Authorization | OAuth 2.1, authorization code with PKCE (`S256`) |
| Client registration | Dynamic (`POST /oauth/register`), no manual setup |
| Acts as | The Moknah user who signed in |

## How a client connects

1. The client calls `https://moknah.io/mcp` without a token and gets `401` with
   a `WWW-Authenticate` header pointing to the protected resource metadata.
2. It reads `/.well-known/oauth-protected-resource`, then
   `/.well-known/oauth-authorization-server`.
3. It registers itself, opens the Moknah sign-in and consent page in your
   browser, and exchanges the code for a token at `POST /oauth/token`.
4. Every later request carries `Authorization: Bearer <token>`.

Most clients do all of this for you: you only sign in.

Access tokens are opaque (no JWKS). An MCP token is not an API key: REST API
keys (`mk_...`) are not accepted by the MCP server, and MCP tokens do not work on
the REST API.

## Without a token

The server answers the MCP handshake and the lists of tools, prompts and
resources without a token, so MCP directories can describe it. Calling a tool,
reading a resource or getting a prompt always needs sign-in.

## Bearer tokens for integrations

Integrations that cannot run a browser sign-in can use a fixed bearer token.
These are issued by Moknah for a specific account on request to
support@moknah.io. Pass one through `mcp-remote`:

```json
{
  "mcpServers": {
    "moknah": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://moknah.io/mcp", "--header", "Authorization: Bearer YOUR_MCP_TOKEN"]
    }
  }
}
```

## Scopes

A token can be limited to groups of tools. A token with no scopes (the default
after an OAuth sign-in) can call every tool.

| Scope | Tools |
| --- | --- |
| `projects` | List, read, create and delete Audio Studio projects |
| `authoring` | Chapters, lines, voice settings, AI review |
| `voices` | List voices and play samples |
| `generation` | Text to speech, rendering, jobs, audio and exports |
| `cost` | Estimates and balance |
| `docs` | Documentation, pricing and limits |
| `feedback`, `issues` | Sending feedback and reporting problems |

A scope can also be a single tool name, for example `text_to_speech`.

## Activity and disconnecting

Every tool call your assistant makes is listed in the Moknah dashboard under
**AI Assistant → Activity**. To disconnect an assistant, remove Moknah from
the client. To have a token revoked on our side, email support@moknah.io.
