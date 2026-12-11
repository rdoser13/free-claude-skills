# Anti-Slop Claude Skill

**Category:** Quality gate · One of [16 free Claude marketing skills](https://github.com/rdoser13/free-claude-skills) by [Ryan Doser](https://ryandoser.com/), MIT licensed.

The anti-slop skill finds the words and patterns that make writing sound AI-generated, then rewrites the draft without them. It works on any text: blog posts, emails, social captions, landing page copy.

## When to use it

- You have an AI draft that reads like every other AI draft.
- You want a second pass on copy before it goes out under your name.
- You want a banned-word list Claude checks for you, instead of one you check by hand.

## Rules it follows

- Flags "it's not X, it's Y" contrasts, groups of three, infomercial transitions and hedging, then fixes them with plain, specific wording.
- Catches formatting tells: arrow chains, emoji piles and em dash overuse.
- Includes a slop word list it checks every draft against.

## Example prompt

> Run anti-slop on this:
>
> [paste your draft]

## What you get back

- A **slop report**: every flagged slop word, phrase pattern and structural issue, each with the snippet it came from, plus a total count.
- A **clean rewrite** of the draft with those issues removed.

## What it needs

Nothing. Paste text or point it at a file.

## Install

Paste this into Claude Code:

> Install the anti-slop skill from https://github.com/rdoser13/free-claude-skills/tree/main/anti-slop into ~/.claude/skills/anti-slop/

Start a new session and run `/skills` to confirm it loaded. Then type `/anti-slop` or just ask for the job in plain words. Manual install steps are in the [main README](https://github.com/rdoser13/free-claude-skills#install-in-30-seconds).

## Learn more

- [Read the full skill (SKILL.md)](SKILL.md)
- [How to avoid AI slop](https://ryandoser.com/avoid-ai-slop/) on ryandoser.com
- [Free AI slop detector: paste copy, get a Slop Score out of 100 (no email needed)](https://ryandoser.com/ai-slop-detector/)
- The paid [Claude Skills Stack](https://skills.ryandoser.com) has 60+ skills built on over a decade of marketing experience.
