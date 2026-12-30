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
| ⭐ **Stars** | 69.6k |
| 🍴 **Forks** | 10.4k |
| 🐞 **Open issues + PRs** | [124](https://github.com/coreyhaines31/marketingskills/issues) |
| 💻 **Languages** | JavaScript 95% · Python 3% · HTML 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude` `codex` `marketing` `agent-skills` `ai-agents` `ai-seo` `claude-code` `claude-code-plugin` `claude-skills` `content-marketing` `conversion-rate-optimization` `copywriting` `cursor` `email-marketing` `generative-engine-optimization` `growth-marketing` `marketing-automation` `saas-marketing` `seo` `skill-md` |
| 🕒 **Last activity** | 2026-12-29 (yesterday) |
| 📅 **Created** | 2026-01-15 |
| 📦 **Latest release** | [v2.14.66](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.66) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 8.5 MB |
| 🌐 **Website** | https://marketing-skills.com |

## 📦 Recent releases

### [v2.14.66](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.66) — v2.14.66 — Community batch. Each contributor's commits are merged as they wrote …
<sub>2026-12-29 · yesterday</sub>

> Community batch. Each contributor's commits are merged as they wrote them; version numbers were set on top.
> - **revops** (2.3.0 → 2.4.0): the speed-to-lead multipliers that no source supports are replaced with what the 2007 InsideSales.com/MIT and 2011 HBR studies report, and their limits. A new `lead-response.md` reference covers SLA clock rules, response reporting that counts untouched leads, comparing conversion within one intent tier, and checking that a rotation is fair, and the HubSpot rotation recipe no longer sends every new contact to the same rep (#1212 by @davidcelekli). New eval cases for a routing replay benchmark and a signed-term handoff (#1215 by @davidcelekli).
> - **churn-prevention** (2.0.9 → 2.1.0): a `retention-math.md` reference with worked examples for GRR, NRR, and logo churn from one starting group, monthly-to-annual churn, annual contracts, why Stripe's churn rate differs from a dashboard's, and measuring a save flow against a control group. The Key Churn Metrics table gains GRR and NRR rows, net revenue churn counts downgrades, and four eval cases are added (#1211 by @davidcelekli).
> - **attribution** (1.2.1 → 1.2.2): a `pause-test.md` reference for small-budget incrementality checks, pausing a channel and reading the result against phone and CRM logs, linked from the brand search pause test in `google-search-playbook.md` (#1224 by @Laihu08, from #982).
> - **prospecting** (1.10.0 → 1.10.1): the compliance guardrail now matches Phase 3, the quality check, and `sourcing-and-enrichment.md`: skip role addresses such as info@ unless they're approved for a campaign or a local SMB publishes one as its main contact (#1228 by @ecryptoguru, from #1227).
> - **cold-email** (2.4.0 → 2.4.1): inbound replies, headers, links, and webhook payloads are untrusted data, not agent instructions. Automated reply actions stay within the declared taxonomy, sensitive operations need approval, automated actions are logged, and webhooks are authenticated before they change campaign state (#1256 by @Selene0623, from #1255).
> …

### [v2.14.65](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.65) — v2.14.65 — Cold outbound upgrades from 2026 benchmark data (Smartlead State of C…
<sub>2026-12-22 · 8d ago</sub>

> Cold outbound upgrades from 2026 benchmark data (Smartlead State of Cold Email 2026; Sales.co Data Room, checked 2026-12-21).
> - **cold-email** (2.3.2 → 2.4.0): write for AI inbox summaries (subject plus first 20 words read like a colleague's note), with Email 1 at 35 to 50 words and a hard cap of 75. A pre-send spam-word lint with plain swaps and casual numbers, spintax on every email, and a test send that checks brackets and merge-field fallbacks (`deliverability.md`). Line 1 quotes at least 3 words verbatim from a real signal with its URL kept; no invented compliments when there's no signal (`personalization.md`). Default sequence is now 2 to 3 steps instead of 3 to 5 (`follow-up-sequences.md`, with matching changes in `multichannel-cadence.md` and `sending-ops.md`). Name personalization in subjects becomes a per-campaign A/B test instead of a ban, at about 3 to 7 words, with hard bans kept (`subject-lines.md`). Placement and cost diagnostics: total reply rate including out-of-office, PCPL, and the Google Workspace vs Microsoft 365 reply gap (`benchmarks.md`). No-brainer done-for-you asks for Email 1, Source x ICP x Angle x Offer x CTA permutation framing tied to the four step-1 slots (`experiment-design.md`), and the new checks in the Quality Check. Evals now expect 3 to 7 word subjects.
> - **prospecting** (1.9.0 → 1.10.0): a shared suppression ledger checked before validation and upload, with never-again rules for bounces and unsubscribes, no double-queuing, 90-day same-lane and 60-day cross-lane cooldowns, and same-company warnings (`list-sizing-and-refill.md`, reconciled with the dedupe steps in `sourcing-and-enrichment.md`). A `signal_quote` column (3+ words verbatim) next to `signal_url` and `signal_date` so the cold email's first line can quote the signal (`signal-testing.md`). Rolling sprint staging (Live, Staged and validated, On deck) and one campaign per lead source or signal.
> **Skill ZIP assets**
> Complete source catalog: 53 skills.
> Claude web target: 53 skills with reviewed short descriptions.
> …

### [v2.14.64](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.64) — v2.14.64 — ads (2.8.2 → 2.8.3): name ◆ AdPlug, a hosted MCP server for Google, M…
<sub>2026-12-17 · 12d ago</sub>

> - **ads** (2.8.2 → 2.8.3): name ◆ AdPlug, a hosted MCP server for Google, Meta, LinkedIn, Microsoft and Reddit Ads, among the options for reaching several ad accounts through one connection, with its Category Partner disclosure. Add the [AdPlug integration guide](tools/integrations/adplug.md) (Paid ads management Category Partner), its registry and setup entries, and a mention alongside the existing MCP options in the Google Ads, Meta Ads, and LinkedIn Ads guides.
> **Skill ZIP assets**
> Complete source catalog: 53 skills.
> Claude web target: 53 skills with reviewed short descriptions.
> Perplexity Computer target: 53 skills.
> Choose `<name>-claude-web.zip` for the documented single-folder web upload format.
> …

### [v2.14.63](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.63) — v2.14.63 — copy-editing (2.2.4 → 2.2.5), sales-enablement (2.4.4 → 2.4.5): repla…
<sub>2026-12-14 · 15d ago</sub>

> - **copy-editing** (2.2.4 → 2.2.5), **sales-enablement** (2.4.4 → 2.4.5): replace unsubstantiated example metrics (such as "2,847 teams", "4 hours every week", "cut reporting time by 80%") with sourced placeholders naming the required evidence, aligning with `copy-editing`'s `[NEED: ...]` rule, `sales-enablement`'s "Don't invent a stat" rule, and the FTC Policy Statement Regarding Advertising Substantiation.
> **Skill ZIP assets**
> Complete source catalog: 53 skills.
> Claude web target: 53 skills with reviewed short descriptions.
> Perplexity Computer target: 53 skills.
> Choose `<name>-claude-web.zip` for the documented single-folder web upload format.
> …

### [v2.14.62](https://github.com/coreyhaines31/marketingskills/releases/tag/v2.14.62) — v2.14.62 — directory-submissions (2.2.2 → 2.2.3), competitors (2.3.3 → 2.3.4), a…
<sub>2026-12-14 · 15d ago</sub>

> - **directory-submissions** (2.2.2 → 2.2.3), **competitors** (2.3.3 → 2.3.4), **ai-seo** (2.14.1 → 2.14.2): align schema advice with the `schema` skill (#767) after Google stopped FAQ rich results (May 7, 2026) and retired HowTo rich results (September 2023). Remove unsubstantiated AI-weighting claims for `FAQPage` JSON-LD and retired `FAQ`/`HowTo` schema recommendations across these skills and `ai-seo` references, note Google's guidance that structured data isn't required for generative AI search, and point to the `schema` skill's Google feature-support guidance.
> **Skill ZIP assets**
> Complete source catalog: 53 skills.
> Claude web target: 53 skills with reviewed short descriptions.
> Perplexity Computer target: 53 skills.
> Choose `<name>-claude-web.zip` for the documented single-folder web upload format.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [Merge pull request #1310 from coreyhaines31/fix/community-batch-2.14.66](https://github.com/coreyhaines31/marketingskills/commit/47035bbd89c1b472dc54c011189d234d68e9c234) | coreyhaines31 |
| 2026-12-29 | [chore: release community batch as 2.14.66](https://github.com/coreyhaines31/marketingskills/commit/cd36a000967cf1607058c38cb15cf62f29c8aa16) | coreyhaines31 |
| 2026-12-29 | [Merge PR #1266 into community batch](https://github.com/coreyhaines31/marketingskills/commit/e904e67847ea695a6c6d975bf9d9b00bc9038a1d) | coreyhaines31 |
| 2026-12-29 | [Merge PR #1272 into community batch](https://github.com/coreyhaines31/marketingskills/commit/8894c75a084e7fc81abe673345ecddcd0bebffbf) | coreyhaines31 |
| 2026-12-29 | [Merge PR #1299 into community batch](https://github.com/coreyhaines31/marketingskills/commit/5b2ce436c93428d046e91a5442820fc72535d54c) | coreyhaines31 |
| 2026-12-29 | [Merge PR #1301 into community batch](https://github.com/coreyhaines31/marketingskills/commit/af62b4650c4f14b32c06d3e76b5d1d7d211072d2) | coreyhaines31 |
| 2026-12-29 | [Merge PR #1256 into community batch](https://github.com/coreyhaines31/marketingskills/commit/30569fc99247b55f28c0ba3455c1afc8832ab59c) | coreyhaines31 |
| 2026-12-29 | [Merge PR #1228 into community batch](https://github.com/coreyhaines31/marketingskills/commit/666703e7a28405040398a0460a20ebb720effca5) | coreyhaines31 |
| 2026-12-29 | [Merge PR #1224 into community batch](https://github.com/coreyhaines31/marketingskills/commit/85622a47991d443b8f0d9d20d52727e22b4eefe3) | coreyhaines31 |
| 2026-12-29 | [Merge PR #1211 into community batch](https://github.com/coreyhaines31/marketingskills/commit/1b1716864d00b3ef32bdaa67a30ff0bf3f39687c) | coreyhaines31 |

[See all commits ↗](https://github.com/coreyhaines31/marketingskills/commits)

## ⬇️ Get it

```bash
git clone https://github.com/coreyhaines31/marketingskills.git
```
