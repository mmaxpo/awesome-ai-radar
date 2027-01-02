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
| ⭐ **Stars** | 83.9k |
| 🍴 **Forks** | 10.0k |
| 🐞 **Open issues + PRs** | [849](https://github.com/usestrix/strix/issues) |
| 💻 **Languages** | Python 79% · Go 11% · TypeScript 8% · Jinja 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agents` `artificial-intelligence` `cybersecurity` `penetration-testing` `ai-penetration-testing` `ai-pentesting` `ai-security` `bug-bounty` `ctf-tools` `cybersecurity-tools` `ethical-hacking` `llm-security` `offensive-security` `pentesting-tools` `red-teaming` `security-automation` `security` `code-quality` `ai-hacking` `hacking` |
| 🕒 **Last activity** | 2027-01-01 (yesterday) |
| 📅 **Created** | 2025-08-05 |
| 📦 **Latest release** | [v1.8.1](https://github.com/usestrix/strix/releases/tag/v1.8.1) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 20.2 MB |
| 🌐 **Website** | https://strix.ai |

## 📦 Recent releases

### [v1.8.1](https://github.com/usestrix/strix/releases/tag/v1.8.1)
<sub>2026-12-11 · 21d ago</sub>

> **What's Changed**
> * fix(shell): reject an exec_command call whose workdir is a runaway model turn by @ian-at-strix in https://github.com/usestrix/strix/pull/1875
> * Pause the scan when the LLM provider account is out of quota or credits by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1826
> * Add internal network pentesting skill by @bearsyankees in https://github.com/usestrix/strix/pull/1897
> * feat(llm): pick each sub-agent's model by effort with STRIX_EFFORT_LLMS by @aneesh-at-strix in https://github.com/usestrix/strix/pull/1899
> * fix(report): split a reported scan cost between agents by model price by @aneesh-at-strix in https://github.com/usestrix/strix/pull/1902
> …

### [v1.8.0](https://github.com/usestrix/strix/releases/tag/v1.8.0)
<sub>2026-11-30 · 1mo ago</sub>

> **What's Changed**
> * fix(tui): allow a longer startup when launching through go run by @aniyow07 in https://github.com/usestrix/strix/pull/1647
> * feat(skills): strengthen security impact-chain detection by @theo-at-strix in https://github.com/usestrix/strix/pull/1739
> * test(runner): give the mock settings a telemetry namespace by @seanturner83 in https://github.com/usestrix/strix/pull/1577
> * fix(proxy): correct the HTTPQL syntax in the list_requests tool description by @0xallam in https://github.com/usestrix/strix/pull/1747
> * fix(mcp): return non-matching tools when the catalog fits the limit by @bearsyankees in https://github.com/usestrix/strix/pull/1764
> …

### [v1.7.1](https://github.com/usestrix/strix/releases/tag/v1.7.1)
<sub>2026-11-10 · 1mo ago</sub>

> **What's Changed**
> * Stop the run after finish_pr_review by @ian-at-strix in https://github.com/usestrix/strix/pull/1451
> * Stop false "ended without calling finish_scan" error on PR reviews by @ian-at-strix in https://github.com/usestrix/strix/pull/1449
> * feat(cli): add -r and a title column to the resume picker by @ian-at-strix in https://github.com/usestrix/strix/pull/1450
> * feat(tui): set the terminal title to the scan target by @ian-at-strix in https://github.com/usestrix/strix/pull/1479
> * fix(logging): suppress Agents SDK PTY warning that interferes with TUI by @ian-at-strix in https://github.com/usestrix/strix/pull/1392
> …

### [v1.7.0](https://github.com/usestrix/strix/releases/tag/v1.7.0)
<sub>2026-10-05 · 2mo ago</sub>

> **What's Changed**
> * fix(models): frontier model check matches the model name only, never the provider route by @0xallam in https://github.com/usestrix/strix/pull/1280
> * feat(reporting): link HTTP exchange evidence by @bearsyankees in https://github.com/usestrix/strix/pull/1281
> * feat(prompts): require http_exchange_ids for proxy-validated findings by @0xallam in https://github.com/usestrix/strix/pull/1292
> * docs: add Vercel AI Gateway provider guide by @erulkey in https://github.com/usestrix/strix/pull/1254
> * fix(web_search): send only the agent's query to Exa search by @0xallam in https://github.com/usestrix/strix/pull/1306
> …

### [v1.6.2](https://github.com/usestrix/strix/releases/tag/v1.6.2)
<sub>2026-09-05 · 3mo ago</sub>

> **What's Changed**
> * fix(agents): stop parents waiting on finished non-interactive children by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1241
> * fix(cloud): print top-up instructions on 402 and guide oversize or ar… by @bearsyankees in https://github.com/usestrix/strix/pull/1242
> * fix(viewer): show stopped run status by @kusonooyasumi in https://github.com/usestrix/strix/pull/1249
> * feat(web_search): add Exa as a web search provider alongside Perplexity by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1270
> * fix(cli): join the import warm-up before the engine imports, drop the orphan purge by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1273
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [fix(resume): verify restored mounts and keep run records read-only (#…](https://github.com/usestrix/strix/commit/0477eb6ddb73f99919953f5784063da18a910fef) | bearsyankees |
| 2026-12-24 | [Support independent connections for sub-agent effort models (#2040)](https://github.com/usestrix/strix/commit/1435efc26a73d0fcf7f8f2e572c610980716d71d) | aneesh-at-strix |
| 2026-12-22 | [style: fix lint in LiteLLM environment setup](https://github.com/usestrix/strix/commit/cd443cebc7be1518a30fdc8e0c7b17bbc0528449) | yoni-at-strix |
| 2026-12-22 | [refactor(llm): handle Azure AI headers with a LiteLLM request hook](https://github.com/usestrix/strix/commit/add8c066ec4c79c8cfa9dfcad30469898ec7a46b) | yoni-at-strix |
| 2026-12-22 | [fix(llm): send the reasoning effort to models LiteLLM routes but has …](https://github.com/usestrix/strix/commit/1989dd2880cca901e2ec555382841621a5952f0c) | ian-at-strix |
| 2026-12-22 | [fix(llm): keep request headers out of the body on the azure_ai route …](https://github.com/usestrix/strix/commit/55bee311e8f3568526c759711b54f64702da14c8) | yoni-at-strix |
| 2026-12-22 | [test: replace fixed sleep delay in test_caido_handle.py (#2025)](https://github.com/usestrix/strix/commit/60da59cf2fd4105306089bbb5b13d2362ca22ecd) | mvanhorn |
| 2026-12-22 | [refactor(runner): check_same_provider, and a named model needs no effort](https://github.com/usestrix/strix/commit/1ee9ae17fec3c61d6f60fed71ad29c1e44511aef) | ian-at-strix |
| 2026-12-22 | [feat(runner): start a sub-agent on a named model at any effort](https://github.com/usestrix/strix/commit/bb3c3efd4e7e173247bd599dd8ce6de8d2591e21) | ian-at-strix |
| 2026-12-22 | [fix(approvals): keep reasoning on for models that require it (#2037)](https://github.com/usestrix/strix/commit/40703ea6764a21757b37d1083561e8ac45367553) | bearsyankees |

[See all commits ↗](https://github.com/usestrix/strix/commits)

## ⬇️ Get it

```bash
git clone https://github.com/usestrix/strix.git
```
