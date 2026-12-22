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
| 🐞 **Open issues + PRs** | [107](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 95% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.15.1](https://github.com/openai/codex-security/releases/tag/action-v0.15.1) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 114.9 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.15.1](https://github.com/openai/codex-security/releases/tag/action-v0.15.1) — Codex Security GitHub Action 0.15.1
<sub>2026-12-21 · today</sub>

> GitHub Action for [Codex Security 0.15.1](https://github.com/openai/codex-security/releases/tag/npm-v0.15.1).
> Installs `@openai/codex-security@0.15.1`.
> ```yaml
> uses: openai/codex-security@e863fe94ee352438e352b5250f9e68787ef91c4d # action-v0.15.1
> ```

### [npm-v0.15.1](https://github.com/openai/codex-security/releases/tag/npm-v0.15.1) — Codex Security 0.15.1
<sub>2026-12-21 · today</sub>

> **Highlights**
> The [Fix Security Finding (Multipass) skill](https://github.com/openai/codex-security/blob/npm-v0.15.1/docs/multi-pass.md#propose-a-patch-in-the-plugin) can now propose a fix on hosts where it previously stopped because it couldn’t confirm isolation between Codex subagents. It returns a reviewed diff and leaves your checkout unchanged.
> - **Patch reviews.** When all subagent slots are busy, the skill queues work. It keeps the requested number of candidates and waits for three reviews of each patch before choosing a fix.
> - **Dependencies.** This release updates the libraries for interactive bulk scans, CSV imports and archive handling in the GitHub Action. It also updates system packages in the Wolfi image.
> **Upgrade notes**
> **Subagent isolation.** Each solver, reviewer and judge gets a fresh conversation and a separate working copy. On shared hosts, the skill relies on instructions to keep agents within their assignments. If you require enforced isolation, confirm that your host blocks access to other agents’ sessions and files before running the skill.
> …

### [action-v0.15.0](https://github.com/openai/codex-security/releases/tag/action-v0.15.0) — Codex Security GitHub Action 0.15.0
<sub>2026-12-21 · yesterday</sub>

> GitHub Action for [Codex Security 0.15.0](https://github.com/openai/codex-security/releases/tag/npm-v0.15.0).
> Installs `@openai/codex-security@0.15.0`.
> ```yaml
> uses: openai/codex-security@108b849685b0f6d91b90e6da8cb55647f890678e # action-v0.15.0
> ```

### [npm-v0.15.0](https://github.com/openai/codex-security/releases/tag/npm-v0.15.0) — Codex Security 0.15.0
<sub>2026-12-21 · yesterday</sub>

> **Highlights**
> The bundled CLI, SDK and plugin no longer require Python. Check the Node.js requirements below before upgrading.
> - **Patching.** [Multi-pass mode](https://github.com/openai/codex-security/blob/npm-v0.15.0/docs/multi-pass.md) reviews and revises patches to help catch fixes that leave the vulnerability open or break existing behavior. Expect it to use more tokens than Standard, which remains the default.
> - **Dependency alerts.** Standard scans can check whether an attacker could reach vulnerable dependency code through your application. Use `--include-dependencies` in the CLI or turn on **Dependencies** in Codex Desktop. The review takes extra model turns and skips matches without readable source by default. [Check coverage](https://github.com/openai/codex-security/blob/npm-v0.15.0/sdk/typescript/docs/dependency-scans.md#check-coverage) in `report.md`.
> - **Attack chains.** Standard, Diff and Deep scans now check by default whether one finding makes another exploitable. This can change the reported severity and add to scan time and cost. To skip this check in code scans, use `--no-chaining` or set `chaining: false` in the SDK.
> - **Findings during a scan.** Local Standard, Diff and Deep scans report findings as work completes. Findings can change or be withdrawn. If Deep Scan reaches its cost limit, it exits with code 2 and [reports the findings so far and what remains unchecked](https://github.com/openai/codex-security/blob/npm-v0.15.0/sdk/typescript/docs/cli.md#progress-and-cost).
> …

### [action-v0.14.1](https://github.com/openai/codex-security/releases/tag/action-v0.14.1) — Codex Security GitHub Action 0.14.1
<sub>2026-12-16 · 5d ago</sub>

> GitHub Action for [Codex Security 0.14.1](https://github.com/openai/codex-security/releases/tag/npm-v0.14.1).
> Installs `@openai/codex-security@0.14.1`.
> ```yaml
> uses: openai/codex-security@74f7baedbf2fc3dd90470a0393658a08c47365af # action-v0.14.1
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [test(sdk): scope spies and temporary resources to each test (#4227)](https://github.com/openai/codex-security/commit/62099e483366b62e6644df6caff1b566d0919fe5) | mldangelo-oai |
| 2026-12-22 | [fix(publication): preserve existing files on write failures and verif…](https://github.com/openai/codex-security/commit/f512642091b48986113b5dea7a0c5de7506fe841) | mldangelo-oai |
| 2026-12-22 | [fix(dependencies): reject evidence writes after an investigation clos…](https://github.com/openai/codex-security/commit/4371d21137767a95bae1b97e797a018abed872db) | mldangelo-oai |
| 2026-12-22 | [refactor(imports): consolidate scanner evidence normalization (#4225)](https://github.com/openai/codex-security/commit/7eb6f8c0fcf14a3b49a2a40cd649892ce40b941b) | mldangelo-oai |
| 2026-12-22 | [refactor(deep-scan): give the coordinator ownership of completion (#4…](https://github.com/openai/codex-security/commit/43f6c97e3655138257668fa79f39b9384c3d28b4) | mldangelo-oai |
| 2026-12-22 | [refactor(cli): share signal handling and listener cleanup (#4221)](https://github.com/openai/codex-security/commit/6206ec9fa87b0223a1da5a01786330afe3590ac2) | mldangelo-oai |
| 2026-12-22 | [fix(auth): preserve the selected authentication method during setup (…](https://github.com/openai/codex-security/commit/97f112a98a8b655a8326575d7b2e8ed9dd36e822) | mldangelo-oai |
| 2026-12-22 | [refactor(deep-scan): isolate worker configuration and runtime cleanup…](https://github.com/openai/codex-security/commit/16e72f97bf361b00fe20359756801fb939ce02fb) | mldangelo-oai |
| 2026-12-22 | [fix(deep-scan): keep existing worker inputs when exclusive creation f…](https://github.com/openai/codex-security/commit/d6b749b44dca72c073c0f039ed41a0d4ebed5541) | mldangelo-oai |
| 2026-12-22 | [refactor(evals): share argument parsing and runtime setup (#4213)](https://github.com/openai/codex-security/commit/109521c1d81aec41fc50aeebd6f58832d1bcf150) | mldangelo-oai |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
