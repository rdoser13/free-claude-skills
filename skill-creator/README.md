# Skill Creator Claude Skill

**Category:** Meta · One of [16 free Claude marketing skills](https://github.com/rdoser13/free-claude-skills) by [Ryan Doser](https://ryandoser.com/), MIT licensed.

The skill-creator skill writes other skills. Describe the job you want done and it builds a properly structured SKILL.md with frontmatter, clear triggers and the right level of detail.

## When to use it

- You want your own Claude skill and don't know the format.
- You keep pasting the same long prompt into Claude.
- You want to turn a process you already run into a reusable skill.

## Rules it follows

- Assumes Claude is already smart, so a skill only adds what Claude doesn't know.
- Keeps the main file lean and moves detail into reference files that load only when needed.
- Starts from concrete examples of the job before writing anything.

## Example prompt

> Help me create a skill that writes my weekly client report from a CSV of results.

## What you get back

- A new skill folder with a SKILL.md, built step by step from concrete examples of the job.
- Guidance on what belongs in the main file and what to split into reference files.

## What it needs

Nothing. Derived from [Anthropic's skill-creator](https://github.com/anthropics/skills) and kept under its Apache 2.0 license ([LICENSE.txt](LICENSE.txt)). The packaging scripts were rewritten as manual steps so it works on its own.

## Install

Paste this into Claude Code:

> Install the skill-creator skill from https://github.com/rdoser13/free-claude-skills/tree/main/skill-creator into ~/.claude/skills/skill-creator/

Start a new session and run `/skills` to confirm it loaded. Then type `/skill-creator` or just ask for the job in plain words. Manual install steps are in the [main README](https://github.com/rdoser13/free-claude-skills#install-in-30-seconds).

## Learn more

- [Read the full skill (SKILL.md)](SKILL.md)
- [How to create Claude skills](https://ryandoser.com/claude-skills/) on ryandoser.com
- The paid [Claude Skills Stack](https://skills.ryandoser.com) has 60+ skills built on over a decade of marketing experience.
