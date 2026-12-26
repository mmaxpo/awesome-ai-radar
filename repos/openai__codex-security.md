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
| 🐞 **Open issues + PRs** | [101](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 95% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.17.0](https://github.com/openai/codex-security/releases/tag/action-v0.17.0) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 118.3 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.17.0](https://github.com/openai/codex-security/releases/tag/action-v0.17.0) — Codex Security GitHub Action 0.17.0
<sub>2026-12-23 · 2d ago</sub>

> GitHub Action for [Codex Security 0.17.0](https://github.com/openai/codex-security/releases/tag/npm-v0.17.0).
> Installs `@openai/codex-security@0.17.0`.
> ```yaml
> uses: openai/codex-security@46d4fe3628f6b812f7637bb99f732b30d4d6d609 # action-v0.17.0
> ```

### [npm-v0.17.0](https://github.com/openai/codex-security/releases/tag/npm-v0.17.0) — Codex Security 0.17.0
<sub>2026-12-23 · 2d ago</sub>

> **Highlights**
> `cs patch --mode multi-pass` now applies the best reviewed patch even if every candidate scores below 7/10. The CLI shows the score and the judge’s full feedback in the terminal and in draft pull or merge requests. The [multi-pass skill](https://github.com/openai/codex-security/blob/npm-v0.17.0/docs/multi-pass.md#propose-a-patch-in-the-plugin) returns the reviewed diff and leaves your checkout unchanged.
> - **Saved findings.** Run `cs findings show OCCURRENCE_ID` in a terminal to preview the validation method, outcome, evidence and limitations. Check the scan report for the full details.
> - **Dependency investigations.** Validation instructions now tell agents to follow multiline imports and distinguish runtime aliases from type-only imports. Resuming an investigation preserves pending service lookups and the project each file belongs to.
> - **Finding evidence.** Standard and Deep scans now ask reviewers to trace distinct inputs to the same operation, verify each claimed effect and flag unresolved parser behavior in the report. A grouped finding should explain how each input reaches the reported effect.
> - **Scan scope and recovery.** New local scans recognize exclusions when the same file has a different spelling on disk. Deep Scan respects Git ignore rules in selected directories and preserves worker errors during recovery. Stopped scans retain findings with non-Latin identifiers.
> …

### [action-v0.16.0](https://github.com/openai/codex-security/releases/tag/action-v0.16.0) — Codex Security GitHub Action 0.16.0
<sub>2026-12-22 · 3d ago</sub>

> GitHub Action for [Codex Security 0.16.0](https://github.com/openai/codex-security/releases/tag/npm-v0.16.0).
> Installs `@openai/codex-security@0.16.0`.
> ```yaml
> uses: openai/codex-security@b50eed2de9111a7da8996b51af3bd1e07f45d40d # action-v0.16.0
> ```

### [npm-v0.16.0](https://github.com/openai/codex-security/releases/tag/npm-v0.16.0) — Codex Security 0.16.0
<sub>2026-12-22 · 3d ago</sub>

> **Highlights**
> `cs optimize-container` is now a regular CLI command. It can compare services deployed together, test batch jobs and estimate storage across hosts.
> - **Scan results.** Standard scans count each explicitly reviewed file once. [Scan comparisons](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#matching-saved-scans) mark a finding `resolved` only when every prior occurrence has a documented fix at the scanned commit and the review covered every affected location.
> - **Credential alerts.** Standard, Deep and diff scans can [skip standalone alerts for known-format API keys and tokens](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#checked-in-credentials) via `SECURITY.md`. Passwords and runtime leaks remain in scope. Diff scans use the base commit’s policy.
> - **Cloud publishing.** Preview and publish a [saved scanner import](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#import-vendor-findings-locally) with `--import-id` without the original export. Cloud now accepts verified CrowdStrike Falcon Cloud Security 4.x IaC and Tenable One Code Repository findings.
> **Upgrade notes**
> …

### [action-v0.15.1](https://github.com/openai/codex-security/releases/tag/action-v0.15.1) — Codex Security GitHub Action 0.15.1
<sub>2026-12-21 · 4d ago</sub>

> GitHub Action for [Codex Security 0.15.1](https://github.com/openai/codex-security/releases/tag/npm-v0.15.1).
> Installs `@openai/codex-security@0.15.1`.
> ```yaml
> uses: openai/codex-security@e863fe94ee352438e352b5250f9e68787ef91c4d # action-v0.15.1
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [fix(deep-scan): stop repeated draft failures within a worker attempt …](https://github.com/openai/codex-security/commit/44b41371ddadb99b05da82d46328aeeed32c3ff1) | sylvesterkaczmarek |
| 2026-12-26 | [feat(logs): retain scan session links for local log recovery (#278)](https://github.com/openai/codex-security/commit/62ab835b71b2654a01ee4566931cc5361dff15e8) | 2830500285 |
| 2026-12-26 | [fix(bulk-scan): scope fetch credentials to the rewritten HTTPS host (…](https://github.com/openai/codex-security/commit/e2020e6b4c7976f2fc47a638499d493361e6b88b) | ThatRetiredDude |
| 2026-12-26 | [fix(patch): disable Git hooks and filters for local snapshots and com…](https://github.com/openai/codex-security/commit/ef58c18a5726d0b51c715207b85540f4920875e8) | ThatRetiredDude |
| 2026-12-26 | [fix(sdk): exclude named credentials from local Git and helper process…](https://github.com/openai/codex-security/commit/c3d374c87501bee0438a24888c487550e5c7825c) | ThatRetiredDude |
| 2026-12-26 | [chore(deps-dev): upgrade Stryker and use Bun types directly (#4373)](https://github.com/openai/codex-security/commit/55777f00fe58a3378aa8c0f0c05851bef5c8d6bb) | dependabot[bot] |
| 2026-12-26 | [fix(sdk): require a private header on the loopback xAI adapter (#4339)](https://github.com/openai/codex-security/commit/a073042a0b27d358d52bdb146f642373b8c2c0e6) | ThatRetiredDude |
| 2026-12-26 | [fix(workbench): allow native Homebrew Git beside the global plugin (#…](https://github.com/openai/codex-security/commit/2c4fa80e51faf60b31499958751743dae871e183) | yuvrajtiwary-bitmesraece |
| 2026-12-26 | [feat(container): add a native-only seccomp option for Docker Compose …](https://github.com/openai/codex-security/commit/d10b4cf2ec688cbf146dad47cafa258b9ddbec35) | ThatRetiredDude |
| 2026-12-26 | [chore(deps): refresh the Node image and disable install scripts in Do…](https://github.com/openai/codex-security/commit/b7a86f33bbed853689ec8c083611a68be0ae3109) | dependabot[bot] |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
