# Setting Up MCPs Claude Skill

**Category:** Meta · One of [16 free Claude marketing skills](https://github.com/rdoser13/free-claude-skills) by [Ryan Doser](https://ryandoser.com/), MIT licensed.

The setting-up-mcps skill walks you through connecting Claude Code to outside tools through MCP (Model Context Protocol), and debugs the connection when it breaks. Think GitHub, Notion, Google Sheets, Slack or a database.

## When to use it

- You want Claude Code to read or write in another tool.
- An MCP server won't connect or keeps failing auth.
- You don't know which scope (project, user or local) to install a server in.

## Rules it follows

- Every flag (`--transport`, `--env`, `--scope`, `--header`) goes before the server name, which is the most common reason an add command fails.
- Explains the three scopes: local (the default, just you in this project), project (shared through `.mcp.json` in git) and user (just you, every project).

## Example prompt

> Connect Claude Code to my Notion workspace.

## What you get back

- The right add command for your service, then verify, authenticate and test steps, one at a time.
- Management commands and a troubleshooting list for common failures.

## What it needs

Nothing. Some MCP servers need their own account or API key.

## Install

Paste this into Claude Code:

> Install the setting-up-mcps skill from https://github.com/rdoser13/free-claude-skills/tree/main/setting-up-mcps into ~/.claude/skills/setting-up-mcps/

Start a new session and run `/skills` to confirm it loaded. Then type `/setting-up-mcps` or just ask for the job in plain words. Manual install steps are in the [main README](https://github.com/rdoser13/free-claude-skills#install-in-30-seconds).

## Learn more

- [Read the full skill (SKILL.md)](SKILL.md)
- [How to set up MCPs in Claude Code](https://ryandoser.com/claude-code-mcps/) on ryandoser.com
- The paid [Claude Skills Stack](https://skills.ryandoser.com) has 60+ skills built on over a decade of marketing experience.
