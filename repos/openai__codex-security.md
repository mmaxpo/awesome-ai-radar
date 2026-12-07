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
| 🐞 **Open issues + PRs** | [293](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 75% · Python 21% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.12.1](https://github.com/openai/codex-security/releases/tag/action-v0.12.1) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 104.7 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.12.1](https://github.com/openai/codex-security/releases/tag/action-v0.12.1) — Codex Security GitHub Action 0.12.1
<sub>2026-12-03 · 4d ago</sub>

> GitHub Action for [Codex Security 0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1).
> Installs `@openai/codex-security@0.12.1`.
> ```yaml
> uses: openai/codex-security@2e6d19b5bebe2a1181e33976a07bbd8ceedba197 # action-v0.12.1
> ```

### [npm-v0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1) — Codex Security 0.12.1
<sub>2026-12-03 · 4d ago</sub>

> **Highlights**
> - New OpenAI scans again default to `gpt-5.6-sol` with `xhigh` reasoning effort in the CLI, SDK, and GitHub Action. To keep the 0.12.0 settings, pass `--model gpt-6.1-sol --effort high` or set the equivalent SDK or Action inputs. [#2928](https://github.com/openai/codex-security/pull/2928)
> - Hosted scans attach to the executor thread before saving draft findings. [#2919](https://github.com/openai/codex-security/pull/2919)
> **Upgrade notes**
> - **Experimental dependency investigations have breaking changes.** Start new investigations from raw v2 stack captures with `cs exploitability run init --analyzer-input stacks=PATH`. The standalone `--dependency-trace` mode, saved stack packets, and old SDK endpoint types have been removed. Use `run record-observations` to add captures and `run draft` to inspect an investigation before finalization. Report readers should use `analyses[].coverage.observations` and match each `assessmentId` to a finding or disposition's `conclusionClaim.id`. [#2925](https://github.com/openai/codex-security/pull/2925) · [Investigation guide](https://github.com/openai/codex-security/blob/npm-v0.12.1/sdk/typescript/docs/dependency-exploitability.md)
> - Check model and effort when resuming a scan launched with a file profile on 0.12.0. The scanner no longer restores the original defaults for settings omitted by the profile.
> …

### [action-v0.12.0](https://github.com/openai/codex-security/releases/tag/action-v0.12.0) — Codex Security GitHub Action 0.12.0
<sub>2026-12-03 · 4d ago</sub>

> GitHub Action for [Codex Security 0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0).
> Installs `@openai/codex-security@0.12.0`.
> ```yaml
> uses: openai/codex-security@4b8be6b1702d3da42decf171623941c8c0e3d173 # action-v0.12.0
> ```

### [npm-v0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0) — Codex Security 0.12.0
<sub>2026-12-03 · 4d ago</sub>

> **Highlights**
> Codex Security 0.12.0 fixes diff scans that could stop before Git listed the changed files. The plugin uses Node’s filesystem APIs to prepare scans and open saved reports, so these operations work when a desktop runtime blocks native add-ons.
> - **OpenAI scan defaults.** New scans use `gpt-6.1-sol` with `high` reasoning effort in the CLI, SDK, and GitHub Action. To keep the previous settings, pass `--model gpt-5.6-sol --effort xhigh` or set the equivalent SDK or Action inputs. [Scan settings](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/cli.md#runtime-configuration-and-worker-limits)
> - **Dependency investigations.** The experimental `cs exploitability check` combines evidence from your checkout and optional captured call stacks into one independently reviewed result per vulnerability. The report lists the supporting calls and open questions. A hosted agent can use the instructions from `cs exploitability run skill` to submit its own assessment. The report records its review status as `not_reviewed`. [Investigation guide](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/dependency-exploitability.md)
> - **Hosted scans.** Run `cs scan --diff REF --host` against a clean checkout of the head commit. Hosts can specify a base commit with `baseRevision` and exclude files or directories with `scope.excludePaths`. Upgrade the hosted CLI before sending the new fields. [Hosted scan protocol](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/hosted-scans.md#wire-contract)
> <details>
> …

### [action-v0.11.0](https://github.com/openai/codex-security/releases/tag/action-v0.11.0) — Codex Security GitHub Action 0.11.0
<sub>2026-11-24 · 12d ago</sub>

> GitHub Action for [Codex Security 0.11.0](https://github.com/openai/codex-security/releases/tag/npm-v0.11.0).
> Installs `@openai/codex-security@0.11.0`.
> ```yaml
> uses: openai/codex-security@02c70601a70dde2d1c9c9867d4ead298370890d1 # action-v0.11.0
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [fix(dependency-trace): recognize plus signs and Alpine package case i…](https://github.com/openai/codex-security/commit/6216387b73ccf3e25bef8d619f9e320d080827ba) | nmnhut0208 |
| 2026-12-07 | [fix(sarif)!: move the scan ID to run properties so uploads can use th…](https://github.com/openai/codex-security/commit/a8fc0f4a1fbaba67fa3e7418df96360c502ef2fa) | Nixxx19 |
| 2026-12-07 | [chore(deps): bump @linear/sdk from 102.0.0 to 104.0.0 in /sdk/typescr…](https://github.com/openai/codex-security/commit/e5498c0179bcdcf2997dfa34fbed7d1b2f24ae0c) | dependabot[bot] |
| 2026-12-07 | [test(deep-scan): cover context limit classification (#2442)](https://github.com/openai/codex-security/commit/8b03bd2f8094f0402eb52fb1200bba8925b48d7d) | Shizoqua |
| 2026-12-07 | [fix(cli): use the singular for one finding or group in component scan…](https://github.com/openai/codex-security/commit/15254704009d7aed0dc84d6037dea034f4b4f85c) | WenJing95 |
| 2026-12-07 | [fix(deep-scan): stop retries for invalid config types (#2703)](https://github.com/openai/codex-security/commit/71fccf69e06f4cc8eaf6fffa724773dd107437bd) | Hughhhhcoder |
| 2026-12-07 | [fix(ci): balance equally timed test shards by file count (#3082)](https://github.com/openai/codex-security/commit/e33e3a1b8e7a2da5c2f04e128964476b91390445) | rudycelekli |
| 2026-12-07 | [fix(cli): distinguish same-named checkouts in scan history (#3096)](https://github.com/openai/codex-security/commit/0fddbdb08d54888ba2f4c38b3af280d03da60b03) | rudycelekli |
| 2026-12-07 | [fix(reports): link worker threat models only when they differ (#3089)](https://github.com/openai/codex-security/commit/c2a43e75b60a39cdaf24d1364cb4f16afc7dd0cd) | rudycelekli |
| 2026-12-07 | [fix(cli): recognize case-insensitive MCP URL schemes (#2637)](https://github.com/openai/codex-security/commit/17406402f378e67280a8c8bb10458b8d97b7482f) | AmarGhugare |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
