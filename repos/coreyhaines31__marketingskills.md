# coreyhaines31/marketingskills

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/coreyhaines31/marketingskills)

> Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | agency |
| **Why it's worth a look** | Marketing skills for agents: CRO, copywriting, SEO, analytics |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 64.2k |
| 🍴 **Forks** | 9.5k |
| 🐞 **Open issues + PRs** | [105](https://github.com/coreyhaines31/marketingskills/issues) |
| 💻 **Languages** | JavaScript 94% · Python 3% · HTML 2% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude` `codex` `marketing` `agent-skills` `ai-agents` `ai-seo` `claude-code` `claude-code-plugin` `claude-skills` `content-marketing` `conversion-rate-optimization` `copywriting` `cursor` `email-marketing` `generative-engine-optimization` `growth-marketing` `marketing-automation` `saas-marketing` `seo` `skill-md` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2026-01-15 |
| 📦 **Latest release** | [v2.14.30](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.30) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 7.6 MB |
| 🌐 **Website** | https://marketing-skills.com |

## 📦 Recent releases

### [v2.14.30](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.30) — v2.14.30 — Rebrand: AIsa is now written AISA (all caps) across the README, partn…
<sub>2026-12-01 · 2d ago</sub>

> - Rebrand: AIsa is now written AISA (all caps) across the README, partner listing, registry, setup guide, integration guide, and `tools/aisa/` docs and evals. The `AIsa-team/agent-skills` GitHub path is unchanged.
> **Skill ZIP assets**
> Complete source catalog: 53 skills.
> Claude web target: 53 skills with reviewed short descriptions.
> Perplexity Computer target: 53 skills.
> Choose `<name>-claude-web.zip` for the documented single-folder web upload format.
> …

### [v2.14.29](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.29) — v2.14.29 — Updated the AIsa integration and quick start for schema discovery, fr…
<sub>2026-11-26 · 7d ago</sub>

> - Updated the AIsa integration and quick start for schema discovery, free `batch_quote`, and execution through `batch_use`.
> - Aligned account verification and five evaluation scenarios with the current MCP interface. Repaired documentation links and clarified the referring-domain comparison.
> **Skill ZIP assets**
> Complete source catalog: 53 skills.
> Claude web target: 53 skills with reviewed short descriptions.
> Perplexity Computer target: 53 skills.
> …

### [v2.14.28](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.28) — v2.14.28 — Three methods added to existing skills (#1048).
<sub>2026-11-23 · 10d ago</sub>

> Three methods added to existing skills (#1048).
> - **prospecting** (1.7.0 → 1.8.0): podcast appearances as a lead source. Episodes are indexed with speaker-labelled transcripts, so a search finds a named guest describing the problem you solve, in their own words. `references/signal-plays.md` covers three uses (find people describing the problem, research an account's leader, find the shows your buyers appear on) and five rules: check the air date, confirm who said it on the episode page, apply ICP fit, name the episode openly because they published it, and keep the reference to one line. A 90-day freshness window and a tools row are added. Eval 15 added.
> - **social** (2.6.0 → 2.6.1), **marketing-loops** (1.9.0 → 1.9.1): outlier posts are scored against the account's own median, split by platform and format, as a multiple of the baseline (1.5–2× mild, 2–5× strong, 5× or more huge), from at least 20 posts, with low confidence under 10. This replaces "for example 100K+ views" in the listening reference and the niche-outlier loop. Method adapted from ScrapeCreators' outlier-post-finder skill (MIT).
> - **customer-research** (2.0.8 → 2.0.9): a table for sorting a comment thread into questions, objections, complaints, confusion, requests, buying intent, debate, and praise before clustering, with two cautions: the top comments are not the representative ones, and commenters are an audience, not a list.
> **Skill ZIP assets**
> Complete source catalog: 53 skills.
> …

### [v2.14.27](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.27) — v2.14.27 — New tool access for app store, SEO audit, comment, and podcast data (…
<sub>2026-11-23 · 10d ago</sub>

> New tool access for app store, SEO audit, comment, and podcast data (#1048).
> - **aso** (2.0.6 → 2.1.0): a new section, With App Store Connect Access. For the user's own Apple app, an agent with the open-source App Store Connect CLI reads reviews by rating and country, the rating breakdown, Apple's review summaries, week-over-week numbers, and the exact listing text, always in read-only mode, in place of asking for an export. Review responses and metadata changes are drafted and sent only on approval. New guide: `tools/integrations/app-store-connect-cli.md`, plus an App Store category in the registry.
> - **seo-audit** (2.2.9 → 2.2.10): SEOmator joins Tools Referenced, an open-source audit CLI and local MCP server an agent or CI job can run free. Checks it couldn't run stay "not measured" in the report. New guide: `tools/integrations/seomator.md`. Its repository ships a skill also named `seo-audit`; the guide covers the CLI and MCP server only.
> - **ScrapeCreators guide**: comment and transcript endpoints, for mining what an audience asks and objects to. The wording is kept; lists of commenters are not.
> - **Firecrawl guide**: podcast transcripts through Alexandria (speaker-labelled, quotes with timestamps), with the documented request, credit costs, and the third-party terms step that needs the user.
> **Skill ZIP assets**
> …

### [v2.14.26](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.26) — v2.14.26 — prospecting (1.6.3 → 1.7.0): subprocessor and DPA pages as a prospect…
<sub>2026-11-23 · 10d ago</sub>

> - **prospecting** (1.6.3 → 1.7.0): subprocessor and DPA pages as a prospecting source (#1046). Companies publish the vendors that process their customers' data, so the page is a free, first-party record of part of the stack. `references/signal-plays.md` gains a section on three uses: finding accounts that name a given vendor (`"subprocessors" "<vendor>"`), qualifying an account before writing, and catching a vendor being added or dropped. It says where the pages live, and gives rules for the weak points: the list covers only vendors that touch customer data, absence proves nothing, names may be legal entities, and the lookup is never the opening line. The tools table, the tech-stack signal row, and `references/data-sources.md` list it. Eval 14 added.
> **Skill ZIP assets**
> Complete source catalog: 53 skills.
> Claude web target: 53 skills with reviewed short descriptions.
> Perplexity Computer target: 53 skills.
> Choose `<name>-claude-web.zip` for the documented single-folder web upload format.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [Rebrand AIsa to AISA (all-caps) (#1071)](https://github.com/coreyhaines31/marketingskills/commit/68882ca594fc09dccb6385118df4b06ded66a26e) | coreyhaines31 |
| 2026-12-01 | [Add SpecStream integration (#989)](https://github.com/coreyhaines31/marketingskills/commit/fa1f521a6dc768bdb618ff50bde94f4116970987) | Specstreamai |
| 2026-12-01 | [fix(exa): honor --text/--highlights/--summary false (#1032)](https://github.com/coreyhaines31/marketingskills/commit/30a5425548c16a8d908962cc77826dd66c7247b0) | thejesh23 |
| 2026-12-01 | [fix(google-ads): reject budget amounts parseFloat would misread (#1031)](https://github.com/coreyhaines31/marketingskills/commit/94db317223c59e47c8b5aab96db25225ac896074) | thejesh23 |
| 2026-12-01 | [fix(marketing-council, conversion-tracking): name files, not folders,…](https://github.com/coreyhaines31/marketingskills/commit/7adb17f2dbb9dee22efa51a47478f24da0633c2a) | benperry6 |
| 2026-12-01 | [Converly guide: update CLI setup steps and supported tools (#1093)](https://github.com/coreyhaines31/marketingskills/commit/bec11c35bf42fea46e4f3af375a36437c15ad3c8) | aaronbeashel |
| 2026-11-26 | [Merge pull request #1065 from lhymmEU/docs/aisa-mcp-quoting](https://github.com/coreyhaines31/marketingskills/commit/2bf95edb4ebd37198ab7fd18b99ba95c2145ec64) | coreyhaines31 |
| 2026-11-25 | [docs: fix AIsa MCP quoting and execution guidance](https://github.com/coreyhaines31/marketingskills/commit/f97ae59325a90e7f5e006c97f568f51c63c38e9e) | lhymmEU |
| 2026-11-23 | [Merge pull request #1050 from coreyhaines31/feature/1048-methods](https://github.com/coreyhaines31/marketingskills/commit/8fd2fcade2fd6629026e9dfe6d133b55b36968b9) | coreyhaines31 |
| 2026-11-23 | [Merge branch 'main' into feature/1048-methods](https://github.com/coreyhaines31/marketingskills/commit/3436288411ad04572058fe7776e617ffec74e1af) | coreyhaines31 |

[See all commits ↗](https://github.com/coreyhaines31/marketingskills/commits)

## ⬇️ Get it

```bash
git clone https://github.com/coreyhaines31/marketingskills.git
```
