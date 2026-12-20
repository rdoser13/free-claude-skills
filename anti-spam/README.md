# Anti-Spam Claude Skill (Scaled-Content Check)

**Category:** Quality gate · One of [16 free Claude marketing skills](https://github.com/rdoser13/free-claude-skills) by [Ryan Doser](https://ryandoser.com/), MIT licensed.

The anti-spam skill checks a new blog post against the posts already on your site and flags the patterns that make a site look mass-produced. It catches what a single-draft review can't see: the same skeleton, headings and footprint repeated across many posts.

## When to use it

- You publish AI-assisted posts and want to know if they look templated as a group.
- You are about to publish several posts in a short window.
- You want a pass/fail check before a post goes live.

## Rules it follows

- Word-for-word overlap with your other posts has to stay under 5%.
- Compares the H2 skeleton of every post, so a reused heading template gets caught.
- Flags publish bursts, which it treats as the most machine-obvious signal of all.

## Example prompt

> Run anti-spam on drafts/new-post.md. My existing posts are in src/content/blog/.

## What you get back

- A pass/fail result on **six gates**: verbatim duplication against your other posts, repeated heading skeletons, metadata and title footprint, publish cadence, commercial-pattern uniformity, and a substance floor.
- Cluster checks it could not run are marked **NOT RUN**, never passed.

## What it needs

The draft plus access to your existing posts (a repo folder, a CMS API, or your sitemap). For wording-level AI tells, use [`anti-slop`](../anti-slop/) instead.

## Install

Paste this into Claude Code:

> Install the anti-spam skill from https://github.com/rdoser13/free-claude-skills/tree/main/anti-spam into ~/.claude/skills/anti-spam/

Start a new session and run `/skills` to confirm it loaded. Then type `/anti-spam` or just ask for the job in plain words. Manual install steps are in the [main README](https://github.com/rdoser13/free-claude-skills#install-in-30-seconds).

## Learn more

- [Read the full skill (SKILL.md)](SKILL.md)
- [Why content volume is no longer a moat](https://ryandoser.com/seo-content-strategy/) on ryandoser.com
- More free SEO and AI search skills: [AI SEO Skills](https://github.com/rdoser13/ai-seo-skills), 12 skills for tracking AI visibility, protecting pages AI Overviews cite and catching keyword cannibalization.
- The paid [AI Skills Stack](https://skills.ryandoser.com) has 60+ skills built on over a decade of marketing experience.
