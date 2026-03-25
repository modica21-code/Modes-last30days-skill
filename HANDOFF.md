# Conversation Handoff: last30days Skill Mechanics & Business Setup

## What Was Discussed

### 1. How the Skill Works

**last30days** is a Claude Code skill that researches any topic across 10+ sources from the last 30 days, then has Claude synthesize findings into a cited report.

**Architecture:**

- **Entry point:** `scripts/last30days.py` — a Python CLI tool invoked by Claude via Bash
- **Skill definition:** `SKILL.md` — frontmatter + instructions deployed to `~/.claude/skills/last30days/`
- **Modules:** `scripts/lib/` contains 30+ modules for search, enrichment, scoring, and rendering

**Execution flow:**

1. **Parse user intent** — `lib/query_type.py` classifies the query (recommendations, news, comparison, prompting, general)
2. **Search in parallel** — `ThreadPoolExecutor` concurrently queries multiple sources:
   - Reddit (ScrapeCreators → OpenAI Responses API → public JSON fallback)
   - X/Twitter (Bird CLI → xAI → ScrapeCreators)
   - YouTube (yt-dlp search + transcription)
   - TikTok, Instagram (Apify / ScrapeCreators)
   - Hacker News (free Algolia API), Bluesky, Truth Social, Polymarket (free Gamma API)
   - Web search (Brave / OpenRouter Sonar Pro / Parallel AI)
3. **Normalize & dedupe** — `lib/normalize.py` and `lib/dedupe.py` standardize and deduplicate items
4. **Score & rank** — `lib/score.py` ranks results by relevance
5. **Enrich** — `lib/reddit_enrich.py` fetches full comment threads for top Reddit posts
6. **Render output** — `lib/render.py` formats results (`compact`, `json`, `md`, etc.)
7. **Claude synthesizes** — SKILL.md instructs Claude to analyze raw output and write a grounded, cited report

**Key design choices:**
- Three depth profiles (`--quick`/default/`--deep`) control timeouts (90s/180s/300s), result counts, and enrichment limits
- Cascading fallbacks per source — research works even if some APIs are unavailable
- Global timeout watchdog via SIGALRM kills everything if the process runs too long
- Deployed via `bash scripts/sync.sh` which copies files to `~/.claude/skills/`, `~/.agents/skills/`, `~/.codex/skills/`

### 2. Business Setup Guide

**Required:** Only `SCRAPECREATORS_API_KEY` is mandatory (powers Reddit, TikTok, Instagram search).

**Config location:** `~/.config/last30days/.env` (global) or `.claude/last30days.env` (per-project). Priority: env vars > project config > global config.

**Optional keys for broader coverage:**
- `XAI_API_KEY` — X/Twitter (paid)
- `BRAVE_API_KEY` — Web search (free tier available)
- `OPENROUTER_API_KEY` — Web search via Sonar Pro (paid)
- `BSKY_HANDLE` + `BSKY_APP_PASSWORD` — Bluesky (free)
- `AUTH_TOKEN` + `CT0` — X via Bird CLI (free, uses browser cookies)
- `APIFY_API_TOKEN` — TikTok legacy path (paid)

**Free sources (no keys needed):** Reddit (public JSON), Hacker News, Polymarket, YouTube (needs `yt-dlp` installed).

**Usage:** `/last30days <topic>` in Claude Code after deploying with `bash scripts/sync.sh`.

## Key Files Referenced

| File | Purpose |
|------|---------|
| `SKILL.md` | Skill definition, frontmatter, and Claude instructions |
| `scripts/last30days.py` | Main research engine entry point |
| `scripts/lib/env.py` | Config loading, API key management, source availability checks |
| `scripts/sync.sh` | Deploys skill to `~/.claude/skills/` and other locations |
| `scripts/lib/` | 30+ modules for search, enrichment, scoring, rendering |
| `CLAUDE.md` | Project instructions for Claude Code |

## No Code Changes Were Made

This was a research/Q&A conversation only. No files were modified.
