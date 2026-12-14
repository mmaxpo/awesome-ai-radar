# AgriciDaniel/claude-ads

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/AgriciDaniel/claude-ads)

> Claude-first paid-media operations skill for Claude Code across 12 ad platforms (Google, Meta, YouTube, LinkedIn, TikTok, Microsoft, Apple, Amazon, Reddit, Pinterest, Snapchat, X): source-grounded audits, deterministic findings and evidence coverage, versioned JSON reports, and capability-gated account changes.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Claude Code skill for paid-ads work across 12 ad platforms |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 11.8k |
| 🍴 **Forks** | 1.7k |
| 🐞 **Open issues + PRs** | [2](https://github.com/AgriciDaniel/claude-ads/issues) |
| 💻 **Languages** | Python 90% · JavaScript 6% · TypeScript 3% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `claude-code-skill` `ai-marketing` `ai` `marketing-automation` `open-source` `agent-skills` `google-ads` `meta-ads` `paid-advertising` `ppc` |
| 🕒 **Last activity** | 2026-12-13 (yesterday) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v3.0.0](https://github.com/AgriciDaniel/claude-ads/releases/tag/v3.0.0) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 7.0 MB |
| 🌐 **Website** | skool.com/ai-marketing-hub-pro |

## 📦 Recent releases

### [v3.0.0](https://github.com/AgriciDaniel/claude-ads/releases/tag/v3.0.0) — Paid Ads 3.0.0
<sub>2026-12-01 · 12d ago</sub>

> Claude Ads is now **Paid Ads**. The Claude Code plugin is renamed from `claude-ads` to `paid-ads`, in the same `ai-marketing-hub-claude-ads` marketplace.
> **Install**
> ```bash
> claude plugin marketplace add AgriciDaniel/claude-ads
> claude plugin install paid-ads@ai-marketing-hub-claude-ads
> ```
> …

### [v2.1.0](https://github.com/AgriciDaniel/claude-ads/releases/tag/v2.1.0) — v2.1.0: Cockpit companion, routing, evidence and installer updates
<sub>2026-10-16 · 1mo ago</sub>

> **Claude Ads v2.1.0**
> This update adds the optional Cockpit companion, sharper command routing, fresher platform evidence, safer installers, and a plain-language README.
> - **Claude Ads Cockpit (optional, off by default).** A local workbench that opens next to Claude Code and shows a finished audit at a glance: how much of the audit could be judged, a meter per platform and per topic, and what to fix first. Open a check to read what was seen, what it means, and what to do. It also covers input files, comparison with an earlier run, and report receipts. Every screen fits the pane without scrolling. It never writes to ad accounts. Try it with the synthetic demo: `/ads-cockpit demo`.
> - **Routing.** Every `/ads` command maps to one named skill, each contested trigger phrase has one owner, and the copy, strategy, and format agents are read-only.
> - **Current evidence.** Platform references and ledgers were refreshed on 12 and 16 October 2026, including Microsoft SOAP support through 31 January 2027, Google Smart Campaigns, Reddit lead forms, the LinkedIn API schedule, Apple, Meta, Pinterest, and EU AI Act timing.
> - **Installers.** Temporary directories are cleaned up on every exit path, `--ref` (`-Ref` in PowerShell) pins a git install to an exact commit and fails closed, and `install.sh --source=git` no longer refuses its own clone on macOS.
> …

### [v2.0.2](https://github.com/AgriciDaniel/claude-ads/releases/tag/v2.0.2) — v2.0.2: report safety, platform fixes, and installer improvements
<sub>2026-09-10 · 3mo ago</sub>

> **Claude Ads v2.0.2**
> This update improves installation guidance, report safety, platform evidence, and release validation.
> - Adds Google Search/DSA overlap and duplicate-keyword checks based on account routing evidence.
> - Makes Meta planning and creative workflows distinguish account, Pixel, and conversion cold starts.
> - Corrects Microsoft native-export conversion mapping to ConversionsQualified.
> - Escapes untrusted PDF report text and captions.
> …

### [v2.0.1](https://github.com/AgriciDaniel/claude-ads/releases/tag/v2.0.1) — v2.0.1: public mirror release
<sub>2026-07-13 · 5mo ago</sub>

> Claude Ads v2 goes public. This is a documentation and metadata patch on top of [v2.0.0](https://github.com/AgriciDaniel/claude-ads/releases/tag/v2.0.0), adapting the release surface for the public repository. No code-contract, scoring, catalog, or behavior changes.
> **Changed**
> - User-facing repository links (README install paths, `SUPPORT.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, issue templates, `CITATION.cff`, plugin and marketplace manifests) now point to this public repository, so installation, issues, discussions, and private vulnerability reporting work without AI-Marketing-Hub org access.
> - Installer default clone source (`install.sh`, `install.ps1`) retargeted to this repository.
> - PDF report footer and page-fetch User-Agent contact URL now reference this repository.
> - README documents the dual-distribution model and the native Claude Code plugin flow.
> …

### [v2.0.0](https://github.com/AgriciDaniel/claude-ads/releases/tag/v2.0.0) — v2.0.0: 12-platform paid-media operating skill
<sub>2026-07-13 · 5mo ago</sub>

> Major architecture release: professional paid-media operations across 12 advertising platforms, source-grounded and safe by default.
> **Highlights**
> - One skill covering Google, Meta, YouTube, LinkedIn, TikTok, Microsoft, Apple, Amazon, Reddit, Pinterest, Snapchat, and X.
> - Read-only by default; account mutations require preview, approval, idempotency, verification, and rollback.
> - Every platform claim ties to a dated source via the source and claim ledgers.
> **Added**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [Merge pull request #110 from AgriciDaniel/claude/credit-47-performanc…](https://github.com/AgriciDaniel/claude-ads/commit/c2b4bd3f2194a4d8de8b9f015d9806b0cb71f9e8) | AgriciDaniel |
| 2026-12-13 | [Merge remote-tracking branch 'origin/main' into claude/credit-47-perf…](https://github.com/AgriciDaniel/claude-ads/commit/f37987b0d07e07c8318c8847846cdaae013bc1dc) | claude |
| 2026-12-13 | [Merge pull request #108 from AgriciDaniel/claude/fix-105-macos-pdf](https://github.com/AgriciDaniel/claude-ads/commit/f47269c89e1893330938a4208f2643698738580d) | AgriciDaniel |
| 2026-12-13 | [Merge remote-tracking branch 'origin/main' into claude/fix-105-macos-pdf](https://github.com/AgriciDaniel/claude-ads/commit/94fe8f0a01de8f839e7e6503f2094c1d3f846b69) | claude |
| 2026-12-13 | [Merge pull request #109 from AgriciDaniel/claude/port-atlas-provider-60](https://github.com/AgriciDaniel/claude-ads/commit/bd821a40a9f05e768a07943e48117e52bb068c33) | AgriciDaniel |
| 2026-12-13 | [Merge remote-tracking branch 'origin/main' into claude/port-atlas-pro…](https://github.com/AgriciDaniel/claude-ads/commit/6eec8bffd0f26355e63fc0df29cbf7de6109e250) | claude |
| 2026-12-13 | [Merge pull request #107 from AgriciDaniel/claude/fix-106-ledger-refresh](https://github.com/AgriciDaniel/claude-ads/commit/b35fb34078e2c8a8e973b3910870c6471c17406f) | AgriciDaniel |
| 2026-12-12 | [Name the terminal Atlas statuses in the claim and reflow the credit](https://github.com/AgriciDaniel/claude-ads/commit/95c773d3dc6be4997c7a0c7613a423296175b0a9) | claude |
| 2026-12-12 | [Merge branch 'claude/fix-106-ledger-refresh' into claude/port-atlas-p…](https://github.com/AgriciDaniel/claude-ads/commit/ffa9bacb8e7e0f9f5a90cd30068023a1f3ba6afb) | claude |
| 2026-12-12 | [State the disputed DSA upgrade target in the claim itself](https://github.com/AgriciDaniel/claude-ads/commit/54a11608399795a58fe513c2c078305ade333c9a) | claude |

[See all commits ↗](https://github.com/AgriciDaniel/claude-ads/commits)

## ⬇️ Get it

```bash
git clone https://github.com/AgriciDaniel/claude-ads.git
```
