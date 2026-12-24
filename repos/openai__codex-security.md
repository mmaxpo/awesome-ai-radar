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
| ⭐ **Stars** | 14.9k |
| 🍴 **Forks** | 1.2k |
| 🐞 **Open issues + PRs** | [113](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 95% · JavaScript 5% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.17.0](https://github.com/openai/codex-security/releases/tag/action-v0.17.0) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 117.8 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.17.0](https://github.com/openai/codex-security/releases/tag/action-v0.17.0) — Codex Security GitHub Action 0.17.0
<sub>2026-12-23 · today</sub>

> GitHub Action for [Codex Security 0.17.0](https://github.com/openai/codex-security/releases/tag/npm-v0.17.0).
> Installs `@openai/codex-security@0.17.0`.
> ```yaml
> uses: openai/codex-security@46d4fe3628f6b812f7637bb99f732b30d4d6d609 # action-v0.17.0
> ```

### [npm-v0.17.0](https://github.com/openai/codex-security/releases/tag/npm-v0.17.0) — Codex Security 0.17.0
<sub>2026-12-23 · today</sub>

> **Highlights**
> `cs patch --mode multi-pass` now applies the best reviewed patch even if every candidate scores below 7/10. The CLI shows the score and the judge’s full feedback in the terminal and in draft pull or merge requests. The [multi-pass skill](https://github.com/openai/codex-security/blob/npm-v0.17.0/docs/multi-pass.md#propose-a-patch-in-the-plugin) returns the reviewed diff and leaves your checkout unchanged.
> - **Saved findings.** Run `cs findings show OCCURRENCE_ID` in a terminal to preview the validation method, outcome, evidence and limitations. Check the scan report for the full details.
> - **Dependency investigations.** Validation instructions now tell agents to follow multiline imports and distinguish runtime aliases from type-only imports. Resuming an investigation preserves pending service lookups and the project each file belongs to.
> - **Finding evidence.** Standard and Deep scans now ask reviewers to trace distinct inputs to the same operation, verify each claimed effect and flag unresolved parser behavior in the report. A grouped finding should explain how each input reaches the reported effect.
> - **Scan scope and recovery.** New local scans recognize exclusions when the same file has a different spelling on disk. Deep Scan respects Git ignore rules in selected directories and preserves worker errors during recovery. Stopped scans retain findings with non-Latin identifiers.
> …

### [action-v0.16.0](https://github.com/openai/codex-security/releases/tag/action-v0.16.0) — Codex Security GitHub Action 0.16.0
<sub>2026-12-22 · yesterday</sub>

> GitHub Action for [Codex Security 0.16.0](https://github.com/openai/codex-security/releases/tag/npm-v0.16.0).
> Installs `@openai/codex-security@0.16.0`.
> ```yaml
> uses: openai/codex-security@b50eed2de9111a7da8996b51af3bd1e07f45d40d # action-v0.16.0
> ```

### [npm-v0.16.0](https://github.com/openai/codex-security/releases/tag/npm-v0.16.0) — Codex Security 0.16.0
<sub>2026-12-22 · yesterday</sub>

> **Highlights**
> `cs optimize-container` is now a regular CLI command. It can compare services deployed together, test batch jobs and estimate storage across hosts.
> - **Scan results.** Standard scans count each explicitly reviewed file once. [Scan comparisons](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#matching-saved-scans) mark a finding `resolved` only when every prior occurrence has a documented fix at the scanned commit and the review covered every affected location.
> - **Credential alerts.** Standard, Deep and diff scans can [skip standalone alerts for known-format API keys and tokens](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#checked-in-credentials) via `SECURITY.md`. Passwords and runtime leaks remain in scope. Diff scans use the base commit’s policy.
> - **Cloud publishing.** Preview and publish a [saved scanner import](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#import-vendor-findings-locally) with `--import-id` without the original export. Cloud now accepts verified CrowdStrike Falcon Cloud Security 4.x IaC and Tenable One Code Repository findings.
> **Upgrade notes**
> …

### [action-v0.15.1](https://github.com/openai/codex-security/releases/tag/action-v0.15.1) — Codex Security GitHub Action 0.15.1
<sub>2026-12-21 · 2d ago</sub>

> GitHub Action for [Codex Security 0.15.1](https://github.com/openai/codex-security/releases/tag/npm-v0.15.1).
> Installs `@openai/codex-security@0.15.1`.
> ```yaml
> uses: openai/codex-security@e863fe94ee352438e352b5250f9e68787ef91c4d # action-v0.15.1
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [fix(cli): keep standard patch tooling outside writable directories (#…](https://github.com/openai/codex-security/commit/2c190bec4a98c1a3bcf7f2e8743f07b7cce3d359) | mldangelo-oai |
| 2026-12-23 | [refactor(workbench): share Deep Scan recovery after a cost limit stop…](https://github.com/openai/codex-security/commit/d785e5a56750bbc050a7847c4f42818e571e29e9) | mldangelo-oai |
| 2026-12-23 | [fix: respect enclosing checkouts when reading input files (#4289)](https://github.com/openai/codex-security/commit/b7abbd760a6b760099a346a9c794f661fd501561) | mldangelo-oai |
| 2026-12-23 | [fix(cli): bind patch snapshots to the selected Git worktree (#4288)](https://github.com/openai/codex-security/commit/7de92b75473516585a183960417674bc1eb9253c) | mldangelo-oai |
| 2026-12-23 | [fix(sdk): keep budget checks running during slow progress reads (#4277)](https://github.com/openai/codex-security/commit/6c8b91d59f0db72333296475f549fa935aafbbad) | mldangelo-oai |
| 2026-12-23 | [fix(validation): correct RubyGems and NuGet advisory false negatives …](https://github.com/openai/codex-security/commit/5d40d4f3bff8d8c37acdc86d3b3531ec0d1ef206) | mldangelo-oai |
| 2026-12-23 | [chore(release): 0.17.0](https://github.com/openai/codex-security/commit/9a8c5acf14bc7c3f3ae462e6b4d259f0cf59dbc8) | github-actions[bot] |
| 2026-12-23 | [fix(plugin): honor case-variant folder exclusions and recover interru…](https://github.com/openai/codex-security/commit/99fa9e033af387814e418885856ccda2b38b46d8) | mldangelo-oai |
| 2026-12-23 | [fix(deep-scan): respect Git ignores and submodule contents in selecte…](https://github.com/openai/codex-security/commit/39f1df04886094b8388a38e5e0c1525bd5c0e836) | mldangelo-oai |
| 2026-12-23 | [fix(workbench): preserve Deep Scan worker errors during recovery (#4278)](https://github.com/openai/codex-security/commit/af6b6a4583fd2be29716978770ec8736285afaa7) | mldangelo-oai |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
