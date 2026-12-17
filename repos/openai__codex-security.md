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
| 🐞 **Open issues + PRs** | [182](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.14.1](https://github.com/openai/codex-security/releases/tag/action-v0.14.1) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 120.0 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.14.1](https://github.com/openai/codex-security/releases/tag/action-v0.14.1) — Codex Security GitHub Action 0.14.1
<sub>2026-12-16 · today</sub>

> GitHub Action for [Codex Security 0.14.1](https://github.com/openai/codex-security/releases/tag/npm-v0.14.1).
> Installs `@openai/codex-security@0.14.1`.
> ```yaml
> uses: openai/codex-security@74f7baedbf2fc3dd90470a0393658a08c47365af # action-v0.14.1
> ```

### [npm-v0.14.1](https://github.com/openai/codex-security/releases/tag/npm-v0.14.1) — Codex Security 0.14.1
<sub>2026-12-16 · today</sub>

> **Highlights**
> - **Dependency alerts.** Run [`cs dependency alerts . > alerts.sarif`](https://github.com/openai/codex-security/blob/npm-v0.14.1/sdk/typescript/docs/cli.md#export-dependency-alerts) to compare installed packages and lockfiles with OSV advisories. The CLI downloads advisory data and matches versions locally without calling a model. Each match points to the files that identify the affected version. Review the code to determine whether the vulnerability is reachable.
> - **Hosted repository and path scans** now accept reports from checkouts that had local changes before the scan started. In 0.14.0, a lockfile generated during setup could cause the CLI to reject the report after the scan finished. The [scan manifest](https://github.com/openai/codex-security/blob/npm-v0.14.1/sdk/typescript/docs/hosted-scans.md#wire-contract) records the revision and a snapshot digest for a `git_worktree` target.
> **Upgrade notes**
> No changes to CLI arguments or SDK calls are required. If you need the exact committed files, start with a clean checkout. Hosted scans still reject changes detected during execution. Committed diff scans still require a clean checkout.
> <details>
> …

### [action-v0.14.0](https://github.com/openai/codex-security/releases/tag/action-v0.14.0) — Codex Security GitHub Action 0.14.0
<sub>2026-12-16 · today</sub>

> GitHub Action for [Codex Security 0.14.0](https://github.com/openai/codex-security/releases/tag/npm-v0.14.0).
> Installs `@openai/codex-security@0.14.0`.
> ```yaml
> uses: openai/codex-security@59e195bd753b309ba06bfc3757e3fc324b3fc228 # action-v0.14.0
> ```

### [npm-v0.14.0](https://github.com/openai/codex-security/releases/tag/npm-v0.14.0) — Codex Security 0.14.0
<sub>2026-12-16 · today</sub>

> **Highlights**
> Use [`cs validate`](https://github.com/openai/codex-security/blob/npm-v0.14.0/sdk/typescript/docs/validation.md#quickstart) to check a finding, a CVE, or a package against your code. Run `cs validate findings.json` to check the findings together and get a verdict for each one. Use `cs validate CVE-2019-10744` to trace an advisory to callers in your code.
> - **Compare saved scans without a model call.** [`cs scans compare --skip-model`](https://github.com/openai/codex-security/blob/npm-v0.14.0/sdk/typescript/docs/cli.md#matching-saved-scans) uses finding IDs and saved matches. If an ID changed and there’s no saved match, the same issue can appear as both new and no longer observed.
> - **Resume interrupted scans.** After a temporary DNS or socket failure, eligible Standard scans keep their saved session and show the resume command. During a Deep Scan, the Codex plugin now shows the scan ID as soon as the host provides it.
> - **Keep hosted drafts with their parent.** A subagent that calls the draft tool first can no longer claim the parent’s unassigned scan when the host forwards the parent thread ID. A subagent can still write to a scan explicitly assigned to it.
> **Upgrade notes**
> …

### [action-v0.13.0](https://github.com/openai/codex-security/releases/tag/action-v0.13.0) — Codex Security GitHub Action 0.13.0
<sub>2026-12-10 · 6d ago</sub>

> GitHub Action for [Codex Security 0.13.0](https://github.com/openai/codex-security/releases/tag/npm-v0.13.0).
> Installs `@openai/codex-security@0.13.0`.
> ```yaml
> uses: openai/codex-security@48f0e9f4bb8cd01c5788ab5325a4a7b0bd872cfd # action-v0.13.0
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [fix(workbench): keep Windows scan history saved by the Python workben…](https://github.com/openai/codex-security/commit/362b6c15c866c81ed9ca77c9d94590840de392d6) | yuvrajtiwary-bitmesraece |
| 2026-12-17 | [fix(scan): cite distinct issues and preserve the evidence for attack …](https://github.com/openai/codex-security/commit/d1fcb8ab872ae76333e98f0d65dc49977e09d6eb) | utsav-oai |
| 2026-12-17 | [fix(sdk): preserve thread event checks at their call sites (#3953)](https://github.com/openai/codex-security/commit/ca4652d8d82b5f2e9ba6c3c88598e88eabacdda3) | mldangelo-oai |
| 2026-12-17 | [fix(activity): keep Windows file paths when checkout casing differs (…](https://github.com/openai/codex-security/commit/3c06bd76542202e6cca5254ae1c2c644b9fd11c0) | mldangelo-oai |
| 2026-12-17 | [feat(scans): show reviewed findings before a local scan finishes (#2671)](https://github.com/openai/codex-security/commit/303e0e30b34b4f665e470ef2612b2e9ffbdba5e0) | mldangelo-oai |
| 2026-12-17 | [perf(mcp): index saved scan surfaces only for proposed IDs (#3937)](https://github.com/openai/codex-security/commit/b2dd965a792b3413c5d252cff2059c2c2963a3ea) | mldangelo-oai |
| 2026-12-17 | [refactor(mcp): index scan draft reconciliation by task, rule and iden…](https://github.com/openai/codex-security/commit/d99c88449c3dab7b158efe7b9db8c5f536718d14) | mldangelo-oai |
| 2026-12-17 | [refactor(mcp): share evidence readers across reports and retained fin…](https://github.com/openai/codex-security/commit/9d6b82328273a504421f7487c3a7661d3878bea0) | mldangelo-oai |
| 2026-12-17 | [refactor(sdk): share progress ordering and track exact output reserva…](https://github.com/openai/codex-security/commit/c1c849d88dff904a4b8ad04189fe45d011df9348) | mldangelo-oai |
| 2026-12-17 | [refactor(cli): isolate thread configuration and reuse project server …](https://github.com/openai/codex-security/commit/1f8b65fbca166e5c9241064432b4e3b6244f2264) | mldangelo-oai |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
