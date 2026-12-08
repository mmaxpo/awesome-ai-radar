# openai/codex-security

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/openai/codex-security)

> OpenAI's Codex Security CLI and TypeScript SDK for finding, validating, and fixing security vulnerabilities. npm: https://www.npmjs.com/package/@openai/codex-security

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🛡 Security & OSINT |
| **Project** | — |
| **Why it's worth a look** | OpenAI's CLI/SDK to find, validate and fix security vulnerabilities |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 14.6k |
| 🍴 **Forks** | 1.2k |
| 🐞 **Open issues + PRs** | [285](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 75% · Python 21% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.12.1](https://github.com/openai/codex-security/releases/tag/action-v0.12.1) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 104.2 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.12.1](https://github.com/openai/codex-security/releases/tag/action-v0.12.1) — Codex Security GitHub Action 0.12.1
<sub>2026-12-03 · 5d ago</sub>

> GitHub Action for [Codex Security 0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1).
> Installs `@openai/codex-security@0.12.1`.
> ```yaml
> uses: openai/codex-security@2e6d19b5bebe2a1181e33976a07bbd8ceedba197 # action-v0.12.1
> ```

### [npm-v0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1) — Codex Security 0.12.1
<sub>2026-12-03 · 5d ago</sub>

> **Highlights**
> - New OpenAI scans again default to `gpt-5.6-sol` with `xhigh` reasoning effort in the CLI, SDK, and GitHub Action. To keep the 0.12.0 settings, pass `--model gpt-6.1-sol --effort high` or set the equivalent SDK or Action inputs. [#2928](https://github.com/openai/codex-security/pull/2928)
> - Hosted scans attach to the executor thread before saving draft findings. [#2919](https://github.com/openai/codex-security/pull/2919)
> **Upgrade notes**
> - **Experimental dependency investigations have breaking changes.** Start new investigations from raw v2 stack captures with `cs exploitability run init --analyzer-input stacks=PATH`. The standalone `--dependency-trace` mode, saved stack packets, and old SDK endpoint types have been removed. Use `run record-observations` to add captures and `run draft` to inspect an investigation before finalization. Report readers should use `analyses[].coverage.observations` and match each `assessmentId` to a finding or disposition's `conclusionClaim.id`. [#2925](https://github.com/openai/codex-security/pull/2925) · [Investigation guide](https://github.com/openai/codex-security/blob/npm-v0.12.1/sdk/typescript/docs/dependency-exploitability.md)
> - Check model and effort when resuming a scan launched with a file profile on 0.12.0. The scanner no longer restores the original defaults for settings omitted by the profile.
> …

### [action-v0.12.0](https://github.com/openai/codex-security/releases/tag/action-v0.12.0) — Codex Security GitHub Action 0.12.0
<sub>2026-12-03 · 5d ago</sub>

> GitHub Action for [Codex Security 0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0).
> Installs `@openai/codex-security@0.12.0`.
> ```yaml
> uses: openai/codex-security@4b8be6b1702d3da42decf171623941c8c0e3d173 # action-v0.12.0
> ```

### [npm-v0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0) — Codex Security 0.12.0
<sub>2026-12-03 · 5d ago</sub>

> **Highlights**
> Codex Security 0.12.0 fixes diff scans that could stop before Git listed the changed files. The plugin uses Node’s filesystem APIs to prepare scans and open saved reports, so these operations work when a desktop runtime blocks native add-ons.
> - **OpenAI scan defaults.** New scans use `gpt-6.1-sol` with `high` reasoning effort in the CLI, SDK, and GitHub Action. To keep the previous settings, pass `--model gpt-5.6-sol --effort xhigh` or set the equivalent SDK or Action inputs. [Scan settings](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/cli.md#runtime-configuration-and-worker-limits)
> - **Dependency investigations.** The experimental `cs exploitability check` combines evidence from your checkout and optional captured call stacks into one independently reviewed result per vulnerability. The report lists the supporting calls and open questions. A hosted agent can use the instructions from `cs exploitability run skill` to submit its own assessment. The report records its review status as `not_reviewed`. [Investigation guide](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/dependency-exploitability.md)
> - **Hosted scans.** Run `cs scan --diff REF --host` against a clean checkout of the head commit. Hosts can specify a base commit with `baseRevision` and exclude files or directories with `scope.excludePaths`. Upgrade the hosted CLI before sending the new fields. [Hosted scan protocol](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/hosted-scans.md#wire-contract)
> <details>
> …

### [action-v0.11.0](https://github.com/openai/codex-security/releases/tag/action-v0.11.0) — Codex Security GitHub Action 0.11.0
<sub>2026-11-24 · 13d ago</sub>

> GitHub Action for [Codex Security 0.11.0](https://github.com/openai/codex-security/releases/tag/npm-v0.11.0).
> Installs `@openai/codex-security@0.11.0`.
> ```yaml
> uses: openai/codex-security@02c70601a70dde2d1c9c9867d4ead298370890d1 # action-v0.11.0
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [feat(scan)!: prefer Daybreak Blue with bundled Codex (#2439)](https://github.com/openai/codex-security/commit/8d0392fccf7a6f560d94e59465305876528c0c14) | mldangelo-oai |
| 2026-12-08 | [fix(logs): exclude earlier conversation turns from scan logs and feed…](https://github.com/openai/codex-security/commit/f00d242a820401ab655d23451e586aa09d2cdeea) | rudycelekli |
| 2026-12-08 | [ci: use the SDK test profile for TypeScript test helpers (#3126)](https://github.com/openai/codex-security/commit/a574e93f29ca0f1e90a9b847eaf2a956df721604) | rudycelekli |
| 2026-12-08 | [fix(release): refresh progress without fetching unused CI jobs (#3129)](https://github.com/openai/codex-security/commit/dd3961f148902cfb3ae4700cc2ad8abb43d0814a) | rudycelekli |
| 2026-12-08 | [fix(workbench): keep report links and reproduction scripts visible (#…](https://github.com/openai/codex-security/commit/b3f187386ea037ffca5c9fbfb795e572961eaf16) | rudycelekli |
| 2026-12-08 | [fix(workbench): keep cited snippets and exact keys in finding preview…](https://github.com/openai/codex-security/commit/406211b46b068196abeb8b42c8231aeed49ebf4c) | rudycelekli |
| 2026-12-08 | [fix(usage): keep the last measured allowance on token-only updates (#…](https://github.com/openai/codex-security/commit/bf999c5bd4dbc457736bc31aaf063882307154a0) | rudycelekli |
| 2026-12-08 | [perf(sdk): initialize the finding tokenizer on first use and share it…](https://github.com/openai/codex-security/commit/eba83b7cb36713abe9faf84c341f31a3ad6109b7) | rudycelekli |
| 2026-12-08 | [docs(providers): show an API Route native scan profile (#2685)](https://github.com/openai/codex-security/commit/b8c0226be16ec3e44166d731ccfaa0ded0770034) | mldangelo-oai |
| 2026-12-08 | [fix(windows): read finding receipts from long SQLite paths (#2717)](https://github.com/openai/codex-security/commit/d191a9f82018c12a9bc0d3092093282b8e38ef59) | markankamaransheogarat-sys |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
