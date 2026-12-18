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
| 🐞 **Open issues + PRs** | [158](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 96% · JavaScript 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.14.1](https://github.com/openai/codex-security/releases/tag/action-v0.14.1) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 116.5 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.14.1](https://github.com/openai/codex-security/releases/tag/action-v0.14.1) — Codex Security GitHub Action 0.14.1
<sub>2026-12-16 · yesterday</sub>

> GitHub Action for [Codex Security 0.14.1](https://github.com/openai/codex-security/releases/tag/npm-v0.14.1).
> Installs `@openai/codex-security@0.14.1`.
> ```yaml
> uses: openai/codex-security@74f7baedbf2fc3dd90470a0393658a08c47365af # action-v0.14.1
> ```

### [npm-v0.14.1](https://github.com/openai/codex-security/releases/tag/npm-v0.14.1) — Codex Security 0.14.1
<sub>2026-12-16 · yesterday</sub>

> **Highlights**
> - **Dependency alerts.** Run [`cs dependency alerts . > alerts.sarif`](https://github.com/openai/codex-security/blob/npm-v0.14.1/sdk/typescript/docs/cli.md#export-dependency-alerts) to compare installed packages and lockfiles with OSV advisories. The CLI downloads advisory data and matches versions locally without calling a model. Each match points to the files that identify the affected version. Review the code to determine whether the vulnerability is reachable.
> - **Hosted repository and path scans** now accept reports from checkouts that had local changes before the scan started. In 0.14.0, a lockfile generated during setup could cause the CLI to reject the report after the scan finished. The [scan manifest](https://github.com/openai/codex-security/blob/npm-v0.14.1/sdk/typescript/docs/hosted-scans.md#wire-contract) records the revision and a snapshot digest for a `git_worktree` target.
> **Upgrade notes**
> No changes to CLI arguments or SDK calls are required. If you need the exact committed files, start with a clean checkout. Hosted scans still reject changes detected during execution. Committed diff scans still require a clean checkout.
> <details>
> …

### [action-v0.14.0](https://github.com/openai/codex-security/releases/tag/action-v0.14.0) — Codex Security GitHub Action 0.14.0
<sub>2026-12-16 · yesterday</sub>

> GitHub Action for [Codex Security 0.14.0](https://github.com/openai/codex-security/releases/tag/npm-v0.14.0).
> Installs `@openai/codex-security@0.14.0`.
> ```yaml
> uses: openai/codex-security@59e195bd753b309ba06bfc3757e3fc324b3fc228 # action-v0.14.0
> ```

### [npm-v0.14.0](https://github.com/openai/codex-security/releases/tag/npm-v0.14.0) — Codex Security 0.14.0
<sub>2026-12-16 · yesterday</sub>

> **Highlights**
> Use [`cs validate`](https://github.com/openai/codex-security/blob/npm-v0.14.0/sdk/typescript/docs/validation.md#quickstart) to check a finding, a CVE, or a package against your code. Run `cs validate findings.json` to check the findings together and get a verdict for each one. Use `cs validate CVE-2019-10744` to trace an advisory to callers in your code.
> - **Compare saved scans without a model call.** [`cs scans compare --skip-model`](https://github.com/openai/codex-security/blob/npm-v0.14.0/sdk/typescript/docs/cli.md#matching-saved-scans) uses finding IDs and saved matches. If an ID changed and there’s no saved match, the same issue can appear as both new and no longer observed.
> - **Resume interrupted scans.** After a temporary DNS or socket failure, eligible Standard scans keep their saved session and show the resume command. During a Deep Scan, the Codex plugin now shows the scan ID as soon as the host provides it.
> - **Keep hosted drafts with their parent.** A subagent that calls the draft tool first can no longer claim the parent’s unassigned scan when the host forwards the parent thread ID. A subagent can still write to a scan explicitly assigned to it.
> **Upgrade notes**
> …

### [action-v0.13.0](https://github.com/openai/codex-security/releases/tag/action-v0.13.0) — Codex Security GitHub Action 0.13.0
<sub>2026-12-10 · 7d ago</sub>

> GitHub Action for [Codex Security 0.13.0](https://github.com/openai/codex-security/releases/tag/npm-v0.13.0).
> Installs `@openai/codex-security@0.13.0`.
> ```yaml
> uses: openai/codex-security@48f0e9f4bb8cd01c5788ab5325a4a7b0bd872cfd # action-v0.13.0
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [feat(findings): browse finding history by repository or scan (#275)](https://github.com/openai/codex-security/commit/4486ec346b133eb8328047b709124f849d53385f) | mldangelo-oai |
| 2026-12-18 | [fix(deep-scan): verify the compact prompt and model catalog on resume…](https://github.com/openai/codex-security/commit/975363d4c9a59dbcb23ec0d662f7b686ae9c7e72) | mldangelo-oai |
| 2026-12-18 | [feat(scan): identify bundled instructions in saved scan manifests (#2…](https://github.com/openai/codex-security/commit/b8652814c9ab2695cfdd813b897a19217be702dd) | mldangelo-oai |
| 2026-12-18 | [feat(imports): detect scanner reports from a single snapshot (#3077)](https://github.com/openai/codex-security/commit/42fb95f13fd2fcfff37086b9e750a507ee6175bb) | mldangelo-oai |
| 2026-12-18 | [fix(patch): check worker sign-in before remediation starts (#2741)](https://github.com/openai/codex-security/commit/9480b705af591664f2e070ae358a8ff405424702) | mldangelo-oai |
| 2026-12-18 | [ci(release): rebuild the GitHub Action in a read-only job (#3030)](https://github.com/openai/codex-security/commit/4c7065e2f90fac8f30b06b3e732bcadb36bc3823) | mldangelo-oai |
| 2026-12-18 | [ci(release): limit npm publishing credentials to new releases (#3029)](https://github.com/openai/codex-security/commit/9d0f60f7d7e6d493ea4bb700bc39cb0f5b5ae2b4) | mldangelo-oai |
| 2026-12-18 | [fix(action): load the artifact SDK only when a report is ready to upl…](https://github.com/openai/codex-security/commit/2771300907c4245f0ec03703716bd272c6041432) | mldangelo-oai |
| 2026-12-18 | [perf(wolfi): reuse cached APKs when staging the Melange builder (#3064)](https://github.com/openai/codex-security/commit/21ef2bc7220035bfb84b026c5fab191048ae61f1) | mldangelo-oai |
| 2026-12-18 | [test(sdk): follow a Deep Scan from worker draft to final report (#3118)](https://github.com/openai/codex-security/commit/9fa333379799fb1458f703c32b275d1f7a056b47) | mldangelo-oai |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
