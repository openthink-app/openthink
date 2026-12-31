# Connect Google Antigravity to OpenThink

The Antigravity app, editor and CLI read the same file, `~/.gemini/config/mcp_config.json`. Sign-in is separate: sign in once on each one you use.

## 1. Add the server

**In the app:** click **Customizations** in the sidebar, open **Installed**, scroll to **MCP Servers** and click **Add MCP Server** (**+**).

**In the editor:** click **…** at the top of the agent panel, choose **MCP Servers → Manage MCP Servers → View raw config**.

**In the CLI:**

```bash
agy mcp add --type http openthink https://mcp.openthink.app/mcp
```

In the config file the entry looks like this:

```json
{
  "mcpServers": {
    "openthink": { "serverUrl": "https://mcp.openthink.app/mcp" }
  }
}
```

Use `serverUrl`. Antigravity does not read `httpUrl`.

## 2. Sign in

**App and editor:** under **MCP Servers**, click **Authenticate** next to openthink. Sign in to OpenThink in the browser, copy the code it shows, paste it into **Enter authorization code** and click **Submit**.

**CLI:** type `/mcp`, select openthink, marked `[Auth Needed]`, press Enter and choose **Authenticate**.

## 3. Try it

> Summarize my latest OpenThink page.

## Sign in again

A sign-in lasts 7 days. When openthink shows `[Auth Needed]` again, repeat step 2.

[All agents](README.md)
