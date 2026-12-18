# Connect Codex to OpenThink

The Codex CLI, the Codex IDE extension and the ChatGPT desktop app share one settings file, `~/.codex/config.toml`. Add OpenThink once and all three can use it.

## 1. Add the server and sign in

```bash
codex mcp add openthink --url https://mcp.openthink.app/mcp
```

Codex opens the browser to sign in to OpenThink. When the terminal prints `Successfully logged in`, you are done.

To add it by hand instead, put this in `~/.codex/config.toml`, then run `codex mcp login openthink`:

```toml
[mcp_servers.openthink]
url = "https://mcp.openthink.app/mcp"
```

## 2. Check it

```bash
codex mcp list
```

`openthink` shows `enabled` and `OAuth`. Inside the `codex` TUI, `/mcp` lists the server and its tools.

## 3. Try it

> Summarize my latest OpenThink page.

## Sign in again

A sign-in lasts 7 days. When a tool call fails with `401`, run:

```bash
codex mcp login openthink
```

On a machine without a browser, add `--no-browser` and open the printed link yourself.

[All agents](README.md)
