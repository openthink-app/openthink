# Connect Cursor to OpenThink

## 1. Add the server

Open **Cursor Settings → MCP → Add new global MCP server**. Cursor opens `~/.cursor/mcp.json`. Add OpenThink to it:

```json
{
  "mcpServers": {
    "openthink": { "url": "https://mcp.openthink.app/mcp" }
  }
}
```

If the file already lists other servers, add only the `"openthink"` line inside `mcpServers`.

## 2. Sign in

Back in **Settings → MCP**, click **Connect** next to openthink and sign in in the browser.

## 3. Try it

In the Agent chat, ask:

> Summarize my latest page.

## Sign in again

A sign-in lasts 7 days. When the server shows an error, click **Connect** next to it again.

[All agents](README.md)
