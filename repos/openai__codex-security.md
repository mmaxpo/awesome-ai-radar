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
| 🐞 **Open issues + PRs** | [260](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 75% · Python 21% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.12.1](https://github.com/openai/codex-security/releases/tag/action-v0.12.1) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 102.1 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.12.1](https://github.com/openai/codex-security/releases/tag/action-v0.12.1) — Codex Security GitHub Action 0.12.1
<sub>2026-12-03 · 3d ago</sub>

> GitHub Action for [Codex Security 0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1).
> Installs `@openai/codex-security@0.12.1`.
> ```yaml
> uses: openai/codex-security@2e6d19b5bebe2a1181e33976a07bbd8ceedba197 # action-v0.12.1
> ```

### [npm-v0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1) — Codex Security 0.12.1
<sub>2026-12-03 · 3d ago</sub>

> **Highlights**
> - New OpenAI scans again default to `gpt-5.6-sol` with `xhigh` reasoning effort in the CLI, SDK, and GitHub Action. To keep the 0.12.0 settings, pass `--model gpt-6.1-sol --effort high` or set the equivalent SDK or Action inputs. [#2928](https://github.com/openai/codex-security/pull/2928)
> - Hosted scans attach to the executor thread before saving draft findings. [#2919](https://github.com/openai/codex-security/pull/2919)
> **Upgrade notes**
> - **Experimental dependency investigations have breaking changes.** Start new investigations from raw v2 stack captures with `cs exploitability run init --analyzer-input stacks=PATH`. The standalone `--dependency-trace` mode, saved stack packets, and old SDK endpoint types have been removed. Use `run record-observations` to add captures and `run draft` to inspect an investigation before finalization. Report readers should use `analyses[].coverage.observations` and match each `assessmentId` to a finding or disposition's `conclusionClaim.id`. [#2925](https://github.com/openai/codex-security/pull/2925) · [Investigation guide](https://github.com/openai/codex-security/blob/npm-v0.12.1/sdk/typescript/docs/dependency-exploitability.md)
> - Check model and effort when resuming a scan launched with a file profile on 0.12.0. The scanner no longer restores the original defaults for settings omitted by the profile.
> …

### [action-v0.12.0](https://github.com/openai/codex-security/releases/tag/action-v0.12.0) — Codex Security GitHub Action 0.12.0
<sub>2026-12-03 · 3d ago</sub>

> GitHub Action for [Codex Security 0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0).
> Installs `@openai/codex-security@0.12.0`.
> ```yaml
> uses: openai/codex-security@4b8be6b1702d3da42decf171623941c8c0e3d173 # action-v0.12.0
> ```

### [npm-v0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0) — Codex Security 0.12.0
<sub>2026-12-03 · 3d ago</sub>

> **Highlights**
> Codex Security 0.12.0 fixes diff scans that could stop before Git listed the changed files. The plugin uses Node’s filesystem APIs to prepare scans and open saved reports, so these operations work when a desktop runtime blocks native add-ons.
> - **OpenAI scan defaults.** New scans use `gpt-6.1-sol` with `high` reasoning effort in the CLI, SDK, and GitHub Action. To keep the previous settings, pass `--model gpt-5.6-sol --effort xhigh` or set the equivalent SDK or Action inputs. [Scan settings](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/cli.md#runtime-configuration-and-worker-limits)
> - **Dependency investigations.** The experimental `cs exploitability check` combines evidence from your checkout and optional captured call stacks into one independently reviewed result per vulnerability. The report lists the supporting calls and open questions. A hosted agent can use the instructions from `cs exploitability run skill` to submit its own assessment. The report records its review status as `not_reviewed`. [Investigation guide](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/dependency-exploitability.md)
> - **Hosted scans.** Run `cs scan --diff REF --host` against a clean checkout of the head commit. Hosts can specify a base commit with `baseRevision` and exclude files or directories with `scope.excludePaths`. Upgrade the hosted CLI before sending the new fields. [Hosted scan protocol](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/hosted-scans.md#wire-contract)
> <details>
> …

### [action-v0.11.0](https://github.com/openai/codex-security/releases/tag/action-v0.11.0) — Codex Security GitHub Action 0.11.0
<sub>2026-11-24 · 11d ago</sub>

> GitHub Action for [Codex Security 0.11.0](https://github.com/openai/codex-security/releases/tag/npm-v0.11.0).
> Installs `@openai/codex-security@0.11.0`.
> ```yaml
> uses: openai/codex-security@02c70601a70dde2d1c9c9867d4ead298370890d1 # action-v0.11.0
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [chore(deps): update Incur and eight other SDK dependencies (#2913)](https://github.com/openai/codex-security/commit/e1f87a90c2ec790d06a788683d43b2a93a28199e) | dependabot[bot] |
| 2026-12-06 | [ci: update taiki-e/install-action to v2.90.11 (#2859)](https://github.com/openai/codex-security/commit/bf5e42b7fc2b826c505e5cad99e8f5f273a9dc7b) | dependabot[bot] |
| 2026-12-06 | [chore(deps): bump packaging from 26.3 to 26.4 in /plugins/codex-secur…](https://github.com/openai/codex-security/commit/b78029bb48907ac591c71b2d0787893c4b661716) | dependabot[bot] |
| 2026-12-06 | [chore(deps): bump pyyaml from 6.0.3 to 6.0.4 in /plugins/codex-securi…](https://github.com/openai/codex-security/commit/f70c19e65ba4f7bd748c27ee448d36c0fbde4ee8) | dependabot[bot] |
| 2026-12-06 | [chore(deps): refresh the Node 26.13 Docker image digest (#2911)](https://github.com/openai/codex-security/commit/a20ce212f9b9ace1b6aca2a01b421201175dc669) | dependabot[bot] |
| 2026-12-06 | [chore(deps): bump ruff from 0.17.5 to 0.17.6 in /plugins/codex-securi…](https://github.com/openai/codex-security/commit/6348a11aaecf8948220e3f4ed93ed879dad432f8) | dependabot[bot] |
| 2026-12-06 | [chore(deps): update backports.zstd to 1.8.1 for plugin tests (#2933)](https://github.com/openai/codex-security/commit/ed7979e20cf55e12aba4c03bb5f3fa98e4b7db85) | dependabot[bot] |
| 2026-12-06 | [fix(deps): ship fast-xml-parser 5.12.1 in the GitHub Action (#2929)](https://github.com/openai/codex-security/commit/64153fce50e9d4a69c649945302b73ed510a921e) | dependabot[bot] |
| 2026-12-06 | [chore(deps): update Codex to 0.174.0 (#3015)](https://github.com/openai/codex-security/commit/a281e3f8132fdc1ccda153565f3d4e29804a49d8) | dependabot[bot] |
| 2026-12-06 | [feat(bedrock): price GPT-6 Daybreak scans on Mantle (#2916)](https://github.com/openai/codex-security/commit/5a2585b8fa2f7251efd99ed0958d3c3789a5068d) | mldangelo-oai |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
