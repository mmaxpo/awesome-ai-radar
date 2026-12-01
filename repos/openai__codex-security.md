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
| 🐞 **Open issues + PRs** | [245](https://github.com/openai/codex-security/issues) |
| 💻 **Languages** | TypeScript 77% · Python 19% · JavaScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai-security` `application-security` `cli` `code-scanning` `codex` `codex-security` `cybersecurity` `devsecops` `nodejs` `npm` `openai` `sdk` `security` `typescript` `vulnerability-scanning` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2026-07-13 |
| 📦 **Latest release** | [action-v0.11.0](https://github.com/openai/codex-security/releases/tag/action-v0.11.0) — 2026-11-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 92.2 MB |
| 🌐 **Website** | https://developers.openai.com/codex/security |

## 📦 Recent releases

### [action-v0.11.0](https://github.com/openai/codex-security/releases/tag/action-v0.11.0) — Codex Security GitHub Action 0.11.0
<sub>2026-11-24 · 7d ago</sub>

> GitHub Action for [Codex Security 0.11.0](https://github.com/openai/codex-security/releases/tag/npm-v0.11.0).
> Installs `@openai/codex-security@0.11.0`.
> ```yaml
> uses: openai/codex-security@02c70601a70dde2d1c9c9867d4ead298370890d1 # action-v0.11.0
> ```

### [npm-v0.11.0](https://github.com/openai/codex-security/releases/tag/npm-v0.11.0) — Codex Security 0.11.0
<sub>2026-11-24 · 7d ago</sub>

> **Highlights**
> Codex Security 0.11.0 adds two opt-in ways to investigate a finding. You can check whether a dependency advisory applies to your code or ask AWS Continuum to assess a code finding in a deployed environment.
> - **Dependency investigations.** Set `CODEX_SECURITY_ENABLE_DEPENDENCY_EXPLOITABILITY=1` and run `cs exploitability check "$CVE_ID" --format html` from your checkout. You can also supply captured call stacks. The check asks an independent reviewer to verify the evidence. The report shows which advisory conditions are met and where the evidence is incomplete. [Experimental CLI guide](https://github.com/openai/codex-security/blob/npm-v0.11.0/sdk/typescript/docs/cli.md#experimental-dependency-investigations)
> - **AWS Continuum validation.** Select a trusted project file that configures Continuum. The CLI sends findings to AWS when you request validation. The packaged plugin submits them automatically after a Standard, Deep, or diff scan with that file. Check the destination first. Finding details can contain sensitive information. Local validation notes stay on the host by default. Codex severity and `--fail-on-severity` stay unchanged. [Choose what to send and resume a check](https://github.com/openai/codex-security/blob/npm-v0.11.0/docs/validation-providers.md)
> - **Patch and verify.** On the original host, `cs patch` and `cs verify-fix` can reuse current Continuum evidence. They distinguish issue-wide results from findings assessed individually and evaluate the fix independently. If a finding moves to another issue, rerun `cs validate --scan` with the original options to refresh it. Disputed verdicts and scores require newer evidence.
> - **Deep Scan on Windows.** Deep Scan retries a heartbeat or receipt update when another process briefly holds the file open. If the write fails, the previous file stays intact.
> …

### [action-v0.10.1](https://github.com/openai/codex-security/releases/tag/action-v0.10.1) — Codex Security GitHub Action 0.10.1
<sub>2026-11-18 · 13d ago</sub>

> GitHub Action for [Codex Security 0.10.1](https://github.com/openai/codex-security/releases/tag/npm-v0.10.1).
> Installs `@openai/codex-security@0.10.1`.
> ```yaml
> uses: openai/codex-security@bf650710f36c16936324efe250a49cdd9f2da037 # action-v0.10.1
> ```

### [npm-v0.10.1](https://github.com/openai/codex-security/releases/tag/npm-v0.10.1) — Codex Security 0.10.1
<sub>2026-11-18 · 13d ago</sub>

> **Highlights**
> - **Exclude paths from scans.** Run `cs scan . --exclude-path examples/` to exclude a directory from review in Standard, Deep, or diff scans. Repeat the flag for more paths, or set `scan.exclude_paths` in your project configuration. Paths are literal and relative to the repository. The scanner can still read excluded files for context and filters out findings whose locations all fall under excluded paths.
> - **Import scanner findings.** Use `cs import continuum` to collect AWS Continuum code issues with their supporting evidence. Attack-path analysis can use observations from the tested target when assessing reachability and severity. You can also import saved CrowdStrike Falcon Cloud Security IaC reports into your local workbench.
> - **Deep Scan.** When Codex blocks a worker request because of a misalignment policy violation, Deep Scan now stops and reports the refusal without retrying the request.
> - **Threat modeling.** When a route appears in a test or on a deleted line, the threat-modeling instructions now ask the scanner to verify that the application still serves it.
> **Upgrade notes**
> …

### [action-v0.10.0](https://github.com/openai/codex-security/releases/tag/action-v0.10.0) — Codex Security GitHub Action 0.10.0
<sub>2026-11-12 · 19d ago</sub>

> GitHub Action for [Codex Security 0.10.0](https://github.com/openai/codex-security/releases/tag/npm-v0.10.0).
> Installs `@openai/codex-security@0.10.0`.
> ```yaml
> uses: openai/codex-security@3bde66eda1a5c6b0c4cd245f51c16424c9374afb # action-v0.10.0
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [fix(scans): clarify completed scan coverage in history (#2904)](https://github.com/openai/codex-security/commit/d1ec6e5b15bf41792fdd063386689fa8525f6d15) | mukund-oai |
| 2026-12-01 | [fix(cli): attribute exploitability requests to the top-level command …](https://github.com/openai/codex-security/commit/dcd2cc7eeb0069cde0c33a7ccef9903652ab149a) | utsav-oai |
| 2026-11-30 | [fix(providers)!: remove the Cheaper Inference preset (#2885)](https://github.com/openai/codex-security/commit/81e1062836ef51bdde64749bdeae4266688459b8) | mldangelo-oai |
| 2026-11-30 | [feat(cli): assess package and sink hypotheses in interactive runs (#2…](https://github.com/openai/codex-security/commit/f07b54bcdea0a1eb36303e4dca739da04e5e1c9f) | utsav-oai |
| 2026-11-30 | [fix(reports): jump to the assessed sink and show omitted stack frames…](https://github.com/openai/codex-security/commit/de94d4090157279b3ccc0299528a9cb991405cd2) | utsav-oai |
| 2026-11-30 | [fix(cli): page oversized dependency investigation inputs (#2783)](https://github.com/openai/codex-security/commit/67f8f51510bf1a88d37719e45153e59a60e86907) | utsav-oai |
| 2026-11-30 | [fix(cli): let reviewed dependency claims cite command results (#2778)](https://github.com/openai/codex-security/commit/e355281b5215b012a30d9b3c3e123124445d0314) | utsav-oai |
| 2026-11-30 | [fix(exploitability): compare Python versions with release labels (#2818)](https://github.com/openai/codex-security/commit/bba963ce98f8c415d6846f4eb3be4ae98e8f2efe) | utsav-oai |
| 2026-11-30 | [fix!: remove sealedAt from scan manifests (#2733)](https://github.com/openai/codex-security/commit/8d3415ef57c0809bb779813b50bb787a26e3afc6) | ianw-oai |
| 2026-11-28 | [docs(cli): document experimental dependency exploitability (#2853)](https://github.com/openai/codex-security/commit/4370dd37a527d2a14845a4bb4aed180d6a3497c6) | utsav-oai |

[See all commits ↗](https://github.com/openai/codex-security/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/codex-security.git
```
