# usestrix/strix

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/usestrix/strix)

> Open-source AI penetration testing tool to find and fix your app’s vulnerabilities.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🛡 Security & OSINT |
| **Project** | — |
| **Why it's worth a look** | AI penetration testing to find and fix app vulnerabilities |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 78.2k |
| 🍴 **Forks** | 9.0k |
| 🐞 **Open issues + PRs** | [661](https://github.com/usestrix/strix/issues) |
| 💻 **Languages** | Python 79% · Go 11% · TypeScript 8% · Jinja 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agents` `artificial-intelligence` `cybersecurity` `penetration-testing` `ai-penetration-testing` `ai-pentesting` `ai-security` `bug-bounty` `ctf-tools` `cybersecurity-tools` `ethical-hacking` `llm-security` `offensive-security` `pentesting-tools` `red-teaming` `security-automation` `security` `code-quality` `ai-hacking` `hacking` |
| 🕒 **Last activity** | 2026-11-27 (yesterday) |
| 📅 **Created** | 2025-08-05 |
| 📦 **Latest release** | [v1.7.1](https://github.com/usestrix/strix/releases/tag/v1.7.1) — 2026-11-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 18.1 MB |
| 🌐 **Website** | https://strix.ai |

## 📦 Recent releases

### [v1.7.1](https://github.com/usestrix/strix/releases/tag/v1.7.1)
<sub>2026-11-10 · 18d ago</sub>

> **What's Changed**
> * Stop the run after finish_pr_review by @ian-at-strix in https://github.com/usestrix/strix/pull/1451
> * Stop false "ended without calling finish_scan" error on PR reviews by @ian-at-strix in https://github.com/usestrix/strix/pull/1449
> * feat(cli): add -r and a title column to the resume picker by @ian-at-strix in https://github.com/usestrix/strix/pull/1450
> * feat(tui): set the terminal title to the scan target by @ian-at-strix in https://github.com/usestrix/strix/pull/1479
> * fix(logging): suppress Agents SDK PTY warning that interferes with TUI by @ian-at-strix in https://github.com/usestrix/strix/pull/1392
> …

### [v1.7.0](https://github.com/usestrix/strix/releases/tag/v1.7.0)
<sub>2026-10-05 · 1mo ago</sub>

> **What's Changed**
> * fix(models): frontier model check matches the model name only, never the provider route by @0xallam in https://github.com/usestrix/strix/pull/1280
> * feat(reporting): link HTTP exchange evidence by @bearsyankees in https://github.com/usestrix/strix/pull/1281
> * feat(prompts): require http_exchange_ids for proxy-validated findings by @0xallam in https://github.com/usestrix/strix/pull/1292
> * docs: add Vercel AI Gateway provider guide by @erulkey in https://github.com/usestrix/strix/pull/1254
> * fix(web_search): send only the agent's query to Exa search by @0xallam in https://github.com/usestrix/strix/pull/1306
> …

### [v1.6.2](https://github.com/usestrix/strix/releases/tag/v1.6.2)
<sub>2026-09-05 · 2mo ago</sub>

> **What's Changed**
> * fix(agents): stop parents waiting on finished non-interactive children by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1241
> * fix(cloud): print top-up instructions on 402 and guide oversize or ar… by @bearsyankees in https://github.com/usestrix/strix/pull/1242
> * fix(viewer): show stopped run status by @kusonooyasumi in https://github.com/usestrix/strix/pull/1249
> * feat(web_search): add Exa as a web search provider alongside Perplexity by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1270
> * fix(cli): join the import warm-up before the engine imports, drop the orphan purge by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1273
> …

### [v1.6.1](https://github.com/usestrix/strix/releases/tag/v1.6.1)
<sub>2026-09-02 · 2mo ago</sub>

> **What's Changed**
> * skills: reference new cloud cli by @bearsyankees in https://github.com/usestrix/strix/pull/1227
> * MCP call errors no longer quarantine the connection by @yoni-at-strix in https://github.com/usestrix/strix/pull/1228
> * fix(tui): run environment and model checks on the no-target start screen by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1232
> * fix(ci): make the pre-commit mypy hook and the test suite pass on a fresh checkout by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1234
> * fix(config): merge env into cli-config.json and invalidate the linked LLM connection on change by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1236
> …

### [v1.6.0](https://github.com/usestrix/strix/releases/tag/v1.6.0)
<sub>2026-09-01 · 2mo ago</sub>

> **What's Changed**
> * Fix LiteLLM cost model resolution by @bearsyankees in https://github.com/usestrix/strix/pull/1069
> * feat: place caller-provided files into the sandbox workspace (`extra_files`, `--workspace-file`) by @yoni-at-strix in https://github.com/usestrix/strix/pull/1085
> * feat(reporting): contextual CVSS breakdown on dependency reports by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1091
> * feat(reporting): require contextual CVSS and usage evidence on dependency reports by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1092
> * handle resume tokens gracefully by @bearsyankees in https://github.com/usestrix/strix/pull/1097
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-27 | [fix(runtime): keep the ncat fallback proxy loopback-only](https://github.com/usestrix/strix/commit/aa66dc203809235d11a3d117a9f8d524a1d741ee) | 0xallam |
| 2026-11-27 | [fix(runtime): fall back to ncat when the sandbox has no mitmdump](https://github.com/usestrix/strix/commit/cc9f34cbdbc3e2ad6be39b44a479d698a4c156e6) | 0xallam |
| 2026-11-27 | [fix(runtime): start the fallback proxy after the sandbox entrypoint](https://github.com/usestrix/strix/commit/68767f60639f5d0aca0862d4ef7a0f8ce6107c84) | devin-ai-integration[bot] |
| 2026-11-27 | [fix(runtime): pass plain HTTP methods through the fallback proxy](https://github.com/usestrix/strix/commit/9b5a6dd05fe8d90d60c1a70ffbaeea8243426ff4) | devin-ai-integration[bot] |
| 2026-11-27 | [fix(runtime): keep sandbox traffic working when the Caido bootstrap f…](https://github.com/usestrix/strix/commit/19989e905de0768bed9ba5fdd93d8daafa82168f) | 0xallam |
| 2026-11-27 | [feat(runtime): allow a sandbox without the Caido proxy](https://github.com/usestrix/strix/commit/f170822fc1917d747d4d28f2a69135163341d50e) | 0xallam |
| 2026-11-27 | [fix(runtime): log a failed Caido bootstrap](https://github.com/usestrix/strix/commit/789c22e6c176e72b2e83c3ee9090f5e703148e53) | ian-at-strix |
| 2026-11-25 | [Add bulk finding retest command to cloud CLI (#1825)](https://github.com/usestrix/strix/commit/9ed84f99c8f13fc921baebc59e0c696108cfab3e) | bearsyankees |
| 2026-11-24 | [Judge input typed into a shell on what is typed](https://github.com/usestrix/strix/commit/935f82350782cdf15d70cbcb3e6d7e48f49071c2) | yoni-at-strix |
| 2026-11-24 | [Save each test object's details and the agent that made it in the export](https://github.com/usestrix/strix/commit/30cceb56a58aef122a054892759a68de16c47113) | yoni-at-strix |

[See all commits ↗](https://github.com/usestrix/strix/commits)

## ⬇️ Get it

```bash
git clone https://github.com/usestrix/strix.git
```
