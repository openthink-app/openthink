<p align="center">
  <a href="https://openthink.app"><img src="assets/openthink.png" alt="OpenThink" width="560"></a>
</p>

<p align="center"><b>Think clearly. Think together. Think with AI.</b></p>

<p align="center">
  <a href="https://openthink.app">Website</a> ·
  <a href="https://support.openthink.app">Support</a> ·
  <a href="https://openthink.app/mcp">MCP</a> ·
  <a href="https://openthink.app/blog">Blog</a> ·
  <a href="https://community.openthink.app">Community</a>
</p>

[OpenThink](https://openthink.app) is one place to work out your ideas: on your own, with your team, and with Claude or ChatGPT. Write pages, keep data in tables, draw on whiteboards and build small apps. Everything sits in the same space and opens from a link.

This repository helps you connect your AI to OpenThink. It has:

- [**MCP server**](#mcp-server): how to connect Claude, ChatGPT, Cursor and others
- [**Claude Code plugin**](#claude-code-plugin): the MCP server and the skills in one install
- [**Skills**](#skills): ready-made ways of working for your AI
- [**3D CLI**](#3d-cli): 3D modeling in your terminal, for you and your AI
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

## 3D CLI

`openthink-3d` turns a few lines of text into a 3D part, checks that it fits and exports it for 3D printing. It works offline and needs no account.

<p align="center">
  <a href="https://openthink.app/cli/3d"><img src="assets/openthink-3d.webp" alt="A phone stand modeled with openthink-3d" width="560"></a>
</p>

**Mac and Linux**

```bash
curl -fsSL https://openthink.app/cli/install-3d.sh | sh
```

**Windows** (preview), in PowerShell

```powershell
irm https://openthink.app/cli/install-3d.ps1 | iex
```

Write a part, check it and export it:

```bash
openthink-3d edit plate.3d --new -e '
wide = slider(40, 120, 1, 80)
part = box(wide, 40, 5, round=4, edges=side) | cut(cyl(2.2, 5) | grid(2, 2, wide - 12, 28))
fits = check(width(part) < 100)'

openthink-3d problems plate.3d
openthink-3d export plate.3d -o plate.stl
```

Change a number with `openthink-3d edit plate.3d -e 'set wide 95'` and the whole part follows. When a check says No, `problems` names the line and ends with exit code 3, so an AI agent knows what to fix.

To let your agent do the modeling, paste this:

```
Use openthink-3d to model a wall hook for a 20 mm rail, and export it as hook.stl.
Run "openthink-3d commands" first to learn the language, and "openthink-3d problems hook.3d" after each change.
```

Downloads, samples and every command: [openthink.app/cli/3d](https://openthink.app/cli/3d). The source code of `openthink-3d` is not in this repository.

## OpenThink plugins

These run inside OpenThink. Turn them on at [openthink.app/plugins](https://openthink.app/plugins).

| Plugin | What it adds |
|---|---|
| Tasks | A task board in every space, with subtasks and repeating tasks |
| Calendar | Events as live cards on a page |
| Clock | Countdown timers, stopwatches and a shared clock |
| YouTube | Videos that start at any second, with timestamp links |
| Math | Interactive geometry drawings and exercise cards |

Read more in the [plugins guide](https://support.openthink.app/articles/plugins).

## Help and feedback

- A question or a problem: support@openthink.app
- An idea for OpenThink: [community.openthink.app](https://community.openthink.app)
- A mistake in this repository: [open an issue](https://github.com/openthink-app/openthink/issues)
- A security problem: security@openthink.app. Please do not open a public issue.

## License

Everything in this repository is under the [MIT License](LICENSE). The OpenThink app and the OpenThink name and logo are not covered by it.
