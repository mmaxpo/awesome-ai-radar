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
| 🐞 **Open issues + PRs** | [295](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 76% · Python 20% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.13.0](https://github.com/openai/codex-security/releases/tag/action-v0.13.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 115.0 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.13.0](https://github.com/openai/codex-security/releases/tag/action-v0.13.0) — Codex Security GitHub Action 0.13.0
<sub>2026-12-10 · 2d ago</sub>

> GitHub Action for [Codex Security 0.13.0](https://github.com/openai/codex-security/releases/tag/npm-v0.13.0).
> Installs `@openai/codex-security@0.13.0`.
> ```yaml
> uses: openai/codex-security@48f0e9f4bb8cd01c5788ab5325a4a7b0bd872cfd # action-v0.13.0
> ```

### [npm-v0.13.0](https://github.com/openai/codex-security/releases/tag/npm-v0.13.0) — Codex Security 0.13.0
<sub>2026-12-10 · 2d ago</sub>

> **Highlights**
> **Daybreak Blue is now the default when available.** With bundled Codex and the built-in OpenAI provider, Codex Security 0.13.0 automatically selects Daybreak Blue when your model and credentials support it. Standard is the fallback when available. You can still [choose a program explicitly](https://github.com/openai/codex-security/blob/npm-v0.13.0/sdk/typescript/docs/cli.md#select-a-cyber-access-program).
> - **Dependency investigations (experimental).** Can your application reach vulnerable code in a dependency? [Investigate a CVE or package](https://github.com/openai/codex-security/blob/npm-v0.13.0/sdk/typescript/docs/dependency-exploitability.md#quickstart) with `cs exploitability check` after setting `CODEX_SECURITY_ENABLE_DEPENDENCY_EXPLOITABILITY=1`. Trace calls from your code to the affected function and add runtime stack captures to see which workloads made those calls. The report brings together the verdict, supporting evidence and open questions for each vulnerability.
> - **Container migration (experimental).** Test a replacement image before switching. [Compare two images](https://github.com/openai/codex-security/blob/npm-v0.13.0/sdk/typescript/docs/cli.md#experimental-container-migration) in a disposable Linux Docker environment to check startup, verify that data survives replacement and confirm the service runs with the expected non-root user and group. Run `codex-security optimize-container --experimental --skill` to get started.
> This release also fixes issues with scan recovery, cost estimates, patch verification and GitHub Actions. Scan summaries now show deferred reviews when available. Findings must cite a location in scope, and diff scans must cite a changed file.
> **Upgrade notes**
> …

### [action-v0.12.1](https://github.com/openai/codex-security/releases/tag/action-v0.12.1) — Codex Security GitHub Action 0.12.1
<sub>2026-12-03 · 9d ago</sub>

> GitHub Action for [Codex Security 0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1).
> Installs `@openai/codex-security@0.12.1`.
> ```yaml
> uses: openai/codex-security@2e6d19b5bebe2a1181e33976a07bbd8ceedba197 # action-v0.12.1
> ```

### [npm-v0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1) — Codex Security 0.12.1
<sub>2026-12-03 · 9d ago</sub>

> **Highlights**
> - New OpenAI scans again default to `gpt-5.6-sol` with `xhigh` reasoning effort in the CLI, SDK, and GitHub Action. To keep the 0.12.0 settings, pass `--model gpt-6.1-sol --effort high` or set the equivalent SDK or Action inputs. [#2928](https://github.com/openai/codex-security/pull/2928)
> - Hosted scans attach to the executor thread before saving draft findings. [#2919](https://github.com/openai/codex-security/pull/2919)
> **Upgrade notes**
> - **Experimental dependency investigations have breaking changes.** Start new investigations from raw v2 stack captures with `cs exploitability run init --analyzer-input stacks=PATH`. The standalone `--dependency-trace` mode, saved stack packets, and old SDK endpoint types have been removed. Use `run record-observations` to add captures and `run draft` to inspect an investigation before finalization. Report readers should use `analyses[].coverage.observations` and match each `assessmentId` to a finding or disposition's `conclusionClaim.id`. [#2925](https://github.com/openai/codex-security/pull/2925) · [Investigation guide](https://github.com/openai/codex-security/blob/npm-v0.12.1/sdk/typescript/docs/dependency-exploitability.md)
> - Check model and effort when resuming a scan launched with a file profile on 0.12.0. The scanner no longer restores the original defaults for settings omitted by the profile.
> …

### [action-v0.12.0](https://github.com/openai/codex-security/releases/tag/action-v0.12.0) — Codex Security GitHub Action 0.12.0
<sub>2026-12-03 · 9d ago</sub>

> GitHub Action for [Codex Security 0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0).
> Installs `@openai/codex-security@0.12.0`.
> ```yaml
> uses: openai/codex-security@4b8be6b1702d3da42decf171623941c8c0e3d173 # action-v0.12.0
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [fix(sdk): share the host output close listener across progress writes…](https://github.com/openai/codex-security/commit/1b87d173c24681c9a3282234024f97ca7242604e) | dhunganapramod9 |
| 2026-12-12 | [fix(cli): honor npm update opt-outs with mixed-case variable names (#…](https://github.com/openai/codex-security/commit/b01a18fef3faea77af11e0f926a4af6bb1f7ed59) | dhunganapramod9 |
| 2026-12-12 | [fix(knowledge-base): read UTF-16 XML in DOCX files (#3688)](https://github.com/openai/codex-security/commit/448442aca3de10acaa3a2f311f09e731b9fc221e) | dhunganapramod9 |
| 2026-12-12 | [fix(retry): use the server clock for absolute Retry-After dates (#3690)](https://github.com/openai/codex-security/commit/246fc063dd75c553b1138bbc1c9adaaff4b6c947) | dhunganapramod9 |
| 2026-12-12 | [fix(sdk): keep Standard scans resumable after DNS and socket failures…](https://github.com/openai/codex-security/commit/396a7c832e179d5bfd303cc58594e5d68905517d) | dhunganapramod9 |
| 2026-12-12 | [fix(config): reject invalid UTF-8 before reading project settings (#3…](https://github.com/openai/codex-security/commit/5c1f4088b558a47d30b828d5475667357c91c486) | dhunganapramod9 |
| 2026-12-12 | [perf(sdk): skip Python recovery for byte-identical files on Linux (#3…](https://github.com/openai/codex-security/commit/b8646830534b987ba419cd56f2343ff1ac6135c2) | mldangelo-oai |
| 2026-12-12 | [chore(deps): refresh the Wolfi scanner and builder package locks (#3384)](https://github.com/openai/codex-security/commit/4e0cd95f7504c3176889f862f5e9d6ba1bc21006) | mldangelo-oai |
| 2026-12-12 | [fix(results): keep pending ratings out of completed scan reviews (#3633)](https://github.com/openai/codex-security/commit/9f79831a1a249b481dea04e8d8fecb17fef62a25) | mldangelo-oai |
| 2026-12-12 | [fix(cli): validate login options and honor account preferences (#3632)](https://github.com/openai/codex-security/commit/a3623aaba814d6eb92548050da2bde5e9100d5f2) | mldangelo-oai |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
