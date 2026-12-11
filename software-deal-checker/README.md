# Software Deal Checker Claude Skill

**Category:** Research · One of [16 free Claude marketing skills](https://github.com/rdoser13/free-claude-skills) by [Ryan Doser](https://ryandoser.com/), MIT licensed.

The software-deal-checker skill checks whether a software deal or pricing plan is worth it before you pay. It works out the real 24-month cost, what the plan renews at and how to cancel, and says "not stated" instead of guessing.

## When to use it

- A Black Friday, lifetime or annual deal looks good and you want the fine print.
- You are comparing two or three tools and want the true cost side by side.
- You want to audit what you already pay for, or get reminded before a renewal.

## Rules it follows

- Reads the live pricing page every time. If it can't see the price, it says so and stops.
- Compares against normal annual billing. The crossed-out "was" price is usually the monthly rate times twelve.
- Never buys, signs up or enters payment details.

## Example prompt

> Is this deal worth it? https://example.com/black-friday

## What you get back

- The 24-month math with every line item shown, so anyone can check it with a calculator.
- Five modes: check one deal, compare tools, research the best option for a job, watch prices and set renewal reminders, and audit current subscriptions.

## What it needs

Web access to read live pricing pages, or paste the pages in. Price watching and renewal reminders need an AI assistant with scheduled tasks (Claude, ChatGPT and Gemini all offer some form of them).

## Install

Paste this into Claude Code:

> Install the software-deal-checker skill from https://github.com/rdoser13/free-claude-skills/tree/main/software-deal-checker into ~/.claude/skills/software-deal-checker/

Start a new session and run `/skills` to confirm it loaded. Then type `/software-deal-checker` or just ask for the job in plain words. Manual install steps are in the [main README](https://github.com/rdoser13/free-claude-skills#install-in-30-seconds).

## Learn more

- [Read the full skill (SKILL.md)](SKILL.md)
- [Every software subscription I pay for](https://ryandoser.com/software-subscriptions/) on ryandoser.com
- The paid [Claude Skills Stack](https://skills.ryandoser.com) has 60+ skills built on over a decade of marketing experience.
