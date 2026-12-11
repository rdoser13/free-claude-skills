# CRO Audit Claude Skill (25-Point Conversion Audit)

**Category:** Quality gate · One of [16 free Claude marketing skills](https://github.com/rdoser13/free-claude-skills) by [Ryan Doser](https://ryandoser.com/), MIT licensed.

The cro-audit skill scores a landing page, sales page, form, pricing page or blog post against a 25-point conversion checklist and tells you what to fix first. It runs as an audit on a live page or as a pre-ship check on a page you just built.

## When to use it

- A page gets traffic but doesn't convert.
- You built a new landing page and want a check before it ships.
- You want a scorecard you can rerun after every change.

## Rules it follows

- Headlines must pass the 4-U test: useful, unique, urgent and ultra-specific.
- A stranger should know what the page offers and who it's for in 5 seconds, with no scrolling.
- Buttons are written in the visitor's voice ("Get my guide," not "Get your guide").

## Example prompt

> CRO audit this page: https://example.com/pricing

## What you get back

- A score on all **25 items** across fundamentals, persuasion, trust and clarity, copy and structure, and design.
- The **top 5 failures ranked by impact**, a specific fix for each, and the quick wins to do first.
- In pre-ship mode, the first five items are non-negotiable and block shipping.

## What it needs

A URL, screenshot or HTML file.

## Install

Paste this into Claude Code:

> Install the cro-audit skill from https://github.com/rdoser13/free-claude-skills/tree/main/cro-audit into ~/.claude/skills/cro-audit/

Start a new session and run `/skills` to confirm it loaded. Then type `/cro-audit` or just ask for the job in plain words. Manual install steps are in the [main README](https://github.com/rdoser13/free-claude-skills#install-in-30-seconds).

## Learn more

- [Read the full skill (SKILL.md)](SKILL.md)
- [How I build AI landing pages that convert](https://ryandoser.com/ai-landing-pages/) on ryandoser.com
- The paid [Claude Skills Stack](https://skills.ryandoser.com) has 60+ skills built on over a decade of marketing experience.
