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
| 🐞 **Open issues + PRs** | [117](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 95% · JavaScript 5% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.17.0](https://github.com/openai/codex-security/releases/tag/action-v0.17.0) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 115.6 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.17.0](https://github.com/openai/codex-security/releases/tag/action-v0.17.0) — Codex Security GitHub Action 0.17.0
<sub>2026-12-23 · yesterday</sub>

> GitHub Action for [Codex Security 0.17.0](https://github.com/openai/codex-security/releases/tag/npm-v0.17.0).
> Installs `@openai/codex-security@0.17.0`.
> ```yaml
> uses: openai/codex-security@46d4fe3628f6b812f7637bb99f732b30d4d6d609 # action-v0.17.0
> ```

### [npm-v0.17.0](https://github.com/openai/codex-security/releases/tag/npm-v0.17.0) — Codex Security 0.17.0
<sub>2026-12-23 · yesterday</sub>

> **Highlights**
> `cs patch --mode multi-pass` now applies the best reviewed patch even if every candidate scores below 7/10. The CLI shows the score and the judge’s full feedback in the terminal and in draft pull or merge requests. The [multi-pass skill](https://github.com/openai/codex-security/blob/npm-v0.17.0/docs/multi-pass.md#propose-a-patch-in-the-plugin) returns the reviewed diff and leaves your checkout unchanged.
> - **Saved findings.** Run `cs findings show OCCURRENCE_ID` in a terminal to preview the validation method, outcome, evidence and limitations. Check the scan report for the full details.
> - **Dependency investigations.** Validation instructions now tell agents to follow multiline imports and distinguish runtime aliases from type-only imports. Resuming an investigation preserves pending service lookups and the project each file belongs to.
> - **Finding evidence.** Standard and Deep scans now ask reviewers to trace distinct inputs to the same operation, verify each claimed effect and flag unresolved parser behavior in the report. A grouped finding should explain how each input reaches the reported effect.
> - **Scan scope and recovery.** New local scans recognize exclusions when the same file has a different spelling on disk. Deep Scan respects Git ignore rules in selected directories and preserves worker errors during recovery. Stopped scans retain findings with non-Latin identifiers.
> …

### [action-v0.16.0](https://github.com/openai/codex-security/releases/tag/action-v0.16.0) — Codex Security GitHub Action 0.16.0
<sub>2026-12-22 · 2d ago</sub>

> GitHub Action for [Codex Security 0.16.0](https://github.com/openai/codex-security/releases/tag/npm-v0.16.0).
> Installs `@openai/codex-security@0.16.0`.
> ```yaml
> uses: openai/codex-security@b50eed2de9111a7da8996b51af3bd1e07f45d40d # action-v0.16.0
> ```

### [npm-v0.16.0](https://github.com/openai/codex-security/releases/tag/npm-v0.16.0) — Codex Security 0.16.0
<sub>2026-12-22 · 2d ago</sub>

> **Highlights**
> `cs optimize-container` is now a regular CLI command. It can compare services deployed together, test batch jobs and estimate storage across hosts.
> - **Scan results.** Standard scans count each explicitly reviewed file once. [Scan comparisons](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#matching-saved-scans) mark a finding `resolved` only when every prior occurrence has a documented fix at the scanned commit and the review covered every affected location.
> - **Credential alerts.** Standard, Deep and diff scans can [skip standalone alerts for known-format API keys and tokens](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#checked-in-credentials) via `SECURITY.md`. Passwords and runtime leaks remain in scope. Diff scans use the base commit’s policy.
> - **Cloud publishing.** Preview and publish a [saved scanner import](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#import-vendor-findings-locally) with `--import-id` without the original export. Cloud now accepts verified CrowdStrike Falcon Cloud Security 4.x IaC and Tenable One Code Repository findings.
> **Upgrade notes**
> …

### [action-v0.15.1](https://github.com/openai/codex-security/releases/tag/action-v0.15.1) — Codex Security GitHub Action 0.15.1
<sub>2026-12-21 · 3d ago</sub>

> GitHub Action for [Codex Security 0.15.1](https://github.com/openai/codex-security/releases/tag/npm-v0.15.1).
> Installs `@openai/codex-security@0.15.1`.
> ```yaml
> uses: openai/codex-security@e863fe94ee352438e352b5250f9e68787ef91c4d # action-v0.15.1
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [fix(deep-scan): keep similar findings when a scan stops (#4318)](https://github.com/openai/codex-security/commit/cf5734a0b36de24e254dd3dd2a63a85940945b64) | LucaFrancoAtlas |
| 2026-12-25 | [fix(validation): compare hyphenated Maven qualifiers in advisory rang…](https://github.com/openai/codex-security/commit/5c3f866c8317d07f76ed50a90fcf6825afd1e4ee) | ioleksiuk |
| 2026-12-25 | [test(evals): check the final verdict in upstream dependency grades (#…](https://github.com/openai/codex-security/commit/f089250a16893938fa28cde5f29228492b7daaf1) | WatchTree-19 |
| 2026-12-24 | [refactor(plugin): render finding CVE labels without rebuilding attack…](https://github.com/openai/codex-security/commit/5535211f92ac039342e19e320798dbb1333ca27a) | mldangelo-oai |
| 2026-12-24 | [refactor(sdk): separate screening approvals from the final deduplicat…](https://github.com/openai/codex-security/commit/ba64d336179d0e29c3450413f66941765542e4b0) | mldangelo-oai |
| 2026-12-24 | [test: catch missed regressions and consolidate redundant fixtures (#4…](https://github.com/openai/codex-security/commit/88ebe1425fb00163989463c718f98d3b42f4c2da) | mldangelo-oai |
| 2026-12-24 | [fix(ci): require successful release checks and constrain report uploa…](https://github.com/openai/codex-security/commit/8a770a5acd6b6598e45cee1ef5fee82b711d5d65) | mldangelo-oai |
| 2026-12-24 | [fix(evals): validate discovery answers and type the preflight runtime…](https://github.com/openai/codex-security/commit/3284a899271bef6e117f5f51cf8330548b12cd95) | mldangelo-oai |
| 2026-12-24 | [fix(evals): validate triage options and SastBench records (#4302)](https://github.com/openai/codex-security/commit/c196ff73154d7afe57b27f5850c2e0d31c316d0f) | mldangelo-oai |
| 2026-12-24 | [fix(patch): validate pending role permissions and workspace on resume…](https://github.com/openai/codex-security/commit/aef78856263f06ca226db855c85e69599788ea4a) | mldangelo-oai |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
