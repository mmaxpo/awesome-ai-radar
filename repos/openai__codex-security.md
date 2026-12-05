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
| 🐞 **Open issues + PRs** | [318](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 77% · Python 20% · JavaScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.12.1](https://github.com/openai/codex-security/releases/tag/action-v0.12.1) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 98.7 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.12.1](https://github.com/openai/codex-security/releases/tag/action-v0.12.1) — Codex Security GitHub Action 0.12.1
<sub>2026-12-03 · 2d ago</sub>

> GitHub Action for [Codex Security 0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1).
> Installs `@openai/codex-security@0.12.1`.
> ```yaml
> uses: openai/codex-security@2e6d19b5bebe2a1181e33976a07bbd8ceedba197 # action-v0.12.1
> ```

### [npm-v0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1) — Codex Security 0.12.1
<sub>2026-12-03 · 2d ago</sub>

> **Highlights**
> - New OpenAI scans again default to `gpt-5.6-sol` with `xhigh` reasoning effort in the CLI, SDK, and GitHub Action. To keep the 0.12.0 settings, pass `--model gpt-6.1-sol --effort high` or set the equivalent SDK or Action inputs. [#2928](https://github.com/openai/codex-security/pull/2928)
> - Hosted scans attach to the executor thread before saving draft findings. [#2919](https://github.com/openai/codex-security/pull/2919)
> **Upgrade notes**
> - **Experimental dependency investigations have breaking changes.** Start new investigations from raw v2 stack captures with `cs exploitability run init --analyzer-input stacks=PATH`. The standalone `--dependency-trace` mode, saved stack packets, and old SDK endpoint types have been removed. Use `run record-observations` to add captures and `run draft` to inspect an investigation before finalization. Report readers should use `analyses[].coverage.observations` and match each `assessmentId` to a finding or disposition's `conclusionClaim.id`. [#2925](https://github.com/openai/codex-security/pull/2925) · [Investigation guide](https://github.com/openai/codex-security/blob/npm-v0.12.1/sdk/typescript/docs/dependency-exploitability.md)
> - Check model and effort when resuming a scan launched with a file profile on 0.12.0. The scanner no longer restores the original defaults for settings omitted by the profile.
> …

### [action-v0.12.0](https://github.com/openai/codex-security/releases/tag/action-v0.12.0) — Codex Security GitHub Action 0.12.0
<sub>2026-12-03 · 2d ago</sub>

> GitHub Action for [Codex Security 0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0).
> Installs `@openai/codex-security@0.12.0`.
> ```yaml
> uses: openai/codex-security@4b8be6b1702d3da42decf171623941c8c0e3d173 # action-v0.12.0
> ```

### [npm-v0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0) — Codex Security 0.12.0
<sub>2026-12-03 · 2d ago</sub>

> **Highlights**
> Codex Security 0.12.0 fixes diff scans that could stop before Git listed the changed files. The plugin uses Node’s filesystem APIs to prepare scans and open saved reports, so these operations work when a desktop runtime blocks native add-ons.
> - **OpenAI scan defaults.** New scans use `gpt-6.1-sol` with `high` reasoning effort in the CLI, SDK, and GitHub Action. To keep the previous settings, pass `--model gpt-5.6-sol --effort xhigh` or set the equivalent SDK or Action inputs. [Scan settings](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/cli.md#runtime-configuration-and-worker-limits)
> - **Dependency investigations.** The experimental `cs exploitability check` combines evidence from your checkout and optional captured call stacks into one independently reviewed result per vulnerability. The report lists the supporting calls and open questions. A hosted agent can use the instructions from `cs exploitability run skill` to submit its own assessment. The report records its review status as `not_reviewed`. [Investigation guide](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/dependency-exploitability.md)
> - **Hosted scans.** Run `cs scan --diff REF --host` against a clean checkout of the head commit. Hosts can specify a base commit with `baseRevision` and exclude files or directories with `scope.excludePaths`. Upgrade the hosted CLI before sending the new fields. [Hosted scan protocol](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/hosted-scans.md#wire-contract)
> <details>
> …

### [action-v0.11.0](https://github.com/openai/codex-security/releases/tag/action-v0.11.0) — Codex Security GitHub Action 0.11.0
<sub>2026-11-24 · 10d ago</sub>

> GitHub Action for [Codex Security 0.11.0](https://github.com/openai/codex-security/releases/tag/npm-v0.11.0).
> Installs `@openai/codex-security@0.11.0`.
> ```yaml
> uses: openai/codex-security@02c70601a70dde2d1c9c9867d4ead298370890d1 # action-v0.11.0
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [fix: keep dependency traces running after PDF extraction in Bun (#2926)](https://github.com/openai/codex-security/commit/3a279eaafa3ad7e80815a5c9adf298d6654c0706) | ianw-oai |
| 2026-12-04 | [fix: prevent false --max-cost failures when Deep Scan compares large …](https://github.com/openai/codex-security/commit/9870af01f8c08e6d2eca902f0d0558d5603440b4) | ianw-oai |
| 2026-12-04 | [fix(sdk): correct GPT-5.6 Sol scan prices and the GPT-6 Cyber cost ra…](https://github.com/openai/codex-security/commit/de4786f747d8619b9f19b0659de7a980217f412d) | ianw-oai |
| 2026-12-04 | [fix(plugin): remove upfront registration file counts (#2948)](https://github.com/openai/codex-security/commit/557ef19adacb4fa924f15791eceab0edcbefac56) | utsav-oai |
| 2026-12-04 | [feat(dependencies): show the pinned caller and guide hosted assessmen…](https://github.com/openai/codex-security/commit/d8b5c2d96cab1f226530752d4ee16b2dfa1afc78) | utsav-oai |
| 2026-12-04 | [fix(dependencies): match PyPI packages and explain rejected assessmen…](https://github.com/openai/codex-security/commit/823586ed4425e65ba961db52fb2018a0e35e055a) | utsav-oai |
| 2026-12-04 | [refactor(dependencies)!: simplify investigations and unify the report…](https://github.com/openai/codex-security/commit/56d1256270c245bcb6ebe4d896c93fea474a442e) | utsav-oai |
| 2026-12-03 | [fix(deep-scan): split duplicate comparison on model input length erro…](https://github.com/openai/codex-security/commit/702ec834fc5f9bf1983c428fc5299cbf4d75faae) | MatteoManzoni |
| 2026-12-03 | [chore(release): 0.12.1 (#2931)](https://github.com/openai/codex-security/commit/ae56ef060616d6f57cac934e33c81eb621842513) | ianw-oai |
| 2026-12-03 | [fix: revert GPT-6.1 Sol scan defaults (#2928)](https://github.com/openai/codex-security/commit/2fc92f4a844f71f3760bf694129b81b430281669) | ianw-oai |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
