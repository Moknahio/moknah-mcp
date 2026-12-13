# Security policy

Moknah's MCP server is operated by Moknah at `https://moknah.io/mcp`. This
repository holds documentation and client configuration examples only.

## Reporting a vulnerability

Please report security issues privately to **security@moknah.io**, not in a
public issue. You can encrypt your report with our PGP key:
<https://moknah.io/.well-known/pgp-key.txt>. Arabic and English are both fine.

Our disclosure policy and response process: <https://moknah.io/en/trust/#report>

## How the server protects your account

- Sign-in is OAuth 2.1 with PKCE. Moknah stores only a SHA-256 hash of each
  token, never the token itself.
- An assistant acts only as the user who signed in, on that user's and their
  team's content. Administrator privileges never apply over MCP.
- Every tool call is recorded and visible to you in the dashboard under
  **AI Assistant → Activity**.
- Without a token, the server only answers the MCP handshake and the lists of
  tools, prompts and resources, so directories can describe it. Nothing that
  reads account data or spends credits runs without sign-in.

More: [Trust Center](https://moknah.io/en/trust/) ·
[Security and privacy](https://moknah.io/docs/md/security/index.md) ·
[Subprocessors](https://moknah.io/docs/md/security/subprocessors.md)
