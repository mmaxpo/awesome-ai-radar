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
| 🐞 **Open issues + PRs** | [215](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 75% · Python 20% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.13.0](https://github.com/openai/codex-security/releases/tag/action-v0.13.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 109.5 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.13.0](https://github.com/openai/codex-security/releases/tag/action-v0.13.0) — Codex Security GitHub Action 0.13.0
<sub>2026-12-10 · today</sub>

> GitHub Action for [Codex Security 0.13.0](https://github.com/openai/codex-security/releases/tag/npm-v0.13.0).
> Installs `@openai/codex-security@0.13.0`.
> ```yaml
> uses: openai/codex-security@48f0e9f4bb8cd01c5788ab5325a4a7b0bd872cfd # action-v0.13.0
> ```

### [npm-v0.13.0](https://github.com/openai/codex-security/releases/tag/npm-v0.13.0) — Codex Security 0.13.0
<sub>2026-12-10 · today</sub>

> **Highlights**
> **Daybreak Blue is now the default when available.** With bundled Codex and the built-in OpenAI provider, Codex Security 0.13.0 automatically selects Daybreak Blue when your model and credentials support it. Standard is the fallback when available. You can still [choose a program explicitly](https://github.com/openai/codex-security/blob/npm-v0.13.0/sdk/typescript/docs/cli.md#select-a-cyber-access-program).
> - **Dependency investigations (experimental).** Can your application reach vulnerable code in a dependency? [Investigate a CVE or package](https://github.com/openai/codex-security/blob/npm-v0.13.0/sdk/typescript/docs/dependency-exploitability.md#quickstart) with `cs exploitability check` after setting `CODEX_SECURITY_ENABLE_DEPENDENCY_EXPLOITABILITY=1`. Trace calls from your code to the affected function and add runtime stack captures to see which workloads made those calls. The report brings together the verdict, supporting evidence and open questions for each vulnerability.
> - **Container migration (experimental).** Test a replacement image before switching. [Compare two images](https://github.com/openai/codex-security/blob/npm-v0.13.0/sdk/typescript/docs/cli.md#experimental-container-migration) in a disposable Linux Docker environment to check startup, verify that data survives replacement and confirm the service runs with the expected non-root user and group. Run `codex-security optimize-container --experimental --skill` to get started.
> This release also fixes issues with scan recovery, cost estimates, patch verification and GitHub Actions. Scan summaries now show deferred reviews when available. Findings must cite a location in scope, and diff scans must cite a changed file.
> **Upgrade notes**
> …

### [action-v0.12.1](https://github.com/openai/codex-security/releases/tag/action-v0.12.1) — Codex Security GitHub Action 0.12.1
<sub>2026-12-03 · 7d ago</sub>

> GitHub Action for [Codex Security 0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1).
> Installs `@openai/codex-security@0.12.1`.
> ```yaml
> uses: openai/codex-security@2e6d19b5bebe2a1181e33976a07bbd8ceedba197 # action-v0.12.1
> ```

### [npm-v0.12.1](https://github.com/openai/codex-security/releases/tag/npm-v0.12.1) — Codex Security 0.12.1
<sub>2026-12-03 · 7d ago</sub>

> **Highlights**
> - New OpenAI scans again default to `gpt-5.6-sol` with `xhigh` reasoning effort in the CLI, SDK, and GitHub Action. To keep the 0.12.0 settings, pass `--model gpt-6.1-sol --effort high` or set the equivalent SDK or Action inputs. [#2928](https://github.com/openai/codex-security/pull/2928)
> - Hosted scans attach to the executor thread before saving draft findings. [#2919](https://github.com/openai/codex-security/pull/2919)
> **Upgrade notes**
> - **Experimental dependency investigations have breaking changes.** Start new investigations from raw v2 stack captures with `cs exploitability run init --analyzer-input stacks=PATH`. The standalone `--dependency-trace` mode, saved stack packets, and old SDK endpoint types have been removed. Use `run record-observations` to add captures and `run draft` to inspect an investigation before finalization. Report readers should use `analyses[].coverage.observations` and match each `assessmentId` to a finding or disposition's `conclusionClaim.id`. [#2925](https://github.com/openai/codex-security/pull/2925) · [Investigation guide](https://github.com/openai/codex-security/blob/npm-v0.12.1/sdk/typescript/docs/dependency-exploitability.md)
> - Check model and effort when resuming a scan launched with a file profile on 0.12.0. The scanner no longer restores the original defaults for settings omitted by the profile.
> …

### [action-v0.12.0](https://github.com/openai/codex-security/releases/tag/action-v0.12.0) — Codex Security GitHub Action 0.12.0
<sub>2026-12-03 · 7d ago</sub>

> GitHub Action for [Codex Security 0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0).
> Installs `@openai/codex-security@0.12.0`.
> ```yaml
> uses: openai/codex-security@4b8be6b1702d3da42decf171623941c8c0e3d173 # action-v0.12.0
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [chore(release): 0.13.0 (#2937)](https://github.com/openai/codex-security/commit/582429da47920b95ed88cbc8b5a3bb1018db80eb) | github-actions[bot] |
| 2026-12-10 | [fix(telemetry): preserve settled outcomes and exclude cached operatio…](https://github.com/openai/codex-security/commit/91350cabfc05a786518f5c5940f2d1681df92543) | mldangelo-oai |
| 2026-12-10 | [feat(cli): prefer GPT-6.2 Astra for compatible patch tasks (#3390)](https://github.com/openai/codex-security/commit/c49fb9533375d9c5bb71219412fbf0fcb6213e3c) | mldangelo-oai |
| 2026-12-10 | [fix(scan): retain partial usage and enforce decimal cost limits (#3395)](https://github.com/openai/codex-security/commit/1942e1a2b85ccfeda41ef28c9fd90a2064f687c0) | mldangelo-oai |
| 2026-12-10 | [fix(sdk)!: preserve dependency scan usage across replays and missing …](https://github.com/openai/codex-security/commit/a6d8eccc024c3b26469fe00293437485e98f1822) | alandelong-oai |
| 2026-12-10 | [fix(exploitability): match pinned callers in the main Bazel runfiles …](https://github.com/openai/codex-security/commit/44e58a5cb6d5d174cfa1a8945bf0f9031e593810) | mldangelo-oai |
| 2026-12-10 | [fix(history): keep repository counts consistent during triage (#3335)](https://github.com/openai/codex-security/commit/c04bb4f218c03e3320233f359b58cf41308f9c43) | alandelong-oai |
| 2026-12-10 | [fix(cli): distinguish component scans that never started (#3244)](https://github.com/openai/codex-security/commit/0fb0eb12b4498c9ae998b34cac09a7d5a15dc599) | alandelong-oai |
| 2026-12-10 | [fix(exploitability): check deployment and caller evidence against the…](https://github.com/openai/codex-security/commit/7b9c7cdeb93ee957d4ed2f7a8ddddda4e9e999fa) | mldangelo-oai |
| 2026-12-10 | [docs: explain how to check Cyber program configuration offline (#3455)](https://github.com/openai/codex-security/commit/a5547e336d9e25dcd1ca9ce999847247fbe609d6) | mldangelo-oai |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
