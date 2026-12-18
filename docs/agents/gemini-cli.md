# Connect Gemini CLI to OpenThink

## 1. Add the server

```bash
gemini mcp add --scope user --transport http openthink https://mcp.openthink.app/mcp
```

`--scope user` makes it available in every folder. Without it, Gemini CLI adds the server to `.gemini/settings.json` in the current folder only.

To add it by hand instead, put this in `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "openthink": { "httpUrl": "https://mcp.openthink.app/mcp" }
  }
}
```

Use `httpUrl`, not `url`. In Gemini CLI, `url` means the older SSE transport.

## 2. Sign in

Start `gemini` and type:

```
/mcp auth openthink
```

Gemini CLI opens the browser to sign in to OpenThink. This needs a browser on the same machine, so it does not work over plain SSH or inside a container.

## 3. Check it

Type `/mcp` in Gemini CLI. openthink shows `CONNECTED` and lists its tools. From the shell, `gemini mcp list` shows the same.

## 4. Try it

> Summarize my latest OpenThink page.

## Sign in again

A sign-in lasts 7 days. When OpenThink stops answering, run `/mcp auth openthink` again.

[All agents](README.md)
