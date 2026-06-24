---
name: follow-builders
description: Use when the user asks for AI builders digest, AI industry updates, builder updates from X/Twitter/podcasts/blogs, "follow builders", "AI builders 今日摘要", "AI 行业日报", "AI builders 周报", or invokes "/ai". Fetches curated central feeds and remixes them into concise English, Chinese, or bilingual digests.
---

# Follow Builders for Codex

Generate AI-builder digests from the curated `zarazhangrui/follow-builders` feeds.
This skill tracks AI founders, researchers, engineers, AI podcasts, and official
AI blogs through central feed files. Do not browse X/Twitter or podcast pages
yourself during digest generation; use the bundled script output as the source
of truth.

## What This Skill Does

- Produces daily or weekly AI-builder summaries.
- Covers curated X/Twitter posts, podcast transcripts, and AI blog posts.
- Supports `en`, `zh`, and `bilingual` output.
- Stores user settings in `~/.follow-builders/config.json`.
- Uses Telegram or email delivery only if the user explicitly configures it.

## First Use

If `~/.follow-builders/config.json` does not exist, create it with sensible
defaults unless the user asks for a different setup:

```json
{
  "platform": "codex",
  "language": "zh",
  "timezone": "Asia/Shanghai",
  "frequency": "daily",
  "deliveryTime": "08:00",
  "weeklyDay": "",
  "delivery": {
    "method": "stdout",
    "chatId": "",
    "email": ""
  },
  "onboardingComplete": true
}
```

For user-facing setup, explain briefly:
- The tracked source list is centrally curated.
- No X/Twitter, YouTube, or blog API keys are needed.
- Telegram/email keys are only needed for external delivery.

## Digest Workflow

1. Locate this skill directory: use the directory containing this `SKILL.md`.
2. Run:

```bash
cd "<path-to-this-skill>/scripts"
node prepare-digest.js
```

3. The script returns one JSON blob containing `config`, `x`, `podcasts`,
   `blogs`, `stats`, `prompts`, and non-fatal `errors`.
4. If all content counts are zero, tell the user there are no new updates.
5. Remix only the JSON content into a digest:
   - Use builder `bio` for role context; do not guess titles.
   - Include URLs for every item used.
   - For tweets, use tweet URLs from the JSON.
   - For podcasts/blogs, use their `url` fields.
   - Follow `prompts.digest_intro`, `prompts.summarize_tweets`,
     `prompts.summarize_podcast`, `prompts.summarize_blogs`, and
     `prompts.translate` when present.
6. Apply `config.language` exactly:
   - `en`: English only.
   - `zh`: Chinese only.
   - `bilingual`: English paragraph followed immediately by its Chinese version.
7. Deliver:
   - `stdout`: answer directly in chat.
   - `telegram` or `email`: write the digest to `/tmp/fb-digest.txt`, then run
     `node deliver.js --file /tmp/fb-digest.txt`. If delivery fails, show the
     digest in chat as fallback.

## Configuration Requests

When the user asks to change settings, edit `~/.follow-builders/config.json`.

- Daily/weekly: update `frequency`.
- Time: update `deliveryTime` with `HH:MM`.
- Timezone: update `timezone` with an IANA timezone.
- Language: set `language` to `en`, `zh`, or `bilingual`.
- Show settings: read and summarize `config.json`.
- Show sources: read `config/default-sources.json` from this skill directory.

The source list is centrally managed. If the user asks to add/remove sources,
explain that they can suggest changes at:
`https://github.com/zarazhangrui/follow-builders/issues`.

## Prompt Customization

For tone, length, or focus changes, copy the relevant bundled prompt into
`~/.follow-builders/prompts/` and edit that user copy.

```bash
mkdir -p ~/.follow-builders/prompts
cp "<path-to-this-skill>/prompts/summarize-tweets.md" ~/.follow-builders/prompts/summarize-tweets.md
```

Use the corresponding prompt:
- Tweet summary style: `summarize-tweets.md`
- Podcast summary style: `summarize-podcast.md`
- Blog summary style: `summarize-blogs.md`
- Overall format: `digest-intro.md`
- Chinese translation tone: `translate.md`

## Scheduling in Codex

If the user asks to schedule recurring digests in Codex, use the app automation
tooling rather than raw crontab. The scheduled task should invoke this skill and
run the digest workflow above.

If the user explicitly wants system cron for Telegram/email delivery, warn that
cron can only send the raw script output unless an agent is available to remix it.

## Hard Rules

- Do not invent updates, quotes, job titles, or links.
- Do not scrape X/Twitter or podcasts during digest runs.
- Do not require X/Twitter, YouTube, or blog API keys.
- Treat script `errors` as warnings unless the JSON output is missing entirely.
