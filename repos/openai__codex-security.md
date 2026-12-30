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
| 🍴 **Forks** | 1.3k |
| 🐞 **Open issues + PRs** | [202](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 95% · JavaScript 5% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.17.0](https://github.com/openai/codex-security/releases/tag/action-v0.17.0) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 122.8 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.17.0](https://github.com/openai/codex-security/releases/tag/action-v0.17.0) — Codex Security GitHub Action 0.17.0
<sub>2026-12-23 · 6d ago</sub>

> GitHub Action for [Codex Security 0.17.0](https://github.com/openai/codex-security/releases/tag/npm-v0.17.0).
> Installs `@openai/codex-security@0.17.0`.
> ```yaml
> uses: openai/codex-security@46d4fe3628f6b812f7637bb99f732b30d4d6d609 # action-v0.17.0
> ```

### [npm-v0.17.0](https://github.com/openai/codex-security/releases/tag/npm-v0.17.0) — Codex Security 0.17.0
<sub>2026-12-23 · 6d ago</sub>

> **Highlights**
> `cs patch --mode multi-pass` now applies the best reviewed patch even if every candidate scores below 7/10. The CLI shows the score and the judge’s full feedback in the terminal and in draft pull or merge requests. The [multi-pass skill](https://github.com/openai/codex-security/blob/npm-v0.17.0/docs/multi-pass.md#propose-a-patch-in-the-plugin) returns the reviewed diff and leaves your checkout unchanged.
> - **Saved findings.** Run `cs findings show OCCURRENCE_ID` in a terminal to preview the validation method, outcome, evidence and limitations. Check the scan report for the full details.
> - **Dependency investigations.** Validation instructions now tell agents to follow multiline imports and distinguish runtime aliases from type-only imports. Resuming an investigation preserves pending service lookups and the project each file belongs to.
> - **Finding evidence.** Standard and Deep scans now ask reviewers to trace distinct inputs to the same operation, verify each claimed effect and flag unresolved parser behavior in the report. A grouped finding should explain how each input reaches the reported effect.
> - **Scan scope and recovery.** New local scans recognize exclusions when the same file has a different spelling on disk. Deep Scan respects Git ignore rules in selected directories and preserves worker errors during recovery. Stopped scans retain findings with non-Latin identifiers.
> …

### [action-v0.16.0](https://github.com/openai/codex-security/releases/tag/action-v0.16.0) — Codex Security GitHub Action 0.16.0
<sub>2026-12-22 · 7d ago</sub>

> GitHub Action for [Codex Security 0.16.0](https://github.com/openai/codex-security/releases/tag/npm-v0.16.0).
> Installs `@openai/codex-security@0.16.0`.
> ```yaml
> uses: openai/codex-security@b50eed2de9111a7da8996b51af3bd1e07f45d40d # action-v0.16.0
> ```

### [npm-v0.16.0](https://github.com/openai/codex-security/releases/tag/npm-v0.16.0) — Codex Security 0.16.0
<sub>2026-12-22 · 7d ago</sub>

> **Highlights**
> `cs optimize-container` is now a regular CLI command. It can compare services deployed together, test batch jobs and estimate storage across hosts.
> - **Scan results.** Standard scans count each explicitly reviewed file once. [Scan comparisons](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#matching-saved-scans) mark a finding `resolved` only when every prior occurrence has a documented fix at the scanned commit and the review covered every affected location.
> - **Credential alerts.** Standard, Deep and diff scans can [skip standalone alerts for known-format API keys and tokens](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#checked-in-credentials) via `SECURITY.md`. Passwords and runtime leaks remain in scope. Diff scans use the base commit’s policy.
> - **Cloud publishing.** Preview and publish a [saved scanner import](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#import-vendor-findings-locally) with `--import-id` without the original export. Cloud now accepts verified CrowdStrike Falcon Cloud Security 4.x IaC and Tenable One Code Repository findings.
> **Upgrade notes**
> …

### [action-v0.15.1](https://github.com/openai/codex-security/releases/tag/action-v0.15.1) — Codex Security GitHub Action 0.15.1
<sub>2026-12-21 · 8d ago</sub>

> GitHub Action for [Codex Security 0.15.1](https://github.com/openai/codex-security/releases/tag/npm-v0.15.1).
> Installs `@openai/codex-security@0.15.1`.
> ```yaml
> uses: openai/codex-security@e863fe94ee352438e352b5250f9e68787ef91c4d # action-v0.15.1
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [fix(linear): exclude duplicate issues from project imports by default…](https://github.com/openai/codex-security/commit/87b3e6040cf353c13d3151c6cfc457c6962f2384) | biru-codeastromer |
| 2026-12-30 | [fix(cli): complete commands after global options with separate values…](https://github.com/openai/codex-security/commit/bacf4eb18f2074f7235f4a9b9a474de18e4e84ed) | Hughhhhcoder |
| 2026-12-30 | [fix(validation): distinguish RubyGems platforms from prerelease label…](https://github.com/openai/codex-security/commit/3dd33172ae9023604f6e30ea9e317b1bedf57e8e) | thylinao1 |
| 2026-12-30 | [fix(imports): reject impossible Endor dates before UTC conversion (#4…](https://github.com/openai/codex-security/commit/9b0ef2738b82b8d7fc13a3394d5f722e7c22bd52) | dipeshbabu |
| 2026-12-30 | [fix(publish): accept ChatGPT logins with a saved API key for Cloud (#…](https://github.com/openai/codex-security/commit/8a04cb9c8c03fb503728793d1f1581cda31b0ec1) | biru-codeastromer |
| 2026-12-30 | [fix(cli): align patch inventory and risk assessment for supplied issu…](https://github.com/openai/codex-security/commit/0ca99588b3f5fa8ca988e5eeda1bb5570a9a6e4d) | biru-codeastromer |
| 2026-12-30 | [fix(publish): prevent truncated Linear publication JSON on Node 22 (#…](https://github.com/openai/codex-security/commit/851ff61331872a627406f46ead1d94dab12a52ec) | biru-codeastromer |
| 2026-12-30 | [fix(validation): copy reports when hard links are unsupported (#4497)](https://github.com/openai/codex-security/commit/92fe0e4b7640a562d7bab25cd6ff4bce0563e27f) | biru-codeastromer |
| 2026-12-30 | [fix(reports): show distinct reproduction and reachability summaries i…](https://github.com/openai/codex-security/commit/ef70808be86ce581dbb80f441d6678f089dcac0f) | biru-codeastromer |
| 2026-12-30 | [fix(workbench): complete draft scans when findings share a writeup (#…](https://github.com/openai/codex-security/commit/b3051a54bf72007bb4caf8090a785b6ca1e3c938) | biru-codeastromer |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
