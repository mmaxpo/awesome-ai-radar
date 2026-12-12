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
| ⭐ **Stars** | 66.0k |
| 🍴 **Forks** | 9.8k |
| 🐞 **Open issues + PRs** | [26](https://github.com/coreyhaines31/marketingskills/issues) |
| 💻 **Languages** | JavaScript 95% · Python 3% · HTML 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude` `codex` `marketing` `agent-skills` `ai-agents` `ai-seo` `claude-code` `claude-code-plugin` `claude-skills` `content-marketing` `conversion-rate-optimization` `copywriting` `cursor` `email-marketing` `generative-engine-optimization` `growth-marketing` `marketing-automation` `saas-marketing` `seo` `skill-md` |
| 🕒 **Last activity** | 2026-12-11 (yesterday) |
| 📅 **Created** | 2026-01-15 |
| 📦 **Latest release** | [v2.14.59](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.59) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 8.4 MB |
| 🌐 **Website** | https://marketing-skills.com |

## 📦 Recent releases

### [v2.14.59](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.59) — v2.14.59 — Small fixes from the roadmap triage.
<sub>2026-12-11 · yesterday</sub>

> Small fixes from the roadmap triage.
> - **seo-audit** (2.3.0 → 2.3.1): the detailed checks moved into `technical-seo.md`, `on-page-and-content.md`, and an audit checklist in `international-seo.md`, and a Reference Routing table opens the skill (#406, #1064). SKILL.md went from 499 to 219 lines; no instructions were dropped.
> - **ai-seo** (2.14.0 → 2.14.1): "How AI Search Works" moved to `how-ai-search-works.md` with a routing row, and long references got contents lists (#1064). SKILL.md went from 499 to 442 lines.
> - **analytics** (2.3.1 → 2.3.2), **onboarding** (2.0.7 → 2.0.8), **signup** (2.0.3 → 2.0.4): a check that says which step to go back to when the work fails verification (#1064). **content-strategy** (2.1.8 → 2.1.9) and **cro** (2.2.0 → 2.2.1): contents lists on long references.
> - **attribution** (1.2.0 → 1.2.1): normalize currency, time zone, IDs, and status names before comparing sources; every number carries its source and date range; the readout table gains delta and tolerance columns (#1018).
> - **ads** (2.8.1 → 2.8.2) and **ab-testing** (2.0.8 → 2.0.9): dated Meta change checks (product browsing on existing ads, website promo codes, Product showcase on API-built ads, Threads placements), framed as "audit every new default", and platform-setting changes logged as test confounds (#932).
> …

### [v2.14.58](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.58) — v2.14.58 — Tools registry batch: 18 new integration guides, most written by the …
<sub>2026-12-11 · yesterday</sub>

> Tools registry batch: 18 new integration guides, most written by the tools' makers and edited for neutrality. No skill changes. Each contributor's commits are merged as they wrote them; edits from review are in the last commit.
> - **Competitive intelligence**: ABWatcher, other brands' A/B tests and testing tools (#1179 by @karamanbk); Tapline, YouTube replay heatmaps, with a CLI (#1167 by @bibbycodes).
> - **Social**: Tublish (#1161 by @EitanArbel) and Publora (#1068 by @publora-team) for scheduling; DataXAPI for Chinese platforms' keyword indexes and creator marketplaces (#1020 by @data-x-api).
> - **Creators and events**: hiCreator for finding and vetting creators (#1099 by @Archivev); Attendir and a new Event Promotion category (#1027 by @vladrian).
> - **Ads**: AdKit, campaign management and reporting with changes saved as drafts (#1087 by @jeannen).
> - **SEO and links**: The SEO Agent (#1135 by @jeremy665); SaaSCity's directory dataset (#1078 by @best-directories); WeCookFlow guest post price comparison (#1034 by @WeCookHub); SearchApi live result pages, with a CLI (#1022 by @gabsferreira).
> …

### [v2.14.57](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.57) — v2.14.57 — Community batch. Each contributor's commits are merged as they wrote …
<sub>2026-12-11 · yesterday</sub>

> Community batch. Each contributor's commits are merged as they wrote them; version numbers and the follow-ups noted below were added on top.
> - **conversion-tracking** (1.0.6 → 1.1.0): setup paths for Google Ads call conversions, from calls from ads to website call conversions, with a table for choosing among the five ways to track calls and an expanded call-tracking failure catalog (#1026 by @flipcyde101, from #985). Follow-ups: click-to-call links need a `phone_conversion_callback` to swap the dialled number, current UI labels, the call-asset and one-number-per-page requirements, and Google's own call upload import.
> - **ai-seo** (2.13.2 → 2.14.0): a fact-consistency check for your own pages, docs, and site chat (#1038 by @omergotlieb), and a `check-ai-crawlers.mjs` script that reads robots.txt per AI crawler and probes for CDN blocks (#1025 by @flipcyde101, from #987). Follow-ups: robots.txt wildcards are matched without a regex, so a hostile file can't freeze the script; blank lines no longer drop rules; CR-only line endings parse; the probe's IP caveat and the 4xx/5xx robots.txt rule are stated.
> - **cro** (2.1.0 → 2.2.0) and **product-marketing** (2.3.0 → 2.4.0): a phone-first check, and an optional per-brand folder for agencies' product marketing context (#1025). CONTRIBUTING.md asks skill outputs to lead with the deliverable and end with sources and assumptions.
> - **video** (2.4.7 → 2.4.8): after a recorded action, check that its visible result is readable in the final MP4 (#1062 by @ABO3SKRALMASAOODI). The link to the author's paid tool was removed.
> - **image** (2.0.8 → 2.0.9): options for Chinese social formats such as multi-page Xiaohongshu posts and WeChat covers (#1037 by @fan-look). The branch sits after the text question, lists tools neutrally, and points to the social skill's Chinese platforms reference.
> …

### [v2.14.56](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.56) — v2.14.56 — Community fixes batch. Each contributor's commits are merged as they …
<sub>2026-12-11 · yesterday</sub>

> Community fixes batch. Each contributor's commits are merged as they wrote them; version numbers and the small follow-ups below were added on top.
> - **cold-email** (2.3.1 → 2.3.2): a positive-reply draft takes meeting times and the booking link only from the sender's real calendar; without one it uses placeholders or asks, instead of inventing slots (#1108 by @es-77, fixes #1095). Eval 9 now expects that, and eval 12 covers a positive reply with no calendar.
> - **churn-prevention** (2.0.7 → 2.0.8): customer-facing drafts offer discounts, pauses, credits, or downgrades only when the business approved them, keep cancellation steps available, and leave out dunning consequences that can't be verified (#1101 by @Golden007-prog, fixes #1096).
> - **onboarding** (2.0.6 → 2.0.7): replaced the unsupported "+40% completion" endowed-progress figure with the study's actual result, 34% vs 19% redemption (#1081 by @benperry6, fixes #1082).
> - **referrals** (2.2.7 → 2.2.8): how to check that an existing partner link still credits the partner, with PartnerStack's parameters as the example (#1083 by @benperry6, fixes #1084).
> - **seo-audit** (2.2.13 → 2.3.0): a headless Lighthouse CLI fallback when PageSpeed Insights is unavailable, and sitemap status checks with at least one URL per page template (#1086 by @ecryptoguru, fixes #1074).
> …

### [v2.14.55](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.55) — v2.14.55 — reverse-engineer-marketing (1.2.1 → 1.2.2): scripts/teardown.mjs drop…
<sub>2026-12-11 · yesterday</sub>

> - **reverse-engineer-marketing** (1.2.1 → 1.2.2): `scripts/teardown.mjs` drops `Authorization` and cookie headers when a redirect leaves the original origin, so the GitHub token only goes to GitHub. Fixes the six CodeQL alerts in #1162: script and style blocks now end on tags like `</script >`, HTML entities are decoded once (`&amp;lt;` stays `&lt;`), and only a leading `%40` is unescaped in npm package names.
> - **aso** (2.1.0 → 2.1.1): the Apple keyword field is 100 characters per localization, as App Store Connect enforces, not 100 bytes, so CJK and Arabic listings get the full field (#1159).
> - **ai-seo** (2.13.1 → 2.13.2): replaced a Something Inc. link that a security scanner flagged with an inline, credited summary of its findings (#1180).
> - **README**: `CLAUDE.md` is now a regular file that imports `AGENTS.md` instead of a symlink, so GitHub's release source archive has no symlinks, and the Claude install steps say to upload the per-skill ZIPs, not that archive (#1098).
> **Skill ZIP assets**
> Complete source catalog: 53 skills.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [Merge pull request #1190 from ivanmalagon/docs/omnia-guide-update](https://github.com/coreyhaines31/marketingskills/commit/64d38bd2457a813a7c8db1f2f7d0a0cd87bdecb1) | coreyhaines31 |
| 2026-12-11 | [docs(omnia): clarify guide references and impact checks](https://github.com/coreyhaines31/marketingskills/commit/9d5182f0692ec5f672db29beab0dce2ae831b373) | coreyhaines31 |
| 2026-12-11 | [docs(omnia): update the guide for Projects and assistant setup](https://github.com/coreyhaines31/marketingskills/commit/e1fa8808c42eea569b5551677d929d0e0fc82a2f) | ivanmalagon |
| 2026-12-11 | [Merge pull request #1188 from coreyhaines31/fix/small-fixes-2.14.59](https://github.com/coreyhaines31/marketingskills/commit/0e8a5183e8c9837db26a5645cdb536912c548ceb) | coreyhaines31 |
| 2026-12-11 | [fix: small fixes from roadmap triage (2.14.59)](https://github.com/coreyhaines31/marketingskills/commit/d9fcfab83f6fe2dc3e365f8bb1466b010316518f) | ampagent |
| 2026-12-11 | [Merge pull request #1184 from coreyhaines31/fix/vendor-guides-2.14.58](https://github.com/coreyhaines31/marketingskills/commit/3b9894c64bacef124cd04f669646bfce97afcf7c) | coreyhaines31 |
| 2026-12-11 | [chore: release vendor integration guides as 2.14.58](https://github.com/coreyhaines31/marketingskills/commit/9db29e94e738d647505085c3b51a2d658b213d15) | ampagent |
| 2026-12-11 | [Merge PR #1020 into community batch](https://github.com/coreyhaines31/marketingskills/commit/a5c4686b2a5326f10a8ec463c5abe60c0fdaf80c) | ampagent |
| 2026-12-11 | [Merge PR #1021 into community batch](https://github.com/coreyhaines31/marketingskills/commit/321e2c8c4c42a6facf03bb14d60a8f1469742125) | ampagent |
| 2026-12-11 | [Merge PR #1022 into community batch](https://github.com/coreyhaines31/marketingskills/commit/58b841ee8577cf0d6e33a02c6977e72bed35c269) | ampagent |

[See all commits ↗](https://github.com/coreyhaines31/marketingskills/commits)

## ⬇️ Get it

```bash
git clone https://github.com/coreyhaines31/marketingskills.git
```
