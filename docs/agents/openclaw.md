# Connect OpenClaw to OpenThink

## 1. Add the server

```bash
openclaw mcp add openthink \
  --url https://mcp.openthink.app/mcp \
  --transport streamable-http \
  --auth oauth
```

Keep `--transport streamable-http`. Without it, OpenClaw uses the older SSE transport and cannot connect.

You can also add it in the Control UI: **Settings → MCP → Add server**, name it `openthink`, pick **Streamable HTTP** and paste the URL.

## 2. Sign in

```bash
openclaw mcp login openthink
```

Open the link OpenClaw prints and sign in to OpenThink. OpenClaw finishes on its own when the browser returns. In the Control UI, an admin can click **Sign in** next to the server instead.

## 3. Check it

```bash
openclaw mcp doctor openthink --probe
```

The probe connects and lists OpenThink's tools.

## 4. Try it

Send your OpenClaw assistant, from any chat app it runs in:

> Summarize my latest OpenThink page.

## Sign in again

A sign-in lasts 7 days. When the probe fails with `401`, run `openclaw mcp login openthink` again.

[All agents](README.md)
