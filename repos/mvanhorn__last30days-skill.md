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
| ⭐ **Stars** | 89.4k |
| 🍴 **Forks** | 8.0k |
| 🐞 **Open issues + PRs** | [48](https://github.com/mvanhorn/last30days-skill/issues) |
| 💻 **Languages** | Python 95% · HTML 2% · Go 2% · Rust 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `reddit` `twitter` `youtube` `instagram` `tiktok` `agent-skills` `artificial-intelligence` `llms` `osint` `python3` `automation` `codex` `claude-code-plugin` `claude-code-skills` `claude-skills` `cursor` `mcp-server` `openclaw` `ai-agent` `dsh-plugin` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-01-23 |
| 📦 **Latest release** | [v5.1.2](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.1.2) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 63.5 MB |

## 📦 Recent releases

### [v5.1.2](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.1.2)
<sub>2026-12-21 · 11d ago</sub>

> **Fixed**
> - OpenRouter reasoning now defaults to Gemini 3.1 Flash Lite GA before the preview retires. Explicit model pins and custom gateway defaults stay unchanged.
> **Full Changelog**: https://github.com/mvanhorn/last30days-skill/compare/v5.1.1...v5.1.2
> **Which file do I need?**
> Most people need none of these files: follow the [install instructions](https://github.com/mvanhorn/last30days-skill#install).
> - `last30days.skill`: upload it to claude.ai.
> …

### [v5.1.1](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.1.1)
<sub>2026-12-21 · 11d ago</sub>

> **Fixed**
> - Opening `last30days-core-windows-amd64.exe` directly now explains that it is a helper program rather than an installer and waits for Enter, instead of showing an empty console window. Release pages now say which file to download. ([#1932](https://github.com/mvanhorn/last30days-skill/issues/1932))
> - Instagram and TikTok results from yt-dlp now distinguish missing likes and comments from reported zeros. TikTok shares follow the same rule, including when DataForTok supplies the counts. Thanks to @Mattbusel for the Instagram fix. ([#1996](https://github.com/mvanhorn/last30days-skill/issues/1996))
> - Doctor recognizes YouTube and podcast searches routed over SSH without requiring local yt-dlp, and labels remote availability as unverified.
> - Freshness checks distinguish short model and region labels such as Model X and Model Y when comparing status claims.
> - Historical corpus searches now apply the date window before selecting the newest files and report when the scan limit omits eligible files.
> …

### [v5.1.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.1.0)
<sub>2026-12-19 · 13d ago</sub>

> **Added**
> - Track current GitHub repository momentum in research and discovery with `--search trendshift` or `INCLUDE_SOURCES=trendshift`. No key is required. Default and deep runs include the configured source when a host plan leaves it unnamed, unless explicitly excluded. ([#861](https://github.com/mvanhorn/last30days-skill/issues/861))
> - Opt into Bilibili, Douyin, Weibo, and Zhihu by name with `INCLUDE_SOURCES` or `--search`. Douyin uses DuckDuckGo and Startpage and skips undated videos for historical requests. ([#1841](https://github.com/mvanhorn/last30days-skill/issues/1841))
> - Set `DATAFORTOK_API_KEY` to send discovered TikTok video URLs to DataForTok for metered reads before local extraction. Preflight shows the optional reader. Unusable replies fall back to `yt-dlp`. ([#1954](https://github.com/mvanhorn/last30days-skill/issues/1954))
> - Add a one-time post-value GitHub star prompt (after 5+ interactive runs across 2+ days, with a read-only `gh` pre-check, explicit-consent `--star-repo` / `--dismiss-star-prompt` commands, and `LAST30DAYS_NO_STAR_PROMPT=1` opt-out), static repository attribution links in exported HTML and library briefs, and live GitHub Stars badges across all localized READMEs.
> - Added FXMacroData as an opt-in source for currency, central-bank and economy topics. With `INCLUDE_SOURCES=fxmacrodata`, a topic such as "Fed rate cut" or "Japan inflation" adds the official releases published in the last 30 days and the headline releases scheduled next. USD works without a key; other currencies use `FXMACRODATA_API_KEY`.
> …

### [v5.0.1](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.0.1)
<sub>2026-12-18 · 15d ago</sub>

> **What's Changed**
> * fix(person): read a LinkedIn posts miss as zero posts, confirm identity against --company by @mvanhorn in https://github.com/mvanhorn/last30days-skill/pull/1930
> * chore(release): bump version to 5.0.1 by @github-actions[bot] in https://github.com/mvanhorn/last30days-skill/pull/1931
> **Full Changelog**: https://github.com/mvanhorn/last30days-skill/compare/v5.0.0...v5.0.1

### [v5.0.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.0.0)
<sub>2026-12-18 · 15d ago</sub>

> **What's Changed**
> * fix(amazon): serve Amazon from treg first, read product names from URL slugs by @mvanhorn in https://github.com/mvanhorn/last30days-skill/pull/1860
> * fix(treg): send LinkedIn people search as a bodiless GET by @mvanhorn in https://github.com/mvanhorn/last30days-skill/pull/1861
> * fix(treg): pull 50 Amazon reviews per product instead of 10 by @mvanhorn in https://github.com/mvanhorn/last30days-skill/pull/1862
> * fix(planner): match intent modifiers on word boundaries by @shuhuNB515 in https://github.com/mvanhorn/last30days-skill/pull/1797
> * Reddit session: opt-in curl fallback and current logged-in markers by @apoapostolov in https://github.com/mvanhorn/last30days-skill/pull/1788
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [fix(snippet): keep context when a long body ends on a search term (#2…](https://github.com/mvanhorn/last30days-skill/commit/9b89f81a79a0669066d2fcb3345424435c377040) | Steadfast11 |
| 2026-12-30 | [fix(trendshift): match the topic before applying the depth limit (#2081)](https://github.com/mvanhorn/last30days-skill/commit/41752f43717e651e5a4352e25e654e0668055b69) | Steadfast11 |
| 2026-12-30 | [docs: add structured documentation metadata (#1957)](https://github.com/mvanhorn/last30days-skill/commit/cb0777649019e8a81828bfd896aaf17775799865) | salmonumbrella |
| 2026-12-30 | [feat(cookies): read X and Reddit cookies from ego lite (#1869)](https://github.com/mvanhorn/last30days-skill/commit/937a53af496801b29f62dc31de01b86cf30329e9) | jihun0801 |
| 2026-12-30 | [fix: support Microsoft Edge CDP cookies for X and Reddit (#2038)](https://github.com/mvanhorn/last30days-skill/commit/df245e29a26abdecec7034c6162c93ec253a4783) | nhannht |
| 2026-12-30 | [fix(store): key watchlist topics on a normalized name so case variant…](https://github.com/mvanhorn/last30days-skill/commit/de3720d432c4f276206365c72ca71728595299fd) | SuperMarioYL |
| 2026-12-30 | [docs: add Traditional Chinese (zh-TW) README (#2031)](https://github.com/mvanhorn/last30days-skill/commit/0173ebf2d9f25c8e30fcd670159612598d1c4e40) | momolly1024 |
| 2026-12-30 | [feat(cookies): read cookies from Zen Browser (#1662)](https://github.com/mvanhorn/last30days-skill/commit/e68e756c8e66defc12b756fd54edf4d063c006d9) | kidesleo |
| 2026-12-30 | [fix(snippet): pick the matching passage in unspaced CJK text (#2066)](https://github.com/mvanhorn/last30days-skill/commit/280a5ec43123d724133b9954580d722d6d311b0e) | tjddnjs124 |
| 2026-12-30 | [fix(jobs): count offset-bearing posting dates in UTC (#2074)](https://github.com/mvanhorn/last30days-skill/commit/c4c4311147f9a0a6c094c79ca7ab5eeb42537263) | Vladic20 |

[See all commits ↗](https://github.com/mvanhorn/last30days-skill/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mvanhorn/last30days-skill.git
```
