# Keyword Research Claude Skill

**Category:** SEO · One of [16 free Claude marketing skills](https://github.com/rdoser13/free-claude-skills) by [Ryan Doser](https://ryandoser.com/), MIT licensed.

The keyword-research skill turns a raw keyword dump into a short list of targets worth writing for. It filters for relevance, classifies intent, scores opportunity, and looks at competition at three levels: domain, page and brand.

## When to use it

- You exported 500 keywords and need the 25 to 50 that matter.
- You want intent, difficulty and a draft SEO title for each keyword in one table.
- You need a keyword cluster, topical map or competitor gap.

## Rules it follows

- 80% of targets need proven demand from search volume, Search Console impressions, community questions or your own customer data. The other 20% can be zero-volume bets.
- A zero-volume result means the tool's data has a gap, so the skill checks other demand signals.
- Only keywords that score 5 or more out of 9 on relevance make the table.

## Example prompt

> Research keywords for "email marketing for dentists" and give me the top 25 targets.

## What you get back

- A table with keyword, monthly search volume, difficulty, CPC, competition, intent, a relevance score and a suggested SEO title.
- Trend direction, an AI Overview impact read, and a look at the live SERP before anything gets recommended.

## What it needs

Written for the [DataForSEO MCP](https://dataforseo.com) (pay-as-you-go). The filtering and scoring also work on a CSV export or a pasted list. Fill in your approved topic categories once.

## Install

Paste this into Claude Code:

> Install the keyword-research skill from https://github.com/rdoser13/free-claude-skills/tree/main/keyword-research into ~/.claude/skills/keyword-research/

Start a new session and run `/skills` to confirm it loaded. Then type `/keyword-research` or just ask for the job in plain words. Manual install steps are in the [main README](https://github.com/rdoser13/free-claude-skills#install-in-30-seconds).

## Learn more

- [Read the full skill (SKILL.md)](SKILL.md)
- [How to do keyword research in Claude Code](https://ryandoser.com/claude-code-keyword-research/) on ryandoser.com
- More free SEO and AI search skills: [AI SEO Skills](https://github.com/rdoser13/ai-seo-skills), 12 skills for tracking AI visibility, protecting pages AI Overviews cite and catching keyword cannibalization.
- The paid [AI Skills Stack](https://skills.ryandoser.com) has 60+ skills built on over a decade of marketing experience.
