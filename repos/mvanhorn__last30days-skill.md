# mvanhorn/last30days-skill

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/mvanhorn/last30days-skill)

> The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Skill that researches a topic across Reddit, X, YouTube, HN |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 86.4k |
| 🍴 **Forks** | 7.8k |
| 🐞 **Open issues + PRs** | [24](https://github.com/mvanhorn/last30days-skill/issues) |
| 💻 **Languages** | Python 95% · HTML 2% · Go 2% · Rust 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `reddit` `twitter` `youtube` `instagram` `tiktok` `agent-skills` `artificial-intelligence` `llms` `osint` `python3` `automation` `codex` `ai-agents` `claude-code` `claude-code-plugin` `claude-code-skills` `claude-skills` `cursor` `mcp-server` `openclaw` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2026-01-23 |
| 📦 **Latest release** | [v5.1.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.1.0) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 61.6 MB |

## 📦 Recent releases

### [v5.1.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.1.0)
<sub>2026-12-19 · yesterday</sub>

> **Added**
> - Track current GitHub repository momentum in research and discovery with `--search trendshift` or `INCLUDE_SOURCES=trendshift`. No key is required. Default and deep runs include the configured source when a host plan leaves it unnamed, unless explicitly excluded. ([#861](https://github.com/mvanhorn/last30days-skill/issues/861))
> - Opt into Bilibili, Douyin, Weibo, and Zhihu by name with `INCLUDE_SOURCES` or `--search`. Douyin uses DuckDuckGo and Startpage and skips undated videos for historical requests. ([#1841](https://github.com/mvanhorn/last30days-skill/issues/1841))
> - Set `DATAFORTOK_API_KEY` to send discovered TikTok video URLs to DataForTok for metered reads before local extraction. Preflight shows the optional reader. Unusable replies fall back to `yt-dlp`. ([#1954](https://github.com/mvanhorn/last30days-skill/issues/1954))
> - Add a one-time post-value GitHub star prompt (after 5+ interactive runs across 2+ days, with a read-only `gh` pre-check, explicit-consent `--star-repo` / `--dismiss-star-prompt` commands, and `LAST30DAYS_NO_STAR_PROMPT=1` opt-out), static repository attribution links in exported HTML and library briefs, and live GitHub Stars badges across all localized READMEs.
> - Added FXMacroData as an opt-in source for currency, central-bank and economy topics. With `INCLUDE_SOURCES=fxmacrodata`, a topic such as "Fed rate cut" or "Japan inflation" adds the official releases published in the last 30 days and the headline releases scheduled next. USD works without a key; other currencies use `FXMACRODATA_API_KEY`.
> …

### [v5.0.1](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.0.1)
<sub>2026-12-18 · 3d ago</sub>

> **What's Changed**
> * fix(person): read a LinkedIn posts miss as zero posts, confirm identity against --company by @mvanhorn in https://github.com/mvanhorn/last30days-skill/pull/1930
> * chore(release): bump version to 5.0.1 by @github-actions[bot] in https://github.com/mvanhorn/last30days-skill/pull/1931
> **Full Changelog**: https://github.com/mvanhorn/last30days-skill/compare/v5.0.0...v5.0.1

### [v5.0.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.0.0)
<sub>2026-12-18 · 3d ago</sub>

> **What's Changed**
> * fix(amazon): serve Amazon from treg first, read product names from URL slugs by @mvanhorn in https://github.com/mvanhorn/last30days-skill/pull/1860
> * fix(treg): send LinkedIn people search as a bodiless GET by @mvanhorn in https://github.com/mvanhorn/last30days-skill/pull/1861
> * fix(treg): pull 50 Amazon reviews per product instead of 10 by @mvanhorn in https://github.com/mvanhorn/last30days-skill/pull/1862
> * fix(planner): match intent modifiers on word boundaries by @shuhuNB515 in https://github.com/mvanhorn/last30days-skill/pull/1797
> * Reddit session: opt-in curl fallback and current logged-in markers by @apoapostolov in https://github.com/mvanhorn/last30days-skill/pull/1788
> …

### [v4.10.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.10.0)
<sub>2026-12-10 · 11d ago</sub>

> **What's Changed**
> * Preserve escaped code in Hacker News comment excerpts by @zjsheng in https://github.com/mvanhorn/last30days-skill/pull/1808
> * fix(github): rank selected projects by capability and report their evidence accurately by @YiyuZh in https://github.com/mvanhorn/last30days-skill/pull/1717
> * fix(competitors): stop JSON null snippets from becoming "None" peers by @ege-arhan in https://github.com/mvanhorn/last30days-skill/pull/1767
> * fix(library): preserve accented words when tokenizing search queries by @cangen185-sudo in https://github.com/mvanhorn/last30days-skill/pull/1774
> * feat(grounding): include dated news in recent web research by @YiyuZh in https://github.com/mvanhorn/last30days-skill/pull/1802
> …

### [v4.9.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.9.0)
<sub>2026-12-02 · 18d ago</sub>

> **What's Changed**
> * fix(http): honor HTTP-date Retry-After headers by @shuhuNB515 in https://github.com/mvanhorn/last30days-skill/pull/1656
> * fix(grok-audit): size the local fixture listen backlog by @iliaal in https://github.com/mvanhorn/last30days-skill/pull/1660
> * docs: disclose the plugin Stop hook and pin Techmeme upgrade hints by @mvanhorn in https://github.com/mvanhorn/last30days-skill/pull/1714
> * test: stabilize loopback fixtures and worker-exit timing across runners by @YiyuZh in https://github.com/mvanhorn/last30days-skill/pull/1721
> * fix(fusion): keep evidence with its primary submission in either order by @YiyuZh in https://github.com/mvanhorn/last30days-skill/pull/1719
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [fix(doctor): recognize remote yt-dlp routing for YouTube (#1986)](https://github.com/mvanhorn/last30days-skill/commit/827d1080b3dfde26158dc8705176d3dfbef8061c) | iliaal |
| 2026-12-19 | [fix(mcp): retain hosted options without angle queries (#1994)](https://github.com/mvanhorn/last30days-skill/commit/1978b47f3dff5530f4913d7544173bf1a502f868) | iliaal |
| 2026-12-19 | [fix(library): exclude mock Markdown during export and later scans (#1…](https://github.com/mvanhorn/last30days-skill/commit/79bb66e058c63b9c9004d75b1cdaa0f54167d33c) | iliaal |
| 2026-12-19 | [fix(preflight): disclose the resolved output file for local research …](https://github.com/mvanhorn/last30days-skill/commit/8faa4fad1ec11c83e1a9bfac054f9a5f5646fc09) | iliaal |
| 2026-12-19 | [Track custom brief script paths across setup invocations (#1974)](https://github.com/mvanhorn/last30days-skill/commit/9fb0ba32cb3568adca6d8e1d685d23b9ce22acc2) | iliaal |
| 2026-12-19 | [fix(devto): isolate article and comment caching per research run (#1979)](https://github.com/mvanhorn/last30days-skill/commit/84773197da0d324f75965c1f6506a4ee5607e3b0) | iliaal |
| 2026-12-19 | [fix(jobs): preserve incomplete secondary Workday listings in tenant t…](https://github.com/mvanhorn/last30days-skill/commit/dc7f591dc9f85f072027f8b6fe8022de4bca44ca) | iliaal |
| 2026-12-19 | [fix(podcasts): preserve search failures alongside channel episodes (#…](https://github.com/mvanhorn/last30days-skill/commit/8034b4000c38934f072c1ba11167405fb10bbb99) | iliaal |
| 2026-12-19 | [fix(store): preserve FX release identity across sightings and watchli…](https://github.com/mvanhorn/last30days-skill/commit/07be178758738dd609422b3adc56150b9539344f) | iliaal |
| 2026-12-19 | [fix(instagram): filter stale reels before spending transcript credits…](https://github.com/mvanhorn/last30days-skill/commit/6831a83d1ca2fd87996725c3de20317b33818188) | iliaal |

[See all commits ↗](https://github.com/mvanhorn/last30days-skill/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mvanhorn/last30days-skill.git
```
