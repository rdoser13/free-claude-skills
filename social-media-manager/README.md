# Social Media Manager Claude Skill

**Category:** Video and social · One of [16 free Claude marketing skills](https://github.com/rdoser13/free-claude-skills) by [Ryan Doser](https://ryandoser.com/), MIT licensed.

The social-media-manager skill turns one video or image into captions for YouTube, TikTok, Instagram, Threads, LinkedIn, X, Facebook and Pinterest, trimmed to each platform's character limit. Copy them into any scheduler.

## When to use it

- You post the same video to several platforms and hate rewriting captions.
- Your X and Threads captions keep getting cut off.
- You want hashtags only on the platforms where they help.

## Rules it follows

- Hard limits: 280 characters on X and 500 on Threads.
- Hashtags go only where they help (YouTube, TikTok, Instagram, Threads, Pinterest). LinkedIn, X and Facebook get none.

## Example prompt

> Write captions for this video for all my platforms: [paste transcript or describe the video]

## What you get back

- Two caption sets: one for hashtag platforms and one for no-hashtag platforms, adjusted for video, image, carousel or meme posts.
- Quality gates run before delivery, including hard limits for X (280) and Threads (500).

## What it needs

No account to write captions. To schedule them too, connect a scheduler with an MCP or API (Blotato, Buffer, Publer, Metricool, Later or a Make/Zapier bridge). Fill in your brand voice placeholders once.

## Install

Paste this into Claude Code:

> Install the social-media-manager skill from https://github.com/rdoser13/free-claude-skills/tree/main/social-media-manager into ~/.claude/skills/social-media-manager/

Start a new session and run `/skills` to confirm it loaded. Then type `/social-media-manager` or just ask for the job in plain words. Manual install steps are in the [main README](https://github.com/rdoser13/free-claude-skills#install-in-30-seconds).

## Learn more

- [Read the full skill (SKILL.md)](SKILL.md)
- [How to build an AI social media manager with Claude Code](https://ryandoser.com/claude-code-social-media/) on ryandoser.com
- The paid [Claude Skills Stack](https://skills.ryandoser.com) has 60+ skills built on over a decade of marketing experience.
