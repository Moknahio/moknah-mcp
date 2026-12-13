# Troubleshooting

Every tool returns `{"ok": true, ...}` or
`{"ok": false, "error": {"code": "...", "message": "...", "details": {}}}`.

| Error code | What it means | What to do |
| --- | --- | --- |
| `UNAUTHENTICATED` | The token is missing, invalid, revoked or expired | Reconnect Moknah in your client and sign in again |
| `UPGRADE_REQUIRED` | The tool belongs to Audio Studio and your plan does not include it | See `details.subscribe_url`. `text_to_speech` works on every plan |
| `INSUFFICIENT_CREDITS` | Your balance does not cover the work | `details` has `required`, `balance` and the links to top up |
| `CONFIRMATION_REQUIRED` | The action needs your explicit agreement (for example a very large project) | Say yes in the chat if you agree |
| `FORBIDDEN` | The item or voice is not yours or not in your plan | An assistant only reaches your own and your team's content |
| `NOT_FOUND` | The project, chapter, line, voice or job does not exist for you | Ask the assistant to list what exists |
| `INVALID_INPUT` | An argument failed validation | The message says what to change |
| `SCOPE_DENIED` | The token is limited to other groups of tools | Use a token with the needed scope |
| `RATE_LIMITED` | Too many calls in a short time | Wait a moment and retry |

## Common situations

**The client never asks me to sign in.** Remove Moknah from the client and add it
again with the address `https://moknah.io/mcp`. In Codex CLI run
`codex mcp login moknah`; in Gemini CLI run `/mcp auth moknah`.

**Long work seems stuck.** Rendering, document import and AI review run in the
background and return a `job_ref`. The assistant polls `get_job` until it is
finished, then calls `get_job_result` for the file.

**Something else went wrong.** Ask your assistant to report it: the `report_issue`
tool sends Moknah the details without your conversation. Or email
support@moknah.io, or [open an issue](https://github.com/Moknahio/moknah-mcp/issues).

Full error reference: <https://moknah.io/docs/md/errors/index.md>
