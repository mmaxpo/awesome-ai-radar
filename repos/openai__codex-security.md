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
| 🐞 **Open issues + PRs** | [124](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 95% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.16.0](https://github.com/openai/codex-security/releases/tag/action-v0.16.0) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 115.3 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.16.0](https://github.com/openai/codex-security/releases/tag/action-v0.16.0) — Codex Security GitHub Action 0.16.0
<sub>2026-12-22 · today</sub>

> GitHub Action for [Codex Security 0.16.0](https://github.com/openai/codex-security/releases/tag/npm-v0.16.0).
> Installs `@openai/codex-security@0.16.0`.
> ```yaml
> uses: openai/codex-security@b50eed2de9111a7da8996b51af3bd1e07f45d40d # action-v0.16.0
> ```

### [npm-v0.16.0](https://github.com/openai/codex-security/releases/tag/npm-v0.16.0) — Codex Security 0.16.0
<sub>2026-12-22 · today</sub>

> **Highlights**
> `cs optimize-container` is now a regular CLI command. It can compare services deployed together, test batch jobs and estimate storage across hosts.
> - **Scan results.** Standard scans count each explicitly reviewed file once. [Scan comparisons](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#matching-saved-scans) mark a finding `resolved` only when every prior occurrence has a documented fix at the scanned commit and the review covered every affected location.
> - **Credential alerts.** Standard, Deep and diff scans can [skip standalone alerts for known-format API keys and tokens](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#checked-in-credentials) via `SECURITY.md`. Passwords and runtime leaks remain in scope. Diff scans use the base commit’s policy.
> - **Cloud publishing.** Preview and publish a [saved scanner import](https://github.com/openai/codex-security/blob/npm-v0.16.0/sdk/typescript/docs/cli.md#import-vendor-findings-locally) with `--import-id` without the original export. Cloud now accepts verified CrowdStrike Falcon Cloud Security 4.x IaC and Tenable One Code Repository findings.
> **Upgrade notes**
> …

### [action-v0.15.1](https://github.com/openai/codex-security/releases/tag/action-v0.15.1) — Codex Security GitHub Action 0.15.1
<sub>2026-12-21 · yesterday</sub>

> GitHub Action for [Codex Security 0.15.1](https://github.com/openai/codex-security/releases/tag/npm-v0.15.1).
> Installs `@openai/codex-security@0.15.1`.
> ```yaml
> uses: openai/codex-security@e863fe94ee352438e352b5250f9e68787ef91c4d # action-v0.15.1
> ```

### [npm-v0.15.1](https://github.com/openai/codex-security/releases/tag/npm-v0.15.1) — Codex Security 0.15.1
<sub>2026-12-21 · yesterday</sub>

> **Highlights**
> The [Fix Security Finding (Multipass) skill](https://github.com/openai/codex-security/blob/npm-v0.15.1/docs/multi-pass.md#propose-a-patch-in-the-plugin) can now propose a fix on hosts where it previously stopped because it couldn’t confirm isolation between Codex subagents. It returns a reviewed diff and leaves your checkout unchanged.
> - **Patch reviews.** When all subagent slots are busy, the skill queues work. It keeps the requested number of candidates and waits for three reviews of each patch before choosing a fix.
> - **Dependencies.** This release updates the libraries for interactive bulk scans, CSV imports and archive handling in the GitHub Action. It also updates system packages in the Wolfi image.
> **Upgrade notes**
> **Subagent isolation.** Each solver, reviewer and judge gets a fresh conversation and a separate working copy. On shared hosts, the skill relies on instructions to keep agents within their assignments. If you require enforced isolation, confirm that your host blocks access to other agents’ sessions and files before running the skill.
> …

### [action-v0.15.0](https://github.com/openai/codex-security/releases/tag/action-v0.15.0) — Codex Security GitHub Action 0.15.0
<sub>2026-12-21 · 2d ago</sub>

> GitHub Action for [Codex Security 0.15.0](https://github.com/openai/codex-security/releases/tag/npm-v0.15.0).
> Installs `@openai/codex-security@0.15.0`.
> ```yaml
> uses: openai/codex-security@108b849685b0f6d91b90e6da8cb55647f890678e # action-v0.15.0
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [fix(cli): preserve Details viewport for late worker events (#4255)](https://github.com/openai/codex-security/commit/46232456574ceaf6d387cc1f3163dc8e731e4bdf) | TheOutlandsDev |
| 2026-12-23 | [test(mcp): reuse environment, directory and executor fixtures (#4223)](https://github.com/openai/codex-security/commit/e1613b8d527e25a5f65d867fd0ac39b92e491829) | mldangelo-oai |
| 2026-12-23 | [fix(workbench): read scan progress before phase history migration (#4…](https://github.com/openai/codex-security/commit/5ae2163e475d22841292af29bc6d5a53fe73fb96) | mldangelo-oai |
| 2026-12-23 | [fix(output): escape terminal controls in saved scan logs (#4256)](https://github.com/openai/codex-security/commit/6950c206636edda9cbf7c24aaccb8b98de82deaa) | yuvrajtiwary-bitmesraece |
| 2026-12-23 | [chore(deps): align Codex and its TypeScript SDK on 0.180.0 (#4259)](https://github.com/openai/codex-security/commit/22ca3c42e7aa547a57e244ab7b89cc915dbedd6d) | dependabot[bot] |
| 2026-12-23 | [ci: align Bedrock examples on AWS credentials action 6.3.3 (#4258)](https://github.com/openai/codex-security/commit/b67c017448a5d790ad36eabff42edb127222ee77) | dependabot[bot] |
| 2026-12-23 | [ci: update taiki-e/install-action to 2.91.2 (#4257)](https://github.com/openai/codex-security/commit/97bbd80d40d7c1d42a759d062e2eeaf5070c914a) | dependabot[bot] |
| 2026-12-23 | [ci: align SARIF uploads on CodeQL Action 4.39.7 (#4237)](https://github.com/openai/codex-security/commit/bc27c3367996ed605cfcd4e3bbe2332c35dfd32b) | dependabot[bot] |
| 2026-12-23 | [chore(deps-dev): update React types to 19.3.4 (#4239)](https://github.com/openai/codex-security/commit/7c2b840e6985e6d805132ca259e9f348d4ed1b59) | dependabot[bot] |
| 2026-12-23 | [fix(sdk): stop reporting combined token totals past the safe integer …](https://github.com/openai/codex-security/commit/949a5daac4253cfe71e3d441cd297ac5ecb47ce2) | TangoEnSkai |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
