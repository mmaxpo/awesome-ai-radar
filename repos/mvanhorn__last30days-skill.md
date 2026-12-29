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
| ⭐ **Stars** | 88.6k |
| 🍴 **Forks** | 7.9k |
| 🐞 **Open issues + PRs** | [64](https://github.com/mvanhorn/last30days-skill/issues) |
| 💻 **Languages** | Python 95% · HTML 2% · Go 2% · Rust 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `reddit` `twitter` `youtube` `instagram` `tiktok` `agent-skills` `artificial-intelligence` `llms` `osint` `python3` `automation` `codex` `claude-code-plugin` `claude-code-skills` `claude-skills` `cursor` `mcp-server` `openclaw` `ai-agent` `dsh-plugin` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2026-01-23 |
| 📦 **Latest release** | [v5.1.2](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.1.2) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 62.1 MB |

## 📦 Recent releases

### [v5.1.2](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.1.2)
<sub>2026-12-21 · 7d ago</sub>

> **Fixed**
> - OpenRouter reasoning now defaults to Gemini 3.1 Flash Lite GA before the preview retires. Explicit model pins and custom gateway defaults stay unchanged.
> **Full Changelog**: https://github.com/mvanhorn/last30days-skill/compare/v5.1.1...v5.1.2
> **Which file do I need?**
> Most people need none of these files: follow the [install instructions](https://github.com/mvanhorn/last30days-skill#install).
> - `last30days.skill`: upload it to claude.ai.
> …

### [v5.1.1](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.1.1)
<sub>2026-12-21 · 8d ago</sub>

> **Fixed**
> - Opening `last30days-core-windows-amd64.exe` directly now explains that it is a helper program rather than an installer and waits for Enter, instead of showing an empty console window. Release pages now say which file to download. ([#1932](https://github.com/mvanhorn/last30days-skill/issues/1932))
> - Instagram and TikTok results from yt-dlp now distinguish missing likes and comments from reported zeros. TikTok shares follow the same rule, including when DataForTok supplies the counts. Thanks to @Mattbusel for the Instagram fix. ([#1996](https://github.com/mvanhorn/last30days-skill/issues/1996))
> - Doctor recognizes YouTube and podcast searches routed over SSH without requiring local yt-dlp, and labels remote availability as unverified.
> - Freshness checks distinguish short model and region labels such as Model X and Model Y when comparing status claims.
> - Historical corpus searches now apply the date window before selecting the newest files and report when the scan limit omits eligible files.
> …

### [v5.1.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.1.0)
<sub>2026-12-19 · 9d ago</sub>

> **Added**
> - Track current GitHub repository momentum in research and discovery with `--search trendshift` or `INCLUDE_SOURCES=trendshift`. No key is required. Default and deep runs include the configured source when a host plan leaves it unnamed, unless explicitly excluded. ([#861](https://github.com/mvanhorn/last30days-skill/issues/861))
> - Opt into Bilibili, Douyin, Weibo, and Zhihu by name with `INCLUDE_SOURCES` or `--search`. Douyin uses DuckDuckGo and Startpage and skips undated videos for historical requests. ([#1841](https://github.com/mvanhorn/last30days-skill/issues/1841))
> - Set `DATAFORTOK_API_KEY` to send discovered TikTok video URLs to DataForTok for metered reads before local extraction. Preflight shows the optional reader. Unusable replies fall back to `yt-dlp`. ([#1954](https://github.com/mvanhorn/last30days-skill/issues/1954))
> - Add a one-time post-value GitHub star prompt (after 5+ interactive runs across 2+ days, with a read-only `gh` pre-check, explicit-consent `--star-repo` / `--dismiss-star-prompt` commands, and `LAST30DAYS_NO_STAR_PROMPT=1` opt-out), static repository attribution links in exported HTML and library briefs, and live GitHub Stars badges across all localized READMEs.
> - Added FXMacroData as an opt-in source for currency, central-bank and economy topics. With `INCLUDE_SOURCES=fxmacrodata`, a topic such as "Fed rate cut" or "Japan inflation" adds the official releases published in the last 30 days and the headline releases scheduled next. USD works without a key; other currencies use `FXMACRODATA_API_KEY`.
> …

### [v5.0.1](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.0.1)
<sub>2026-12-18 · 11d ago</sub>

> **What's Changed**
> * fix(person): read a LinkedIn posts miss as zero posts, confirm identity against --company by @mvanhorn in https://github.com/mvanhorn/last30days-skill/pull/1930
> * chore(release): bump version to 5.0.1 by @github-actions[bot] in https://github.com/mvanhorn/last30days-skill/pull/1931
> **Full Changelog**: https://github.com/mvanhorn/last30days-skill/compare/v5.0.0...v5.0.1

### [v5.0.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v5.0.0)
<sub>2026-12-18 · 11d ago</sub>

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
| 2026-12-29 | [feat(x): add --min-likes floor, warn on dropped X operators, and note…](https://github.com/mvanhorn/last30days-skill/commit/6f07341cf39f934bb44383212801395f7d64ab4a) | mvanhorn |
| 2026-12-21 | [chore(release): bump version to 5.1.2 (#2006)](https://github.com/mvanhorn/last30days-skill/commit/d95277f2d684b4004383158cd71772e82dfd5cdb) | github-actions[bot] |
| 2026-12-21 | [fix: migrate the OpenRouter reasoning default off Gemini Flash Lite P…](https://github.com/mvanhorn/last30days-skill/commit/54066b8d5828fb541cc3dfcca37b96fce0b6c55d) | Anandb71 |
| 2026-12-21 | [chore(release): bump version to 5.1.1 (#2005)](https://github.com/mvanhorn/last30days-skill/commit/efda968391308b2a9427433f9559650de0661f72) | github-actions[bot] |
| 2026-12-21 | [chore(deps-dev): bump pytest-xdist from 3.8.0 to 3.9.0 (#2001)](https://github.com/mvanhorn/last30days-skill/commit/416d972344802433e0af8e904922729df459ea2c) | dependabot[bot] |
| 2026-12-21 | [chore(deps): bump github.com/mark3labs/mcp-go from 1.7.0 to 1.9.0 in …](https://github.com/mvanhorn/last30days-skill/commit/ce386cbe3497205486bdbc6d9aacc367afd6a6fe) | dependabot[bot] |
| 2026-12-21 | [fix(rust): keep fractional measurements from merging unrelated story …](https://github.com/mvanhorn/last30days-skill/commit/b55cfb5d8fa1c29ec5584e832ed6c9a4c3b76dfd) | mvanhorn |
| 2026-12-21 | [fix(core): explain a direct launch instead of showing an empty consol…](https://github.com/mvanhorn/last30days-skill/commit/5662c1421571025d22b8e18b51afb9251165ad07) | guinhoshuto |
| 2026-12-21 | [fix(trendshift): date live snapshots in UTC so east-of-UTC runs keep …](https://github.com/mvanhorn/last30days-skill/commit/b41b0e0f551b9be12e6f46f53000ae5b84255a5f) | SuperMarioYL |
| 2026-12-21 | [fix: keep missing Instagram and TikTok counts distinct from zero (#2004)](https://github.com/mvanhorn/last30days-skill/commit/25107895503fe20ef3226d4b9a8d5a52accb0654) | mvanhorn |

[See all commits ↗](https://github.com/mvanhorn/last30days-skill/commits)

## ⬇️ Get it

```bash
git clone https://github.com/mvanhorn/last30days-skill.git
```
