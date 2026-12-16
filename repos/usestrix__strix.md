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
| ⭐ **Stars** | 80.6k |
| 🍴 **Forks** | 9.4k |
| 🐞 **Open issues + PRs** | [744](https://github.com/usestrix/strix/issues) |
| 💻 **Languages** | Python 79% · Go 11% · TypeScript 8% · Jinja 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agents` `artificial-intelligence` `cybersecurity` `penetration-testing` `ai-penetration-testing` `ai-pentesting` `ai-security` `bug-bounty` `ctf-tools` `cybersecurity-tools` `ethical-hacking` `llm-security` `offensive-security` `pentesting-tools` `red-teaming` `security-automation` `security` `code-quality` `ai-hacking` `hacking` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2025-08-05 |
| 📦 **Latest release** | [v1.8.1](https://github.com/usestrix/strix/releases/tag/v1.8.1) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 19.4 MB |
| 🌐 **Website** | https://strix.ai |

## 📦 Recent releases

### [v1.8.1](https://github.com/usestrix/strix/releases/tag/v1.8.1)
<sub>2026-12-11 · 4d ago</sub>

> **What's Changed**
> * fix(shell): reject an exec_command call whose workdir is a runaway model turn by @ian-at-strix in https://github.com/usestrix/strix/pull/1875
> * Pause the scan when the LLM provider account is out of quota or credits by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1826
> * Add internal network pentesting skill by @bearsyankees in https://github.com/usestrix/strix/pull/1897
> * feat(llm): pick each sub-agent's model by effort with STRIX_EFFORT_LLMS by @aneesh-at-strix in https://github.com/usestrix/strix/pull/1899
> * fix(report): split a reported scan cost between agents by model price by @aneesh-at-strix in https://github.com/usestrix/strix/pull/1902
> …

### [v1.8.0](https://github.com/usestrix/strix/releases/tag/v1.8.0)
<sub>2026-11-30 · 15d ago</sub>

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
| 2026-12-14 | [fix(image): install the brotli CVE fix from Kali instead of a removed…](https://github.com/usestrix/strix/commit/394a652971850271bb838fd6e3976199bc7415ef) | bearsyankees |
| 2026-12-14 | [refactor(agents): merge overlapping process-cleanup tests and trim do…](https://github.com/usestrix/strix/commit/9a282b5e7eb7b687549dd16e858f3607413137f1) | devin-ai-integration[bot] |
| 2026-12-14 | [fix(agents): leave a stopped sub-agent's processes alone once it is w…](https://github.com/usestrix/strix/commit/f8e3855cb99512666e9b6515a0f90960edea066b) | devin-ai-integration[bot] |
| 2026-12-14 | [fix(agents): keep login-shell behaviour for tagged commands](https://github.com/usestrix/strix/commit/52a8e65e9c5892ec88642bfb2676a0a60f389ee7) | devin-ai-integration[bot] |
| 2026-12-14 | [fix(agents): reap a parked sub-agent when stop_agent stops it](https://github.com/usestrix/strix/commit/a3f4e8b4a98826b4abd31219885949f1c265881c) | devin-ai-integration[bot] |
| 2026-12-14 | [fix(agents): start the tagged shell with the agent id already in its …](https://github.com/usestrix/strix/commit/d4200e64f36da7deffa6496518588b05d2fbf823) | devin-ai-integration[bot] |
| 2026-12-14 | [fix(agents): stop a sub-agent's sandbox processes when it ends](https://github.com/usestrix/strix/commit/3e3e15b475491fe31349139519d23b9fb0bf65f5) | devin-ai-integration[bot] |
| 2026-12-13 | [fix(prompts): cover child processes and shared servers in cleanup gui…](https://github.com/usestrix/strix/commit/6fd105fb8ed968a7c9f1a9e850c720f64f6e8053) | devin-ai-integration[bot] |
| 2026-12-13 | [feat(prompts): instruct agents to clean up spawned background processes](https://github.com/usestrix/strix/commit/aab9525d55c15b1d74138dc7eaa9ac771dac236b) | devin-ai-integration[bot] |
| 2026-12-11 | [Chore/str 3382 release v1.8.1 (#1967)](https://github.com/usestrix/strix/commit/0ac7e0ee646a00a29edbd771ef265141e39dc207) | bearsyankees |

[See all commits ↗](https://github.com/usestrix/strix/commits)

## ⬇️ Get it

```bash
git clone https://github.com/usestrix/strix.git
```
