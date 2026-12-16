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
| ⭐ **Stars** | 14.8k |
| 🍴 **Forks** | 1.2k |
| 🐞 **Open issues + PRs** | [234](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 76% · Python 20% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.13.0](https://github.com/openai/codex-security/releases/tag/action-v0.13.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 119.8 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.13.0](https://github.com/openai/codex-security/releases/tag/action-v0.13.0) — Codex Security GitHub Action 0.13.0
<sub>2026-12-10 · 5d ago</sub>

> GitHub Action for [Codex Security 0.13.0](https://github.com/openai/codex-security/releases/tag/npm-v0.13.0).
> Installs `@openai/codex-security@0.13.0`.
> ```yaml
> uses: openai/codex-security@48f0e9f4bb8cd01c5788ab5325a4a7b0bd872cfd # action-v0.13.0
> ```

### [npm-v0.13.0](https://github.com/openai/codex-security/releases/tag/npm-v0.13.0) — Codex Security 0.13.0
<sub>2026-12-10 · 5d ago</sub>

> **Highlights**
> **Daybreak Blue is now the default when available.** With bundled Codex and the built-in OpenAI provider, Codex Security 0.13.0 automatically selects Daybreak Blue when your model and credentials support it. Standard is the fallback when available. You can still [choose a program explicitly](https://github.com/openai/codex-security/blob/npm-v0.13.0/sdk/typescript/docs/cli.md#select-a-cyber-access-program).
> - **Dependency investigations (experimental).** Can your application reach vulnerable code in a dependency? [Investigate a CVE or package](https://github.com/openai/codex-security/blob/npm-v0.13.0/sdk/typescript/docs/dependency-exploitability.md#quickstart) with `cs exploitability check` after setting `CODEX_SECURITY_ENABLE_DEPENDENCY_EXPLOITABILITY=1`. Trace calls from your code to the affected function and add runtime stack captures to see which workloads made those calls. The report brings together the verdict, supporting evidence and open questions for each vulnerability.
> - **Container migration (experimental).** Test a replacement image before switching. [Compare two images](https://github.com/openai/codex-security/blob/npm-v0.13.0/sdk/typescript/docs/cli.md#experimental-container-migration) in a disposable Linux Docker environment to check startup, verify that data survives replacement and confirm the service runs with the expected non-root user and group. Run `codex-security optimize-container --experimental --skill` to get started.
> This release also fixes issues with scan recovery, cost estimates, patch verification and GitHub Actions. Scan summaries now show deferred reviews when available. Findings must cite a location in scope, and diff scans must cite a changed file.
> **Upgrade notes**
> …

### [action-v0.12.1](https://github.com/openai/codex-security/releases/tag/action-v0.12.1) — Codex Security GitHub Action 0.12.1
<sub>2026-12-03 · 12d ago</sub>

> GitHub Action for [Codex Security 0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1).
> Installs `@openai/codex-security@0.12.1`.
> ```yaml
> uses: openai/codex-security@2e6d19b5bebe2a1181e33976a07bbd8ceedba197 # action-v0.12.1
> ```

### [npm-v0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1) — Codex Security 0.12.1
<sub>2026-12-03 · 12d ago</sub>

> **Highlights**
> - New OpenAI scans again default to `gpt-5.6-sol` with `xhigh` reasoning effort in the CLI, SDK, and GitHub Action. To keep the 0.12.0 settings, pass `--model gpt-6.1-sol --effort high` or set the equivalent SDK or Action inputs. [#2928](https://github.com/openai/codex-security/pull/2928)
> - Hosted scans attach to the executor thread before saving draft findings. [#2919](https://github.com/openai/codex-security/pull/2919)
> **Upgrade notes**
> - **Experimental dependency investigations have breaking changes.** Start new investigations from raw v2 stack captures with `cs exploitability run init --analyzer-input stacks=PATH`. The standalone `--dependency-trace` mode, saved stack packets, and old SDK endpoint types have been removed. Use `run record-observations` to add captures and `run draft` to inspect an investigation before finalization. Report readers should use `analyses[].coverage.observations` and match each `assessmentId` to a finding or disposition's `conclusionClaim.id`. [#2925](https://github.com/openai/codex-security/pull/2925) · [Investigation guide](https://github.com/openai/codex-security/blob/npm-v0.12.1/sdk/typescript/docs/dependency-exploitability.md)
> - Check model and effort when resuming a scan launched with a file profile on 0.12.0. The scanner no longer restores the original defaults for settings omitted by the profile.
> …

### [action-v0.12.0](https://github.com/openai/codex-security/releases/tag/action-v0.12.0) — Codex Security GitHub Action 0.12.0
<sub>2026-12-03 · 13d ago</sub>

> GitHub Action for [Codex Security 0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0).
> Installs `@openai/codex-security@0.12.0`.
> ```yaml
> uses: openai/codex-security@4b8be6b1702d3da42decf171623941c8c0e3d173 # action-v0.12.0
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [fix(deep-scan): verify the draft tool with the worker’s effective MCP…](https://github.com/openai/codex-security/commit/42c465671c5300722abd270dc343bd3152072fd4) | mldangelo-oai |
| 2026-12-15 | [fix(deep-scan): show the scan ID before waiting for results (#3797)](https://github.com/openai/codex-security/commit/57afba878cfb61c3ef8e5f9b80f0f0c66652fba6) | mldangelo-oai |
| 2026-12-15 | [chore(deps): bump the Docker-in-Docker devcontainer feature to 4.1.4 …](https://github.com/openai/codex-security/commit/af1c60fe5d173b96c2ee34ba0c166eae8248be77) | dependabot[bot] |
| 2026-12-15 | [fix(cli): check new hosted patch files against Git ignore rules (#3604)](https://github.com/openai/codex-security/commit/5ae92f40bb0093971ad44615d39aebaf18fd5269) | mluck-openai |
| 2026-12-15 | [chore(deps): bump the Python devcontainer feature to 1.8.2 (#3372)](https://github.com/openai/codex-security/commit/0ce69fb94988085dddf280abf4fe973be15e95da) | dependabot[bot] |
| 2026-12-15 | [docs(providers): show a generic Responses API profile for custom endp…](https://github.com/openai/codex-security/commit/30e54219bff0ef23e41718aa02bdd83e1d402eb6) | henrikdukefoss |
| 2026-12-15 | [feat(sdk): preview the configured thread limit for local Standard sca…](https://github.com/openai/codex-security/commit/40800238afa490949d25fac7de5870e093fe4f3f) | cjc0013 |
| 2026-12-15 | [docs(providers): explain how to adapt a Responses API profile (#3590)](https://github.com/openai/codex-security/commit/f8bb9bdd244f0ec49b606d0857404e5cc0597525) | ThomShark |
| 2026-12-15 | [docs(providers): verify file profile selection before starting a scan…](https://github.com/openai/codex-security/commit/6f099a415111ba63d1ea96e3e3689e1fc2ff1d1d) | al-global-tech |
| 2026-12-15 | [docs(auth): check for a missing provider key during scan preflight (#…](https://github.com/openai/codex-security/commit/d6432cf72763cec2abaf3c90ee94a6c9ad1e4d9e) | askmorse |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
