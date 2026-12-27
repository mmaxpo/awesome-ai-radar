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
| 🐞 **Open issues + PRs** | [159](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 95% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.17.0](https://github.com/openai/codex-security/releases/tag/action-v0.17.0) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 119.2 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.17.0](https://github.com/openai/codex-security/releases/tag/action-v0.17.0) — Codex Security GitHub Action 0.17.0
<sub>2026-12-23 · 3d ago</sub>

> GitHub Action for [Codex Security 0.17.0](https://github.com/openai/codex-security/releases/tag/npm-v0.17.0).
> Installs `@openai/codex-security@0.17.0`.
> ```yaml
> uses: openai/codex-security@46d4fe3628f6b812f7637bb99f732b30d4d6d609 # action-v0.17.0
> ```

### [npm-v0.17.0](https://github.com/openai/codex-security/releases/tag/npm-v0.17.0) — Codex Security 0.17.0
<sub>2026-12-23 · 3d ago</sub>

> **Highlights**
> `cs patch --mode multi-pass` now applies the best reviewed patch even if every candidate scores below 7/10. The CLI shows the score and the judge’s full feedback in the terminal and in draft pull or merge requests. The [multi-pass skill](https://github.com/openai/codex-security/blob/npm-v0.17.0/docs/multi-pass.md#propose-a-patch-in-the-plugin) returns the reviewed diff and leaves your checkout unchanged.
> - **Saved findings.** Run `cs findings show OCCURRENCE_ID` in a terminal to preview the validation method, outcome, evidence and limitations. Check the scan report for the full details.
> - **Dependency investigations.** Validation instructions now tell agents to follow multiline imports and distinguish runtime aliases from type-only imports. Resuming an investigation preserves pending service lookups and the project each file belongs to.
> - **Finding evidence.** Standard and Deep scans now ask reviewers to trace distinct inputs to the same operation, verify each claimed effect and flag unresolved parser behavior in the report. A grouped finding should explain how each input reaches the reported effect.
> - **Scan scope and recovery.** New local scans recognize exclusions when the same file has a different spelling on disk. Deep Scan respects Git ignore rules in selected directories and preserves worker errors during recovery. Stopped scans retain findings with non-Latin identifiers.
> …

### [action-v0.16.0](https://github.com/openai/codex-security/releases/tag/action-v0.16.0) — Codex Security GitHub Action 0.16.0
<sub>2026-12-22 · 4d ago</sub>

> GitHub Action for [Codex Security 0.16.0](https://github.com/openai/codex-security/releases/tag/npm-v0.16.0).
> Installs `@openai/codex-security@0.16.0`.
> ```yaml
> uses: openai/codex-security@b50eed2de9111a7da8996b51af3bd1e07f45d40d # action-v0.16.0
> ```

### [npm-v0.16.0](https://github.com/openai/codex-security/releases/tag/npm-v0.16.0) — Codex Security 0.16.0
<sub>2026-12-22 · 4d ago</sub>

> **Highlights**
> `cs optimize-container` is now a regular CLI command. It can compare services deployed together, test batch jobs and estimate storage across hosts.
> - **Scan results.** Standard scans count each explicitly reviewed file once. [Scan comparisons](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#matching-saved-scans) mark a finding `resolved` only when every prior occurrence has a documented fix at the scanned commit and the review covered every affected location.
> - **Credential alerts.** Standard, Deep and diff scans can [skip standalone alerts for known-format API keys and tokens](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#checked-in-credentials) via `SECURITY.md`. Passwords and runtime leaks remain in scope. Diff scans use the base commit’s policy.
> - **Cloud publishing.** Preview and publish a [saved scanner import](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#import-vendor-findings-locally) with `--import-id` without the original export. Cloud now accepts verified CrowdStrike Falcon Cloud Security 4.x IaC and Tenable One Code Repository findings.
> **Upgrade notes**
> …

### [action-v0.15.1](https://github.com/openai/codex-security/releases/tag/action-v0.15.1) — Codex Security GitHub Action 0.15.1
<sub>2026-12-21 · 5d ago</sub>

> GitHub Action for [Codex Security 0.15.1](https://github.com/openai/codex-security/releases/tag/npm-v0.15.1).
> Installs `@openai/codex-security@0.15.1`.
> ```yaml
> uses: openai/codex-security@e863fe94ee352438e352b5250f9e68787ef91c4d # action-v0.15.1
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [fix(patch): support shallow clones in multi-pass role checkouts (#4402)](https://github.com/openai/codex-security/commit/e46fc53091fabec9a7e0486e20a125e686908f0e) | biru-codeastromer |
| 2026-12-27 | [fix(validation): accept BOM-prefixed findings and output schema files…](https://github.com/openai/codex-security/commit/8061c1b634464ec5d5731471835db576f1eec5d1) | ioleksiuk |
| 2026-12-27 | [fix(imports): accept Snyk's previous link on the first page (#4396)](https://github.com/openai/codex-security/commit/9558a079de032547d910442f57616c4b81da995b) | biru-codeastromer |
| 2026-12-27 | [fix(workbench): keep missing scan lookups from creating a database (#…](https://github.com/openai/codex-security/commit/65aa05626003f8ec86037bd8e90bb826fe3f13f4) | ioleksiuk |
| 2026-12-27 | [test(scan): cover exclusions in automatic component plans (#4436)](https://github.com/openai/codex-security/commit/17f36702c462214c891a3df9fd5d1c285e839b09) | ioleksiuk |
| 2026-12-27 | [fix(validation): match equivalent Maven releases in OSV version lists…](https://github.com/openai/codex-security/commit/1dcffc926477689cb1649cd51f411a41f736f752) | leduc2404 |
| 2026-12-27 | [fix(scan): include submodules and nested repositories in automatic co…](https://github.com/openai/codex-security/commit/6191ce8c5e7c6708e8655c017c26ab92a72be6c0) | MantakaMahir |
| 2026-12-27 | [fix(imports): map ArmorCode INFO severity and numeric CWE IDs (#4393)](https://github.com/openai/codex-security/commit/225eb6a94dc9f301feffcd0dd338678f0727276a) | biru-codeastromer |
| 2026-12-26 | [fix(validation): check GitHub advisory ranges beyond npm and PyPI (#4…](https://github.com/openai/codex-security/commit/03232c0df66064b74f604c3b7ec3bf42a656e9db) | biru-codeastromer |
| 2026-12-26 | [fix(validation): order Maven releases by their leading numbers (#4374)](https://github.com/openai/codex-security/commit/8ea41012bcca741c95de0bd4d04f28f03b32d6a2) | biru-codeastromer |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
