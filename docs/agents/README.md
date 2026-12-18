# Connect your AI to OpenThink

One server for every agent:

```
https://mcp.openthink.app/mcp
```

Pick yours:

| Agent | Guide |
|---|---|
| Claude (web, desktop, mobile) | [claude.md](claude.md) |
| Claude Code | [claude-code.md](claude-code.md) |
| ChatGPT | [chatgpt.md](chatgpt.md) |
| Codex (CLI, IDE extension, ChatGPT desktop) | [codex.md](codex.md) |
| Cursor | [cursor.md](cursor.md) |
| Gemini CLI | [gemini-cli.md](gemini-cli.md) |
| Google Antigravity | [antigravity.md](antigravity.md) |
| OpenClaw | [openclaw.md](openclaw.md) |

Your agent signs in as you and sees only what your account can see. A sign-in lasts 7 days, and each guide ends with how to sign in again.

## Another agent

Any agent that supports remote MCP servers over Streamable HTTP with OAuth can connect: give it the URL above and sign in when it asks.

For a script or an agent without OAuth, create a token in OpenThink under [Settings → Access tokens](https://openthink.app/?settings=tokens) and send it as a header:

```
Authorization: Bearer ot_...
```

Tokens start with `ot_` and are shown only once.
