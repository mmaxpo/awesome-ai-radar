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
| 🐞 **Open issues + PRs** | [194](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.15.0](https://github.com/openai/codex-security/releases/tag/action-v0.15.0) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 116.6 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.15.0](https://github.com/openai/codex-security/releases/tag/action-v0.15.0) — Codex Security GitHub Action 0.15.0
<sub>2026-12-21 · today</sub>

> GitHub Action for [Codex Security 0.15.0](https://github.com/openai/codex-security/releases/tag/npm-v0.15.0).
> Installs `@openai/codex-security@0.15.0`.
> ```yaml
> uses: openai/codex-security@108b849685b0f6d91b90e6da8cb55647f890678e # action-v0.15.0
> ```

### [npm-v0.15.0](https://github.com/openai/codex-security/releases/tag/npm-v0.15.0) — Codex Security 0.15.0
<sub>2026-12-21 · today</sub>

> **Highlights**
> The bundled CLI, SDK and plugin no longer require Python. Check the Node.js requirements below before upgrading.
> - **Patching.** [Multi-pass mode](https://github.com/openai/codex-security/blob/npm-v0.15.0/docs/multi-pass.md) reviews and revises patches to help catch fixes that leave the vulnerability open or break existing behavior. Expect it to use more tokens than Standard, which remains the default.
> - **Dependency alerts.** Standard scans can check whether an attacker could reach vulnerable dependency code through your application. Use `--include-dependencies` in the CLI or turn on **Dependencies** in Codex Desktop. The review takes extra model turns and skips matches without readable source by default. [Check coverage](https://github.com/openai/codex-security/blob/npm-v0.15.0/sdk/typescript/docs/dependency-scans.md#check-coverage) in `report.md`.
> - **Attack chains.** Standard, Diff and Deep scans now check by default whether one finding makes another exploitable. This can change the reported severity and add to scan time and cost. To skip this check in code scans, use `--no-chaining` or set `chaining: false` in the SDK.
> - **Findings during a scan.** Local Standard, Diff and Deep scans report findings as work completes. Findings can change or be withdrawn. If Deep Scan reaches its cost limit, it exits with code 2 and [reports the findings so far and what remains unchecked](https://github.com/openai/codex-security/blob/npm-v0.15.0/sdk/typescript/docs/cli.md#progress-and-cost).
> …

### [action-v0.14.1](https://github.com/openai/codex-security/releases/tag/action-v0.14.1) — Codex Security GitHub Action 0.14.1
<sub>2026-12-16 · 4d ago</sub>

> GitHub Action for [Codex Security 0.14.1](https://github.com/openai/codex-security/releases/tag/npm-v0.14.1).
> Installs `@openai/codex-security@0.14.1`.
> ```yaml
> uses: openai/codex-security@74f7baedbf2fc3dd90470a0393658a08c47365af # action-v0.14.1
> ```

### [npm-v0.14.1](https://github.com/openai/codex-security/releases/tag/npm-v0.14.1) — Codex Security 0.14.1
<sub>2026-12-16 · 4d ago</sub>

> **Highlights**
> - **Dependency alerts.** Run [`cs dependency alerts . > alerts.sarif`](https://github.com/openai/codex-security/blob/npm-v0.14.1/sdk/typescript/docs/cli.md#export-dependency-alerts) to compare installed packages and lockfiles with OSV advisories. The CLI downloads advisory data and matches versions locally without calling a model. Each match points to the files that identify the affected version. Review the code to determine whether the vulnerability is reachable.
> - **Hosted repository and path scans** now accept reports from checkouts that had local changes before the scan started. In 0.14.0, a lockfile generated during setup could cause the CLI to reject the report after the scan finished. The [scan manifest](https://github.com/openai/codex-security/blob/npm-v0.14.1/sdk/typescript/docs/hosted-scans.md#wire-contract) records the revision and a snapshot digest for a `git_worktree` target.
> **Upgrade notes**
> No changes to CLI arguments or SDK calls are required. If you need the exact committed files, start with a clean checkout. Hosted scans still reject changes detected during execution. Committed diff scans still require a clean checkout.
> <details>
> …

### [action-v0.14.0](https://github.com/openai/codex-security/releases/tag/action-v0.14.0) — Codex Security GitHub Action 0.14.0
<sub>2026-12-16 · 4d ago</sub>

> GitHub Action for [Codex Security 0.14.0](https://github.com/openai/codex-security/releases/tag/npm-v0.14.0).
> Installs `@openai/codex-security@0.14.0`.
> ```yaml
> uses: openai/codex-security@59e195bd753b309ba06bfc3757e3fc324b3fc228 # action-v0.14.0
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [chore(release): 0.15.0](https://github.com/openai/codex-security/commit/1ae4d372295300b3441dedf82a4315b91a3b1a3a) | github-actions[bot] |
| 2026-12-21 | [fix(workers): scope private settings to each worker launch (#3705)](https://github.com/openai/codex-security/commit/e373b1bc6e9acdc6478236905ebe03ea11e685c7) | mldangelo-oai |
| 2026-12-21 | [chore(deps): upgrade CLI dependencies and align development tools (#4…](https://github.com/openai/codex-security/commit/8b26f2076fe0e74919920e79b631e11e3eb349f2) | dependabot[bot] |
| 2026-12-21 | [ci: update taiki-e/install-action to 2.91.0 (#4036)](https://github.com/openai/codex-security/commit/7c98d207930c9b9f17bd3c9d346b45382a9f226f) | dependabot[bot] |
| 2026-12-21 | [chore(deps): align Inquirer input and search on core 13 (#3968)](https://github.com/openai/codex-security/commit/c3487aa745356e24c18edbafab4ea1fdd838862c) | dependabot[bot] |
| 2026-12-21 | [ci: bump SocketDev/action from 1.3.2 to 1.4.0 (#4016)](https://github.com/openai/codex-security/commit/4dbccdeb4ed76b4a8b617cd9aac282b4e35f905b) | dependabot[bot] |
| 2026-12-21 | [chore(deps): bump incur from 0.11.0 to 0.12.1 in /sdk/typescript (#3970)](https://github.com/openai/codex-security/commit/94b991390800016f2d0f51935a9a3ce0bfd08c3b) | dependabot[bot] |
| 2026-12-21 | [fix(plugin): preserve automatic Daybreak selection in Deep Scan worke…](https://github.com/openai/codex-security/commit/d0c2fe23cd5510ce70cf48d4edd39d0c8ae48cb5) | ianw-oai |
| 2026-12-21 | [chore(deps): align Codex and the SDK on 0.179.0 (#4017)](https://github.com/openai/codex-security/commit/34c0e287ec7e0be9f2aa18004e7edfbe4e323295) | dependabot[bot] |
| 2026-12-21 | [fix(scan): check source evidence for each located SARIF chain step (#…](https://github.com/openai/codex-security/commit/0ff0a797464ca9a0b739576d4fb8eb7cdfd68579) | mldangelo-oai |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
