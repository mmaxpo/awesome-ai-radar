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
| ⭐ **Stars** | 14.7k |
| 🍴 **Forks** | 1.2k |
| 🐞 **Open issues + PRs** | [265](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 76% · Python 20% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.13.0](https://github.com/openai/codex-security/releases/tag/action-v0.13.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 118.1 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.13.0](https://github.com/openai/codex-security/releases/tag/action-v0.13.0) — Codex Security GitHub Action 0.13.0
<sub>2026-12-10 · 3d ago</sub>

> GitHub Action for [Codex Security 0.13.0](https://github.com/openai/codex-security/releases/tag/npm-v0.13.0).
> Installs `@openai/codex-security@0.13.0`.
> ```yaml
> uses: openai/codex-security@48f0e9f4bb8cd01c5788ab5325a4a7b0bd872cfd # action-v0.13.0
> ```

### [npm-v0.13.0](https://github.com/openai/codex-security/releases/tag/npm-v0.13.0) — Codex Security 0.13.0
<sub>2026-12-10 · 3d ago</sub>

> **Highlights**
> **Daybreak Blue is now the default when available.** With bundled Codex and the built-in OpenAI provider, Codex Security 0.13.0 automatically selects Daybreak Blue when your model and credentials support it. Standard is the fallback when available. You can still [choose a program explicitly](https://github.com/openai/codex-security/blob/npm-v0.13.0/sdk/typescript/docs/cli.md#select-a-cyber-access-program).
> - **Dependency investigations (experimental).** Can your application reach vulnerable code in a dependency? [Investigate a CVE or package](https://github.com/openai/codex-security/blob/npm-v0.13.0/sdk/typescript/docs/dependency-exploitability.md#quickstart) with `cs exploitability check` after setting `CODEX_SECURITY_ENABLE_DEPENDENCY_EXPLOITABILITY=1`. Trace calls from your code to the affected function and add runtime stack captures to see which workloads made those calls. The report brings together the verdict, supporting evidence and open questions for each vulnerability.
> - **Container migration (experimental).** Test a replacement image before switching. [Compare two images](https://github.com/openai/codex-security/blob/npm-v0.13.0/sdk/typescript/docs/cli.md#experimental-container-migration) in a disposable Linux Docker environment to check startup, verify that data survives replacement and confirm the service runs with the expected non-root user and group. Run `codex-security optimize-container --experimental --skill` to get started.
> This release also fixes issues with scan recovery, cost estimates, patch verification and GitHub Actions. Scan summaries now show deferred reviews when available. Findings must cite a location in scope, and diff scans must cite a changed file.
> **Upgrade notes**
> …

### [action-v0.12.1](https://github.com/openai/codex-security/releases/tag/action-v0.12.1) — Codex Security GitHub Action 0.12.1
<sub>2026-12-03 · 10d ago</sub>

> GitHub Action for [Codex Security 0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1).
> Installs `@openai/codex-security@0.12.1`.
> ```yaml
> uses: openai/codex-security@2e6d19b5bebe2a1181e33976a07bbd8ceedba197 # action-v0.12.1
> ```

### [npm-v0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1) — Codex Security 0.12.1
<sub>2026-12-03 · 10d ago</sub>

> **Highlights**
> - New OpenAI scans again default to `gpt-5.6-sol` with `xhigh` reasoning effort in the CLI, SDK, and GitHub Action. To keep the 0.12.0 settings, pass `--model gpt-6.1-sol --effort high` or set the equivalent SDK or Action inputs. [#2928](https://github.com/openai/codex-security/pull/2928)
> - Hosted scans attach to the executor thread before saving draft findings. [#2919](https://github.com/openai/codex-security/pull/2919)
> **Upgrade notes**
> - **Experimental dependency investigations have breaking changes.** Start new investigations from raw v2 stack captures with `cs exploitability run init --analyzer-input stacks=PATH`. The standalone `--dependency-trace` mode, saved stack packets, and old SDK endpoint types have been removed. Use `run record-observations` to add captures and `run draft` to inspect an investigation before finalization. Report readers should use `analyses[].coverage.observations` and match each `assessmentId` to a finding or disposition's `conclusionClaim.id`. [#2925](https://github.com/openai/codex-security/pull/2925) · [Investigation guide](https://github.com/openai/codex-security/blob/npm-v0.12.1/sdk/typescript/docs/dependency-exploitability.md)
> - Check model and effort when resuming a scan launched with a file profile on 0.12.0. The scanner no longer restores the original defaults for settings omitted by the profile.
> …

### [action-v0.12.0](https://github.com/openai/codex-security/releases/tag/action-v0.12.0) — Codex Security GitHub Action 0.12.0
<sub>2026-12-03 · 10d ago</sub>

> GitHub Action for [Codex Security 0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0).
> Installs `@openai/codex-security@0.12.0`.
> ```yaml
> uses: openai/codex-security@4b8be6b1702d3da42decf171623941c8c0e3d173 # action-v0.12.0
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [feat(validation): validate findings with Tenzai runtime tests (#3594)](https://github.com/openai/codex-security/commit/dd8c0ce6ac7990b631bf269d4334387d113bb54f) | goldbaum |
| 2026-12-13 | [feat(imports): collect Tenzai Test findings for local import (#2876)](https://github.com/openai/codex-security/commit/79918e92d6cc767c3c4d0f6eadbd2cc4114a8218) | goldbaum |
| 2026-12-13 | [feat(cli): allow saved scan comparisons without model calls (#2646)](https://github.com/openai/codex-security/commit/f05c23f325ab4e331fcb948441000c37298a4b64) | mvanhorn |
| 2026-12-13 | [feat(action): allow runner npm configuration during CLI installation …](https://github.com/openai/codex-security/commit/36a1d369f75ddfc2506733b2c55cae4daa301762) | Muzzy5150 |
| 2026-12-13 | [fix(imports)!: distinguish missing SARIF results from empty findings …](https://github.com/openai/codex-security/commit/49817d074527758dfa966d48b71959d2930dca04) | Muzzy5150 |
| 2026-12-13 | [fix(deep-scan): stop retries after permanent program and workspace de…](https://github.com/openai/codex-security/commit/2792cba6fab198d91b8d4e84b42dfb40fc15aae0) | Shizoqua |
| 2026-12-13 | [fix(workbench): offer recovery when a stopped scan loses its report (…](https://github.com/openai/codex-security/commit/5f58064efbe5208d78579016bdfc337e1827b1e0) | dipeshbabu |
| 2026-12-13 | [fix(knowledge-base): skip hidden DOCX text when extracting knowledge …](https://github.com/openai/codex-security/commit/6e1c567c36c5883f8b2b6a8e1b56800cca894d57) | Shizoqua |
| 2026-12-13 | [fix(cli): fail patch results that leave a blocker or failure unexplai…](https://github.com/openai/codex-security/commit/d733c5bb595c5cd922dd44ea7cb6348b33a80279) | Shizoqua |
| 2026-12-13 | [fix(exploitability): keep synthesis from ruling out a potentially exp…](https://github.com/openai/codex-security/commit/c616bb497b4bd5f49736373747c01a3f1a1addcd) | Shizoqua |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
