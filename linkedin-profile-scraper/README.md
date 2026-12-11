# LinkedIn Profile Scraper Claude Skill

**Category:** Video and social · One of [16 free Claude marketing skills](https://github.com/rdoser13/free-claude-skills) by [Ryan Doser](https://ryandoser.com/), MIT licensed.

The linkedin-profile-scraper skill pulls a public LinkedIn profile's posts through Apify and exports them as a clean CSV with an engagement score per post. It is for studying what content works on a profile, yours or someone else's.

## When to use it

- You want to see which of your LinkedIn posts actually performed.
- You are studying a creator's top posts before writing your own.
- You need LinkedIn post metrics in a spreadsheet.

## Rules it follows

- Engagement score weights comments 3x, shares 2x and likes 1x, because comments take the most effort.
- Checks the profile URL and your token before it starts a run.

## Example prompt

> Scrape the last 100 posts from https://www.linkedin.com/in/[profile]/ and export a CSV.

## What you get back

- A CSV of the profile's posts with likes, comments, shares and a weighted engagement score (comments count most).
- Troubleshooting steps if the Apify run fails.

## What it needs

An [Apify](https://apify.com) API token (`$APIFY_API_TOKEN`, or paste it when asked). Apify's free tier covers small runs. The profile URL is sent to Apify.

## Install

Paste this into Claude Code:

> Install the linkedin-profile-scraper skill from https://github.com/rdoser13/free-claude-skills/tree/main/linkedin-profile-scraper into ~/.claude/skills/linkedin-profile-scraper/

Start a new session and run `/skills` to confirm it loaded. Then type `/linkedin-profile-scraper` or just ask for the job in plain words. Manual install steps are in the [main README](https://github.com/rdoser13/free-claude-skills#install-in-30-seconds).

## Learn more

- [Read the full skill (SKILL.md)](SKILL.md)
- [How to scrape LinkedIn profiles with Claude Code](https://ryandoser.com/scrape-linkedin-profiles-claude-code/) on ryandoser.com
- The paid [Claude Skills Stack](https://skills.ryandoser.com) has 60+ skills built on over a decade of marketing experience.
