# google-gemini/gemini-cli

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/google-gemini/gemini-cli)

> An open-source AI agent that brings the power of Gemini directly into your terminal.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Google's open-source terminal agent for Gemini models |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 110.5k |
| 🍴 **Forks** | 15.3k |
| 🐞 **Open issues + PRs** | [962](https://github.com/google-gemini/gemini-cli/issues) |
| 💻 **Languages** | TypeScript 97% · JavaScript 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `gemini` `gemini-api` `ai` `ai-agents` `cli` `mcp-client` `mcp-server` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2025-04-17 |
| 📦 **Latest release** | [v0.74.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.1) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 104.6 MB |
| 🌐 **Website** | https://geminicli.com |

## 📦 Recent releases

### [v0.76.0-nightly.20261230.g4b0312ccb](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261230.g4b0312ccb) — Release v0.76.0-nightly.20261230.g4b0312ccb _(pre-release)_
<sub>2026-12-31 · today</sub>

> **What's Changed**
> * fix(cli): synchronize initial IDE trust before evaluating workspace trust by @tadipavan in https://github.com/google-gemini/gemini-cli/pull/30890
> * fix(core): harden local subagent execution and improve failure feedback by @diegogodinezr in https://github.com/google-gemini/gemini-cli/pull/30851
> * fix(sandbox): apply folder trust to project sandbox files and adjust launch defaults by @luisfelipe-alt in https://github.com/google-gemini/gemini-cli/pull/30917
> * fix(build): clear bundle/ before esbuild by @msuozzo in https://github.com/google-gemini/gemini-cli/pull/30978
> * ci(workflows): harden chained E2E workflow context validation, permissions, and fork gating by @jvargassanchez-dot in https://github.com/google-gemini/gemini-cli/pull/30995
> …

### [v0.76.0-nightly.20261218.gd2cc59adf](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261218.gd2cc59adf) — Release v0.76.0-nightly.20261218.gd2cc59adf _(pre-release)_
<sub>2026-12-18 · 13d ago</sub>

> **What's Changed**
> * fix(core): fail fast on MCP discovery error and separate discovery timeout by @urielefrenvirtusa in https://github.com/google-gemini/gemini-cli/pull/30835
> * fix(core): enforce tool output byte cap on JSON-escaped UTF-8 length by @ssabat94 in https://github.com/google-gemini/gemini-cli/pull/30893
> * fix(core): honor settings.json overrides for Browser Agent by @duvanka-prasad in https://github.com/google-gemini/gemini-cli/pull/30894
> * fix(cli): handle registry ports when deriving sandbox container names by @luisfelipe-alt in https://github.com/google-gemini/gemini-cli/pull/30909
> **Full Changelog**: https://github.com/google-gemini/gemini-cli/compare/v0.76.0-nightly.20261217.g34a994f4e...v0.76.0-nightly.20261218.gd2cc59adf

### [v0.75.0-preview.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-preview.1) — Release v0.75.0-preview.1 _(pre-release)_
<sub>2026-12-17 · 13d ago</sub>

> **What's Changed**
> * fix(patch): cherry-pick 34a994f to release/v0.75.0-preview.0-pr-30864 to patch version v0.75.0-preview.0 and create version 0.75.0-preview.1 by @gemini-cli-robot in https://github.com/google-gemini/gemini-cli/pull/30907
> **Full Changelog**: https://github.com/google-gemini/gemini-cli/compare/v0.75.0-preview.0...v0.75.0-preview.1

### [v0.74.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.1) — Release v0.74.1
<sub>2026-12-17 · 13d ago</sub>

> **What's Changed**
> * fix(patch): cherry-pick 34a994f to release/v0.74.0-pr-30864 to patch version v0.74.0 and create version 0.74.1 by @gemini-cli-robot in https://github.com/google-gemini/gemini-cli/pull/30908
> **Full Changelog**: https://github.com/google-gemini/gemini-cli/compare/v0.74.0...v0.74.1

### [v0.76.0-nightly.20261217.g34a994f4e](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261217.g34a994f4e) — Release v0.76.0-nightly.20261217.g34a994f4e _(pre-release)_
<sub>2026-12-17 · 14d ago</sub>

> **What's Changed**
> * fix(core): make older tool response collapsing idempotent and batch-gated by @whosedream in https://github.com/google-gemini/gemini-cli/pull/30597
> * fix(ci): scope linter cache by runtime and ignore .gemini-linters by @DavidAPierce in https://github.com/google-gemini/gemini-cli/pull/30871
> * fix(core): fail closed on unclosed untrusted_context tags and preserve delimiters on truncation by @ssabat94 in https://github.com/google-gemini/gemini-cli/pull/30870
> * fix(core,cli): add directory content signatures and filter CLI-managed files during extension copy by @duvanka-prasad in https://github.com/google-gemini/gemini-cli/pull/30864
> **New Contributors**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [fix(core): handle ANSI-C quoting and parsed substitutions in shell po…](https://github.com/google-gemini/gemini-cli/commit/4b0312ccb8e66991d2d927894b1baf2eaf4c3268) | luisfelipe-alt |
| 2026-12-30 | [fix(core): prevent headless exit_plan_mode from escalating to YOLO (#…](https://github.com/google-gemini/gemini-cli/commit/1d1e2a8ec4a3f062042beefc1992f8150b894a7b) | diegogodinezr |
| 2026-12-29 | [ci: migrate npm publishing workflow to OSS Exit Gate (#31018)](https://github.com/google-gemini/gemini-cli/commit/d27a9316881a8e3d9d63bdfc8576422b0cd0a9d1) | zarturod |
| 2026-12-24 | [fix(core): prevent out-of-workspace shell file reads without confirma…](https://github.com/google-gemini/gemini-cli/commit/65067659da4db7a7f354379b7aa118b3cf2b749a) | diegogodinezr |
| 2026-12-22 | [ci(workflows): harden chained E2E workflow context validation, permis…](https://github.com/google-gemini/gemini-cli/commit/2c4e541ce7e0b0b01800f46a6c64c35a4c316979) | jvargassanchez-dot |
| 2026-12-21 | [fix(build): clear bundle/ before esbuild (#30978)](https://github.com/google-gemini/gemini-cli/commit/153967b395520a79fb9c1839eaa47c0fb73764c0) | msuozzo |
| 2026-12-18 | [fix(sandbox): apply folder trust to project sandbox files and adjust …](https://github.com/google-gemini/gemini-cli/commit/84cf74b131c2fce9c57d6f7aa7fff2602149b146) | luisfelipe-alt |
| 2026-12-18 | [fix(core): harden local subagent execution and improve failure feedba…](https://github.com/google-gemini/gemini-cli/commit/053ce2762f7660e4a00de481240032db2a8efdd1) | diegogodinezr |
| 2026-12-18 | [fix(cli): synchronize initial IDE trust before evaluating workspace t…](https://github.com/google-gemini/gemini-cli/commit/a962e1e8aa96372ebf702478e4b6f6f706892a2d) | tadipavan |
| 2026-12-17 | [fix(cli): handle registry ports when deriving sandbox container names…](https://github.com/google-gemini/gemini-cli/commit/d2cc59adf56107c77deb2bf633a1d4e4886e954a) | luisfelipe-alt |

[See all commits ↗](https://github.com/google-gemini/gemini-cli/commits)

## ⬇️ Get it

```bash
git clone https://github.com/google-gemini/gemini-cli.git
```
