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
| ⭐ **Stars** | 11.5k |
| 🍴 **Forks** | 1.6k |
| 🐞 **Open issues + PRs** | [2](https://github.com/AgriciDaniel/claude-ads/issues) |
| 💻 **Languages** | Python 89% · JavaScript 6% · TypeScript 3% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `claude-code-skill` `ai-marketing` `ai` `marketing-automation` `open-source` `agent-skills` `google-ads` `meta-ads` `paid-advertising` `ppc` |
| 🕒 **Last activity** | 2026-12-02 (yesterday) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v3.0.0](https://github.com/AgriciDaniel/claude-ads/releases/tag/v3.0.0) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 6.8 MB |
| 🌐 **Website** | skool.com/ai-marketing-hub-pro |

## 📦 Recent releases

### [v3.0.0](https://github.com/AgriciDaniel/claude-ads/releases/tag/v3.0.0) — Paid Ads 3.0.0
<sub>2026-12-01 · yesterday</sub>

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
<sub>2026-09-10 · 2mo ago</sub>

> **Claude Ads v2.0.2**
> This update improves installation guidance, report safety, platform evidence, and release validation.
> - Adds Google Search/DSA overlap and duplicate-keyword checks based on account routing evidence.
> - Makes Meta planning and creative workflows distinguish account, Pixel, and conversion cold starts.
> - Corrects Microsoft native-export conversion mapping to ConversionsQualified.
> - Escapes untrusted PDF report text and captions.
> …

### [v2.0.1](https://github.com/AgriciDaniel/claude-ads/releases/tag/v2.0.1) — v2.0.1: public mirror release
<sub>2026-07-13 · 4mo ago</sub>

> Claude Ads v2 goes public. This is a documentation and metadata patch on top of [v2.0.0](https://github.com/AgriciDaniel/claude-ads/releases/tag/v2.0.0), adapting the release surface for the public repository. No code-contract, scoring, catalog, or behavior changes.
> **Changed**
> - User-facing repository links (README install paths, `SUPPORT.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, issue templates, `CITATION.cff`, plugin and marketplace manifests) now point to this public repository, so installation, issues, discussions, and private vulnerability reporting work without AI-Marketing-Hub org access.
> - Installer default clone source (`install.sh`, `install.ps1`) retargeted to this repository.
> - PDF report footer and page-fetch User-Agent contact URL now reference this repository.
> - README documents the dual-distribution model and the native Claude Code plugin flow.
> …

### [v2.0.0](https://github.com/AgriciDaniel/claude-ads/releases/tag/v2.0.0) — v2.0.0: 12-platform paid-media operating skill
<sub>2026-07-13 · 4mo ago</sub>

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
| 2026-12-02 | [Merge pull request #100 from AgriciDaniel/dependabot/github_actions/a…](https://github.com/AgriciDaniel/claude-ads/commit/660b53340df3a0fb58347d3b4ea5bd4feff3145b) | AgriciDaniel |
| 2026-12-01 | [build(deps): bump the actions-minor-patch group across 1 directory wi…](https://github.com/AgriciDaniel/claude-ads/commit/4f3d3c58a449be3be47d183a846f396b7de483cf) | dependabot[bot] |
| 2026-12-01 | [Merge pull request #103 from AgriciDaniel/feat/v3.0.0-upgrade](https://github.com/AgriciDaniel/claude-ads/commit/dcb2de5c44cc9b46439b5c5216dc0e08735600d1) | AgriciDaniel |
| 2026-12-01 | [release review fixes: Windows junction tests, archived mirror, bash 3…](https://github.com/AgriciDaniel/claude-ads/commit/9832c96008db55d4deb6b22b2a38faa003231c35) | AgriciDaniel |
| 2026-12-01 | [test: run the os-release install hint test on Linux only](https://github.com/AgriciDaniel/claude-ads/commit/7403e570be414e5fb6bed00d78dda179f2f17b11) | AgriciDaniel |
| 2026-12-01 | [fix(installer): accept Python 3.11/3.12 Windows venv launchers](https://github.com/AgriciDaniel/claude-ads/commit/6d57f1f687ab8ac5007a755864c3755e9f5f4416) | AgriciDaniel |
| 2026-12-01 | [fix(ci): Windows elevated-admin owner check, real PS 5.1 round trip, …](https://github.com/AgriciDaniel/claude-ads/commit/1d6fee9eefb2f6149a19cf424f53f30499dcbeca) | AgriciDaniel |
| 2026-12-01 | [release: Paid Ads 3.0.0 (claude-ads renamed to paid-ads)](https://github.com/AgriciDaniel/claude-ads/commit/1f637284862e4a33eb35b373bde196ac46685bb5) | AgriciDaniel |
| 2026-10-17 | [Merge pull request #96 from AgriciDaniel/claude/ci-speed](https://github.com/AgriciDaniel/claude-ads/commit/fc3908e786c318776df89a3a098333da377364be) | AgriciDaniel |
| 2026-10-17 | [chore(deps): group action updates and stop routine pip bumps](https://github.com/AgriciDaniel/claude-ads/commit/73428b8d35e035bafc8a38513e9bb620898a2452) | AgriciDaniel |

[See all commits ↗](https://github.com/AgriciDaniel/claude-ads/commits)

## ⬇️ Get it

```bash
git clone https://github.com/AgriciDaniel/claude-ads.git
```
