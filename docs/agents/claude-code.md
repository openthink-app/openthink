# Connect Claude Code to OpenThink

## Option A: the plugin

The plugin adds the server and the OpenThink [skills](../../plugins/openthink/skills) in one step. In Claude Code, run:

```
/plugin marketplace add openthink-app/openthink
/plugin install openthink@openthink
```

## Option B: only the server

```bash
claude mcp add --transport http --scope user openthink https://mcp.openthink.app/mcp
```

`--scope user` makes it available in every folder. Leave it out to add it to the current project only.

## Sign in

In Claude Code, type `/mcp`, pick **openthink**, choose **Authenticate** and sign in in the browser.

## Try it

> Summarize my latest page.

## Sign in again

A sign-in lasts 7 days. When a tool call fails with `401`, type `/mcp`, pick **openthink** and choose **Clear authentication**, then **Authenticate** again.

[All agents](README.md)
