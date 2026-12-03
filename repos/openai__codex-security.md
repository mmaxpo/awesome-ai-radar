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
| ⭐ **Stars** | 14.5k |
| 🍴 **Forks** | 1.2k |
| 🐞 **Open issues + PRs** | [254](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 77% · Python 19% · JavaScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.12.0](https://github.com/openai/codex-security/releases/tag/action-v0.12.0) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 91.2 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.12.0](https://github.com/openai/codex-security/releases/tag/action-v0.12.0) — Codex Security GitHub Action 0.12.0
<sub>2026-12-03 · today</sub>

> GitHub Action for [Codex Security 0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0).
> Installs `@openai/codex-security@0.12.0`.
> ```yaml
> uses: openai/codex-security@4b8be6b1702d3da42decf171623941c8c0e3d173 # action-v0.12.0
> ```

### [npm-v0.12.0](https://github.com/openai/codex-security/releases/tag/npm-v0.12.0) — Codex Security 0.12.0
<sub>2026-12-03 · today</sub>

> **Highlights**
> Codex Security 0.12.0 fixes diff scans that could stop before Git listed the changed files. The plugin uses Node’s filesystem APIs to prepare scans and open saved reports, so these operations work when a desktop runtime blocks native add-ons.
> - **OpenAI scan defaults.** New scans use `gpt-6.1-sol` with `high` reasoning effort in the CLI, SDK, and GitHub Action. To keep the previous settings, pass `--model gpt-5.6-sol --effort xhigh` or set the equivalent SDK or Action inputs. [Scan settings](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/cli.md#runtime-configuration-and-worker-limits)
> - **Dependency investigations.** The experimental `cs exploitability check` combines evidence from your checkout and optional captured call stacks into one independently reviewed result per vulnerability. The report lists the supporting calls and open questions. A hosted agent can use the instructions from `cs exploitability run skill` to submit its own assessment. The report records its review status as `not_reviewed`. [Investigation guide](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/dependency-exploitability.md)
> - **Hosted scans.** Run `cs scan --diff REF --host` against a clean checkout of the head commit. Hosts can specify a base commit with `baseRevision` and exclude files or directories with `scope.excludePaths`. Upgrade the hosted CLI before sending the new fields. [Hosted scan protocol](https://github.com/openai/codex-security/blob/npm-v0.12.0/sdk/typescript/docs/hosted-scans.md#wire-contract)
> <details>
> …

### [action-v0.11.0](https://github.com/openai/codex-security/releases/tag/action-v0.11.0) — Codex Security GitHub Action 0.11.0
<sub>2026-11-24 · 8d ago</sub>

> GitHub Action for [Codex Security 0.11.0](https://github.com/openai/codex-security/releases/tag/npm-v0.11.0).
> Installs `@openai/codex-security@0.11.0`.
> ```yaml
> uses: openai/codex-security@02c70601a70dde2d1c9c9867d4ead298370890d1 # action-v0.11.0
> ```

### [npm-v0.11.0](https://github.com/openai/codex-security/releases/tag/npm-v0.11.0) — Codex Security 0.11.0
<sub>2026-11-24 · 8d ago</sub>

> **Highlights**
> Codex Security 0.11.0 adds two opt-in ways to investigate a finding. You can check whether a dependency advisory applies to your code or ask AWS Continuum to assess a code finding in a deployed environment.
> - **Dependency investigations.** Set `CODEX_SECURITY_ENABLE_DEPENDENCY_EXPLOITABILITY=1` and run `cs exploitability check "$CVE_ID" --format html` from your checkout. You can also supply captured call stacks. The check asks an independent reviewer to verify the evidence. The report shows which advisory conditions are met and where the evidence is incomplete. [Experimental CLI guide](https://github.com/openai/codex-security/blob/npm-v0.11.0/sdk/typescript/docs/cli.md#experimental-dependency-investigations)
> - **AWS Continuum validation.** Select a trusted project file that configures Continuum. The CLI sends findings to AWS when you request validation. The packaged plugin submits them automatically after a Standard, Deep, or diff scan with that file. Check the destination first. Finding details can contain sensitive information. Local validation notes stay on the host by default. Codex severity and `--fail-on-severity` stay unchanged. [Choose what to send and resume a check](https://github.com/openai/codex-security/blob/npm-v0.11.0/docs/validation-providers.md)
> - **Patch and verify.** On the original host, `cs patch` and `cs verify-fix` can reuse current Continuum evidence. They distinguish issue-wide results from findings assessed individually and evaluate the fix independently. If a finding moves to another issue, rerun `cs validate --scan` with the original options to refresh it. Disputed verdicts and scores require newer evidence.
> - **Deep Scan on Windows.** Deep Scan retries a heartbeat or receipt update when another process briefly holds the file open. If the write fails, the previous file stays intact.
> …

### [action-v0.10.1](https://github.com/openai/codex-security/releases/tag/action-v0.10.1) — Codex Security GitHub Action 0.10.1
<sub>2026-11-18 · 14d ago</sub>

> GitHub Action for [Codex Security 0.10.1](https://github.com/openai/codex-security/releases/tag/npm-v0.10.1).
> Installs `@openai/codex-security@0.10.1`.
> ```yaml
> uses: openai/codex-security@bf650710f36c16936324efe250a49cdd9f2da037 # action-v0.10.1
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [fix: revert GPT-6.1 Sol scan defaults (#2928)](https://github.com/openai/codex-security/commit/2fc92f4a844f71f3760bf694129b81b430281669) | ianw-oai |
| 2026-12-03 | [refactor(dependencies)!: use one investigation workflow for captured …](https://github.com/openai/codex-security/commit/6e6773ae5bb75c51b5327df8433d05d9bdc0976a) | utsav-oai |
| 2026-12-02 | [fix(cli): bind hosted scans to the executor thread before saving draf…](https://github.com/openai/codex-security/commit/82083e14233cc5e05ab1cc33ca1c5dea136d89bb) | wholley-oai |
| 2026-12-02 | [chore(release): 0.12.0](https://github.com/openai/codex-security/commit/1d4e251dc53cb6a745ee2dc9ab8c3321591f58e7) | github-actions[bot] |
| 2026-12-02 | [fix(plugin): remove native addons from the CLI and desktop releases (…](https://github.com/openai/codex-security/commit/022875a1fc9e2e4cc34f4365ab4b35e02a931289) | ianw-oai |
| 2026-12-02 | [fix(windows): verify credential ACLs without PowerShell (#2905)](https://github.com/openai/codex-security/commit/e84afffaedfca82851c1cb22d44924c17007fa2a) | mukund-oai |
| 2026-12-02 | [feat: support exclusions in hosted scans (#2735)](https://github.com/openai/codex-security/commit/0252b539fab49a8d30d7e5f8065b4cb1d1d1a10d) | wholley-oai |
| 2026-12-02 | [feat(exploitability): share investigation skill and version tools wit…](https://github.com/openai/codex-security/commit/95d8e6fab329b99cf6c2d8e5ae4fd67b2177c2ce) | utsav-oai |
| 2026-12-02 | [test(windows): isolate native CLI preflight state (#2909)](https://github.com/openai/codex-security/commit/c8fdcdf688b42653da94107d1f4459d096863b8e) | gero-oai |
| 2026-12-02 | [feat(scan): support --host for committed diffs (#2915)](https://github.com/openai/codex-security/commit/88f032bbd7fb3c6dafce9c44de037fa1b8522d23) | mluck-openai |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
