# Skill Auto-Improve Claude Skill

**Category:** Meta · One of [16 free Claude marketing skills](https://github.com/rdoser13/free-claude-skills) by [Ryan Doser](https://ryandoser.com/), MIT licensed.

The skill-auto-improve skill runs in the background and grades your other skills' output against their own rules. After 3 or more similar failures it proposes a fix to that skill, and applies it only when you say yes.

## When to use it

- You use the same skills every week and want them to get better from real use.
- You keep correcting Claude on the same mistake.
- You want a log of where each skill falls short.

## Rules it follows

- Nothing changes until 3 or more similar failures pile up.
- Every fix needs your yes. A declined fix isn't proposed again unless new failures show up.
- Fixed failures are cleared from the log so it stays short.

## Example prompt

(No command. Install it and keep working. It speaks up when a fix is worth proposing.)

## What you get back

- A short `improvements.log` in each skill's folder listing failures.
- A proposed one-line patch when a pattern repeats, applied only on your approval.

## What it needs

Nothing. Keep your skills folder in git so any approved change is easy to undo.

## Install

Paste this into Claude Code:

> Install the skill-auto-improve skill from https://github.com/rdoser13/free-claude-skills/tree/main/skill-auto-improve into ~/.claude/skills/skill-auto-improve/

Start a new session and run `/skills` to confirm it loaded. It has no slash command: it runs in the background. Manual install steps are in the [main README](https://github.com/rdoser13/free-claude-skills#install-in-30-seconds).

## Learn more

- [Read the full skill (SKILL.md)](SKILL.md)
- [Claude skills best practices](https://ryandoser.com/claude-skills-best-practices/) on ryandoser.com
- The paid [Claude Skills Stack](https://skills.ryandoser.com) has 60+ skills built on over a decade of marketing experience.
