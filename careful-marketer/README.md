# Careful Marketer Claude Skill

**Category:** Quality gate · One of [16 free Claude marketing skills](https://github.com/rdoser13/free-claude-skills) by [Ryan Doser](https://ryandoser.com/), MIT licensed.

The careful-marketer skill sets how Claude works for a whole session. It makes Claude check real data before writing, verify claims before citing them, stay inside the scope you asked for, and stop to ask instead of guessing.

## When to use it

- Claude keeps inventing stats or guessing your brand voice.
- Claude edits things you didn't ask it to touch.
- You are handing Claude a long marketing project and want it to plan, track and report honestly.

## Rules it follows

- Never guess a stat, price, product feature or client detail. Look it up.
- Read the exact asset before editing it, and name what could break before anything you can't undo.
- Figure out why a draft is weak before revising it, instead of rewriting blind.

## Example prompt

> Use careful-marketer for this session. Then: draft three LinkedIn posts from my latest blog post.

## What you get back

- The same work you asked for, done with a decision loop: reason first, ground in real sources, create inside scope, check the result, then report what was and wasn't verified.
- A self-check before Claude says it is done.

## What it needs

Nothing. It pairs well with any other skill in this repo.

## Install

Paste this into Claude Code:

> Install the careful-marketer skill from https://github.com/rdoser13/free-claude-skills/tree/main/careful-marketer into ~/.claude/skills/careful-marketer/

Start a new session and run `/skills` to confirm it loaded. Then type `/careful-marketer` or just ask for the job in plain words. Manual install steps are in the [main README](https://github.com/rdoser13/free-claude-skills#install-in-30-seconds).

## Learn more

- [Read the full skill (SKILL.md)](SKILL.md)
- [Claude Code best practices](https://ryandoser.com/claude-code-best-practices/) on ryandoser.com
- The paid [Claude Skills Stack](https://skills.ryandoser.com) has 60+ skills built on over a decade of marketing experience.
