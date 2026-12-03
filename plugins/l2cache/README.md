# L2Cache Developer Memory & Cache Guard (`l2cache`)

Live prompt-cache TTL statusline, rolling quota meter, and local developer memory skill for Claude Code.

## Features

* **Live Prompt Cache Statusline (`scripts/statusline.sh`):** Displays your active model, whether your 60-minute prompt cache is warm or expired, and your rolling 5-hour and 7-day quota percentages.
* **Local Developer Memory Skill (`skills/l2cache/SKILL.md`):** Guides Claude Code to use concise git handoffs and local L2Cache context instead of burning tokens re-reading large transcripts.

## Install

```bash
/plugin marketplace add l2cache-app/claude-plugins
/plugin install l2cache
```

## Status Line Setup

1. Run `/statusline` inside Claude Code.
2. Choose **Custom Command** and point it to `~/.claude/plugins/l2cache/scripts/statusline.sh`.

## Companion App

Built by [L2Cache](https://l2cache.app) — native macOS developer memory for Claude Code, Codex, terminal history, and clipboard OCR.
