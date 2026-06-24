# Follow Builders Codex Skill

Codex skill for generating AI-builder digests from the curated
[`zarazhangrui/follow-builders`](https://github.com/zarazhangrui/follow-builders)
feeds.

It summarizes AI founders, researchers, engineers, podcasts, and official AI
blogs into English, Chinese, or bilingual digests. The skill uses central feed
files, so no X/Twitter, YouTube, or blog API keys are required.

## Install

Clone this repository into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone <this-repo-url> ~/.codex/skills/follow-builders
cd ~/.codex/skills/follow-builders/scripts
npm install --omit=dev
```

Then restart Codex so it can discover the skill.

You can also install it as a workspace skill by cloning it into:

```text
<your-project>/.agents/skills/follow-builders
```

## Use

Ask Codex:

```text
生成今日 AI builders 摘要
```

or:

```text
/ai
```

On first use, the skill creates:

```text
~/.follow-builders/config.json
```

Default settings are Chinese output, `Asia/Shanghai`, daily cadence, and chat
output.

## Configure

Change settings by asking Codex, for example:

- `改成双语`
- `每天早上 8 点生成`
- `切换到 weekly`
- `显示当前配置`
- `摘要短一点`

The tracked X/Twitter source list is centrally curated by the upstream project.
Changing `config/default-sources.json` alone does not make the central feed track
new accounts. Suggest upstream source changes at:
https://github.com/zarazhangrui/follow-builders/issues

## Validate Manually

```bash
cd ~/.codex/skills/follow-builders/scripts
node prepare-digest.js
```

The script prints one JSON blob with `x`, `podcasts`, `blogs`, `stats`, and
`prompts`. Codex uses that JSON as the only source of truth when writing the
digest.

## Notes

This package is adapted for Codex from the upstream Claude/OpenClaw-oriented
skill. The `prepare-digest.js` script includes a local fallback: if remote GitHub
feed fetches fail, it reads the bundled `feed-*.json` files instead.
