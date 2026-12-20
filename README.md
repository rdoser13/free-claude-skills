# Free Claude Marketing Skills for Claude Code

**16 free Claude Code skills for marketers**, built around SEO workflows and quality gates that catch AI slop before it ships. They cover keyword research, content strategy, CRO, landing pages, web design, short-form video, social captions and software buying research.

Every skill is one folder with a `SKILL.md` file inside, plus a short README with an example prompt and what you get back. There's no build step, and only one skill needs a third-party account to work. They follow the [Agent Skills format](https://code.claude.com/docs/en/skills) and were built and tested in Claude Code.

Built by [Ryan Doser](https://ryandoser.com), an AI-first marketer who runs SEO and content for real clients. These are public versions of skills from that workflow, with placeholders where your own brand details go.

*Last updated: December 2026.*

## At a glance

| Detail | Answer |
|---|---|
| Skills | 16 (SEO, content, CRO, social, video, web design, software research, quality gates) |
| Cost | Free, MIT license (`skill-creator` keeps Anthropic's Apache 2.0 license) |
| Works in | Claude Code. Any Agent Skills reader should work, untested outside Claude Code |
| Needs a third-party account | Only `linkedin-profile-scraper` (an Apify token, and Apify's free tier covers small runs). `keyword-research` is written for DataForSEO but works with a CSV |
| Install time | About 30 seconds if Claude Code is already installed |

## Install in 30 seconds

**Easiest:** open Claude Code and paste this:

> Install the skills from https://github.com/rdoser13/free-claude-skills into ~/.claude/skills/, one folder per skill.

**Or by hand:**

```bash
git clone https://github.com/rdoser13/free-claude-skills.git
cd free-claude-skills

# All of them, available in every project:
mkdir -p ~/.claude/skills
cp -r anti-slop anti-spam careful-marketer cro-audit keyword-research \
      landing-page-designer linkedin-profile-scraper listicle-blog-post-writer \
      seo-content-strategy setting-up-mcps short-form-video-scripts \
      skill-auto-improve skill-creator social-media-manager software-deal-checker \
      web-designer \
      ~/.claude/skills/

# Or just one, for a single project:
mkdir -p /path/to/your-project/.claude/skills
cp -r anti-slop /path/to/your-project/.claude/skills/
```

Start a new Claude Code session, then run `/skills` to confirm they loaded.

Each skill must end up as **its own folder containing a `SKILL.md`**. The folder name becomes the command you type, so `anti-slop/SKILL.md` gives you `/anti-slop`. (`skill-auto-improve` is the exception: it runs in the background and has no command.) If you see one lone `SKILL.md` in your skills directory instead of sixteen folders, a trailing slash in a `cp` glob flattened them. Re-copy using the command above.

### Try one first

Install `anti-slop`, paste in any AI-written paragraph, and say:

> Run anti-slop on this.

You get back every flagged word and structural tell, plus a clean rewrite.

## Pick a skill by job

| If you want to... | Use |
|---|---|
| Strip AI-sounding words and patterns out of a draft | [`anti-slop`](anti-slop/) |
| Check that your blog posts don't look mass-produced | [`anti-spam`](anti-spam/) |
| Turn a keyword export into a short target list | [`keyword-research`](keyword-research/) |
| Decide what to publish next | [`seo-content-strategy`](seo-content-strategy/) |
| Write a "best X" or "X alternatives" post | [`listicle-blog-post-writer`](listicle-blog-post-writer/) |
| Find out why a landing page isn't converting | [`cro-audit`](cro-audit/) |
| Build a landing page or a full site design | [`landing-page-designer`](landing-page-designer/), [`web-designer`](web-designer/) |
| Write Reels, Shorts and TikTok scripts | [`short-form-video-scripts`](short-form-video-scripts/) |
| Caption one video for every platform | [`social-media-manager`](social-media-manager/) |
| Check if a software deal is worth it | [`software-deal-checker`](software-deal-checker/) |
| Pull a LinkedIn profile's posts into a CSV | [`linkedin-profile-scraper`](linkedin-profile-scraper/) |
| Make Claude stop guessing and stay in scope | [`careful-marketer`](careful-marketer/) |
| Connect Claude Code to Notion, GitHub, Slack or a database | [`setting-up-mcps`](setting-up-mcps/) |
| Build your own skill | [`skill-creator`](skill-creator/) |
| Have your skills get better from real use | [`skill-auto-improve`](skill-auto-improve/) |

## What's inside

| Skill | Category | What it does |
|---|---|---|
| [`keyword-research`](keyword-research/) | SEO | Turns a raw keyword dump into a filtered, scored, prioritized list. Relevance filtering, intent classification, a three-level competition model (domain, page and brand), and a cap of 25-50 real targets instead of 500. Written for the DataForSEO MCP. |
| [`seo-content-strategy`](seo-content-strategy/) | SEO | Builds a prioritized content plan for any site. Scores topics by intent and conversion probability, maps clusters, and tells you what to publish next. Bottom-funnel first. |
| [`listicle-blog-post-writer`](listicle-blog-post-writer/) | SEO | Writes "best of" roundups and alternatives posts. Per-item cards, at-a-glance tables, and anti-templating guardrails drawn from the analysis of ClickUp's blog traffic collapse. |
| [`anti-slop`](anti-slop/) | Quality gate | Catches AI-generated fluff at the sentence level. Banned word lists, structural red flags and rewrite patterns. |
| [`anti-spam`](anti-spam/) | Quality gate | Checks a draft against your *existing* posts for scaled-content warning signs: duplicated skeletons, repeated heading templates, publish bursts, the same sales pitch on every post. Six pass/fail gates, with thresholds I use as an editorial rule of thumb. |
| [`cro-audit`](cro-audit/) | Quality gate | A 25-point conversion audit for any landing page, sales page, form or pricing page. Works as an audit on a live page or a pre-ship gate on a new one, with five non-negotiables that block shipping. |
| [`careful-marketer`](careful-marketer/) | Quality gate | Sets how the agent works for a whole session. Makes it check real data before writing, verify claims before citing them, stay in scope, and stop to ask instead of guessing. |
| [`short-form-video-scripts`](short-form-video-scripts/) | Video and social | Reels, Shorts and TikTok scripts on a Hook, Truth, Do This Instead, CTA structure, plus matching captions. |
| [`social-media-manager`](social-media-manager/) | Video and social | Turns one video or image into captions for YouTube, TikTok, Instagram, Threads, LinkedIn, X, Facebook and Pinterest, trimmed to each platform's character limit. Copy them into any scheduler, or chain it to one that has an MCP or API. |
| [`linkedin-profile-scraper`](linkedin-profile-scraper/) | Video and social | Pulls a public LinkedIn profile's posts via Apify and exports a clean CSV with engagement scoring. Requires an Apify token. |
| [`landing-page-designer`](landing-page-designer/) | Build and ship | Builds a focused single-page landing page in deployable HTML/CSS, built around one goal per page. |
| [`web-designer`](web-designer/) | Build and ship | Builds distinctive frontend interfaces that avoid the generic AI look. Includes the "4 unique takes" approach, framework choices and static deployment. |
| [`skill-creator`](skill-creator/) | Meta | The skill that writes other skills. Describe what you want and it builds a properly structured `SKILL.md`. Start here if you want your own. |
| [`software-deal-checker`](software-deal-checker/) | Research | Checks whether a software deal or plan is worth it before you pay. Works out the real 24-month cost, the renewal price and the cancel terms, and says "not stated" instead of guessing. Also compares tools, audits your subscriptions and sets up renewal reminders. |
| [`setting-up-mcps`](setting-up-mcps/) | Meta | Walks you through connecting Claude Code to outside tools via MCP (GitHub, Notion, Sheets, Slack, databases) and debugs the connection when it breaks. |
| [`skill-auto-improve`](skill-auto-improve/) | Meta | Runs in the background and grades your other skills' output against their own rules. After 3+ similar failures, it proposes a one-line fix and applies it only when you say yes. |

## Why these are different

If you want the biggest library, start with Corey Haines' [marketingskills](https://github.com/coreyhaines31/marketingskills). This repo is smaller on purpose: 16 standalone skills, heavy on SEO workflows and on quality gates that check AI output before it ships. The two work fine side by side.

These carry operating rules from shipping client work:

- **`anti-spam`** checks a new draft against your *existing* posts, at the cluster level, so you catch template patterns across a whole site.
- **`keyword-research`** treats a zero-volume result as a reason to check other demand signals, and separates domain, page and **brand** competition. Brand strength matters a lot for AI visibility.
- **`listicle-blog-post-writer`** encodes the guardrails from ClickUp's traffic collapse so your roundups don't read as templated.
- **`cro-audit`** is a pass/fail scorecard, so it works as a gate you run before shipping.

Skills are just markdown. When Claude gets something wrong, you open the file and fix the rule, and the same mistake gets much rarer.

## What each one needs from you

Most run as-is. Three touch a paid service, and only one of those requires it:

- **`linkedin-profile-scraper`** needs an [Apify](https://apify.com) API token in `$APIFY_API_TOKEN`, or pasted when it asks. Apify's free tier covers small runs. The profile URL you give it is sent to Apify, and it does not work without a token.
- **`keyword-research`** is written against the **DataForSEO MCP** (pay-as-you-go, no subscription). The filtering, scoring and prioritization logic works with any keyword source, including a CSV export or a manual list.
- **`social-media-manager`** writes captions with no account. To also *schedule* posts, it works best with **Blotato**, which ships a hosted MCP server. Buffer, Publer, Metricool, Later or a Make/Zapier bridge also work with more setup.
- **`social-media-manager`**, **`short-form-video-scripts`** and **`keyword-research`** have `[BRACKETED_PLACEHOLDERS]` for brand voice, platforms, your CTA and topic categories. Fill them in once and they are yours. `seo-content-strategy` asks for your business details in conversation instead.
- **`skill-auto-improve`** proposes edits to your other skill files and applies them only after you approve. Keep your skills in git anyway, so any approved change is easy to revert.

## Common questions

### What are Claude marketing skills?

Claude marketing skills are markdown files that give Claude specialized marketing knowledge and workflows. Each skill is a folder containing a `SKILL.md` with YAML frontmatter describing when to use it. When a request fits that description, Claude loads the file and follows its rules. Unlike a prompt you paste in, you don't have to remember to use it: Claude picks the skill up on its own.

### Are these Claude skills free?

Yes. All 16 are free under the MIT license (with `skill-creator` under Apache 2.0). What costs money is how you run Claude Code, which needs a paid Claude plan or Anthropic API billing. Check [Claude's pricing page](https://claude.com/pricing) for current plans.

### Can I use Claude skills on the free plan?

Not in Claude Code, because Claude's free plan does not include it. The files themselves cost nothing to download, read and adapt, and the frameworks inside are readable by a person on any plan.

### How do I install Claude marketing skills?

Paste the repo link into Claude Code and ask it to install the skills into `~/.claude/skills/`, or copy each folder there yourself. Start a new session and run `/skills` to confirm they loaded. Each skill has to keep its own folder, because the folder name becomes the command you type.

### Can I use Claude for marketing?

Yes, and skills make it far more consistent. Without them, Claude tends toward generic marketing advice and can state things confidently that are not true. A skill supplies the frameworks, banned-word lists, verification steps and quality gates, so the output follows a process. You still review it before it ships. The gate skills here (`anti-slop`, `anti-spam`) exist to catch what the model gets wrong.

### Do these work with Cursor, Codex or other agents?

They are plain markdown in the Agent Skills format, so any agent that reads that format can load them. They were written and tested against Claude Code, so treat other agents as untested rather than guaranteed.

### Can I use these commercially or in client work?

Yes. MIT licensed, so you can use them commercially, modify them and ship them inside your own products, as long as you keep the license notice. `skill-creator` is the one exception, derived from Anthropic's original and licensed Apache 2.0.

### What are the best GitHub repos for marketing besides this one?

Corey Haines' [marketingskills](https://github.com/coreyhaines31/marketingskills) is the biggest marketing library on my list, and Anthropic's [skills repo](https://github.com/anthropics/skills) has frontend-design and the document skills. I compared nine, with costs and setup effort for each, in my list of the [best GitHub repos for marketing](https://ryandoser.com/best-github-repos-for-marketing/). This repo sits outside that ranking because it's mine.

## More free skills: AI SEO Skills

For SEO and AI search specifically, my second free repo, **[AI SEO Skills](https://github.com/rdoser13/ai-seo-skills)**, has 12 skills: track whether ChatGPT, Claude, Gemini, Perplexity and Google's AI Overviews name you, check a page for AI Overview citations before you edit it, reality-check keywords against the live results, catch keyword cannibalization and diagnose Search Console drops. It installs as a Claude Code plugin or with `npx skills add rdoser13/ai-seo-skills`.

## Learn more

- [How to use GitHub as a non-coder](https://ryandoser.com/how-to-use-github/)
- [How to create Claude skills](https://ryandoser.com/claude-skills/)
- [7 best free Claude skill repos on GitHub](https://ryandoser.com/best-free-claude-skill-repos/)
- [Free vs paid Claude skills: which should you build?](https://ryandoser.com/free-vs-paid-claude-skills/)
- [How to use Claude Code for marketing](https://ryandoser.com/claude-code-for-marketing/)
- [Claude skills for SEO](https://ryandoser.com/claude-skills-for-seo/)

## The full AI Skills Stack

These sixteen are the ones I give away.

The full library is **[the AI Skills Stack](https://skills.ryandoser.com)**: 60+ skills, one-time price, lifetime updates. What is in there and deliberately not here:

- **YouTube SEO Packaging**: title formulas, thumbnail text strategy, title-thumbnail pairing, first-10-second hooks, description templates, tags and timestamps. The packaging system from a 42K+ subscriber channel.
- **YouTube Thumbnail Designer** and **Infographic Generator**: the full image pipelines
- **Local SEO Strategist**: Google Business Profile, the map pack, review velocity
- **Email Newsletter Writer**, **Email Sequence Builder**, **Lead Magnet Creator**
- **GEO / AI Search Optimizer**, **Internal Linking Architect**, **Comparison Writer**
- **Paid Ads**, **Personal Brand Website**, **Brand Kit Builder**
- Plus the setup video, a Start Here guide, and my personal `AGENTS.md`

## About the author

[Ryan Doser](https://ryandoser.com) is an AI-first marketer who runs a solo marketing agency on the AI systems he teaches. He makes AI and marketing tutorials for 42K+ subscribers on [YouTube](https://www.youtube.com/@RyanDoserAI) and writes a weekly AI marketing newsletter sent to 10,000+ subscribers. Services, prices and profiles are on his [facts page](https://ryandoser.com/facts/).

- Website: [ryandoser.com](https://ryandoser.com)
- YouTube: [@RyanDoserAI](https://www.youtube.com/@RyanDoserAI)
- LinkedIn: [Ryan Doser](https://www.linkedin.com/in/ryan-doser-ai-marketing/)
- X: [@ryan_doser13](https://x.com/ryan_doser13)
- Free guide: [AI Marketing Guide](https://ryandoser.com/ai-marketing-guide/)

Found a bug or want a skill improved? [Open an issue](https://github.com/rdoser13/free-claude-skills/issues).

## License

MIT. Use them commercially, modify them, ship them in your own products. Keep the license notice. Credit is welcome but optional.

One exception: **`skill-creator`** is derived from [Anthropic's skill-creator](https://github.com/anthropics/skills) and remains under Apache License 2.0. It has been modified to be self-contained (its packaging and init scripts were rewritten as manual steps).
