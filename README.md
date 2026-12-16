<p align="center">
  <a href="https://openthink.app"><img src="assets/openthink.png" alt="OpenThink" width="560"></a>
</p>

<p align="center"><b>Think clearly. Think together. Think with AI.</b></p>

<p align="center">
  <a href="https://openthink.app">Website</a> ·
  <a href="https://help.openthink.app">Help Center</a> ·
  <a href="https://openthink.app/mcp">MCP</a> ·
  <a href="https://openthink.app/blog">Blog</a> ·
  <a href="https://community.openthink.app">Community</a>
</p>

[OpenThink](https://openthink.app) is one place to work out your ideas: on your own, with your team, and with Claude or ChatGPT. Write pages, keep data in tables, draw on whiteboards and build small apps. Everything sits in the same space and opens from a link.

This repository helps you connect your AI to OpenThink. It has:

- [**MCP server**](#mcp-server): how to connect Claude, ChatGPT, Cursor and others
- [**Claude Code plugin**](#claude-code-plugin): the MCP server and the skills in one install
- [**Skills**](#skills): ready-made ways of working for your AI
- [**OpenThink plugins**](#openthink-plugins): Tasks, Calendar, Clock and more inside your pages

The source code of the OpenThink app is not in this repository.

## MCP server

```
https://mcp.openthink.app/mcp
```

Your AI can read, write and edit your pages, and you see the text appear as it types. It signs in as you, so it only sees what your account can see. It comes with every OpenThink account, including free ones.

**Claude**: open Settings → Connectors → Add custom connector. Name it OpenThink, paste the address, then click Connect and sign in.

**Claude Code**: install the [plugin](#claude-code-plugin), or add only the server:

```bash
claude mcp add --transport http openthink https://mcp.openthink.app/mcp
```

Then run `/mcp` in Claude Code to sign in.

**Cursor**: add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "openthink": { "url": "https://mcp.openthink.app/mcp" }
  }
}
```

**ChatGPT and other clients**: see [openthink.app/mcp](https://openthink.app/mcp).

Try one of these first:

- "Summarize my latest page."
- "Read my hiring plan and tell me what I am missing."
- "Create a table for my reading list and a page that charts it by month."

There is no tool that deletes a page for good. Your AI can only move pages to the trash, and you can restore them.

## Claude Code plugin

In Claude Code, run:

```
/plugin marketplace add openthink-app/openthink
/plugin install openthink@openthink
```

Then run `/mcp` and sign in to OpenThink.

## Skills

| Skill | What it does |
|---|---|
| [`workspace`](plugins/openthink/skills/workspace/SKILL.md) | Finds, writes and organizes pages, tables and files in your space |
| [`test-my-thinking`](plugins/openthink/skills/test-my-thinking/SKILL.md) | Challenges your plan instead of agreeing with it |
| [`build-app`](plugins/openthink/skills/build-app/SKILL.md) | Builds a small working tool backed by a data table |

Claude picks a skill when your request fits. You can also call one by name, such as `/openthink:test-my-thinking`.

Each skill is a folder with a `SKILL.md` file. To use one in another tool that supports skills, copy its folder there and connect the MCP server.

## OpenThink plugins

These run inside OpenThink. Turn them on at [openthink.app/plugins](https://openthink.app/plugins).

| Plugin | What it adds |
|---|---|
| Tasks | A task board in every space, with subtasks and repeating tasks |
| Calendar | Events as live cards on a page |
| Clock | Countdown timers, stopwatches and a shared clock |
| YouTube | Videos that start at any second, with timestamp links |
| Math | Interactive geometry drawings and exercise cards |

Read more in the [Help Center](https://help.openthink.app/articles/plugins).

## Help and feedback

- A question or a problem: support@openthink.app
- An idea for OpenThink: [community.openthink.app](https://community.openthink.app)
- A mistake in this repository: [open an issue](https://github.com/openthink-app/openthink/issues)
- A security problem: security@openthink.app. Please do not open a public issue.

## License

Everything in this repository is under the [MIT License](LICENSE). The OpenThink app and the OpenThink name and logo are not covered by it.
