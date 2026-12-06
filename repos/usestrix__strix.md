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
| ⭐ **Stars** | 79.3k |
| 🍴 **Forks** | 9.2k |
| 🐞 **Open issues + PRs** | [705](https://github.com/usestrix/strix/issues) |
| 💻 **Languages** | Python 79% · Go 11% · TypeScript 8% · Jinja 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agents` `artificial-intelligence` `cybersecurity` `penetration-testing` `ai-penetration-testing` `ai-pentesting` `ai-security` `bug-bounty` `ctf-tools` `cybersecurity-tools` `ethical-hacking` `llm-security` `offensive-security` `pentesting-tools` `red-teaming` `security-automation` `security` `code-quality` `ai-hacking` `hacking` |
| 🕒 **Last activity** | 2026-12-04 (yesterday) |
| 📅 **Created** | 2025-08-05 |
| 📦 **Latest release** | [v1.8.0](https://github.com/usestrix/strix/releases/tag/v1.8.0) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 18.8 MB |
| 🌐 **Website** | https://strix.ai |

## 📦 Recent releases

### [v1.8.0](https://github.com/usestrix/strix/releases/tag/v1.8.0)
<sub>2026-11-30 · 5d ago</sub>

> **What's Changed**
> * fix(tui): allow a longer startup when launching through go run by @aniyow07 in https://github.com/usestrix/strix/pull/1647
> * feat(skills): strengthen security impact-chain detection by @theo-at-strix in https://github.com/usestrix/strix/pull/1739
> * test(runner): give the mock settings a telemetry namespace by @seanturner83 in https://github.com/usestrix/strix/pull/1577
> * fix(proxy): correct the HTTPQL syntax in the list_requests tool description by @0xallam in https://github.com/usestrix/strix/pull/1747
> * fix(mcp): return non-matching tools when the catalog fits the limit by @bearsyankees in https://github.com/usestrix/strix/pull/1764
> …

### [v1.7.1](https://github.com/usestrix/strix/releases/tag/v1.7.1)
<sub>2026-11-10 · 25d ago</sub>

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

### [v1.6.1](https://github.com/usestrix/strix/releases/tag/v1.6.1)
<sub>2026-09-02 · 3mo ago</sub>

> **What's Changed**
> * skills: reference new cloud cli by @bearsyankees in https://github.com/usestrix/strix/pull/1227
> * MCP call errors no longer quarantine the connection by @yoni-at-strix in https://github.com/usestrix/strix/pull/1228
> * fix(tui): run environment and model checks on the no-target start screen by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1232
> * fix(ci): make the pre-commit mypy hook and the test suite pass on a fresh checkout by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1234
> * fix(config): merge env into cli-config.json and invalidate the linked LLM connection on change by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1236
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [chore(report): log how long each duplicate check takes](https://github.com/usestrix/strix/commit/8215c77901eb6db6aa31aa719483460b0b9cf8a4) | ian-at-strix |
| 2026-12-04 | [fix(report): re-check reports filed during a duplicate check instead …](https://github.com/usestrix/strix/commit/7c19539814e2fcaed6c30ae851eebec4c8ec9cdd) | ian-at-strix |
| 2026-12-04 | [fix(report): hold a lock across the duplicate check and the insert](https://github.com/usestrix/strix/commit/fb0f23e51fb487300385220647b5ed7728c70a5f) | ian-at-strix |
| 2026-12-04 | [feat(tui): add live prompt history (#1890)](https://github.com/usestrix/strix/commit/7995bcf9cd253c814e8044cc8f27d49b23397136) | yoni-at-strix |
| 2026-12-03 | [Show sub-agent models in headless progress and routed effort in the T…](https://github.com/usestrix/strix/commit/4033e02a6fb10d75f88a2ce4604b188da236e075) | aneesh-at-strix |
| 2026-12-03 | [fix(report): split a reported scan cost between agents by model price…](https://github.com/usestrix/strix/commit/53e0ca16bde47f78bac0f09357d1a9ae1cbbb5cc) | aneesh-at-strix |
| 2026-12-03 | [feat(llm): pick each sub-agent's model by effort with STRIX_EFFORT_LL…](https://github.com/usestrix/strix/commit/59dd625422f50509cdda4775113e5da9ef9c4ef5) | aneesh-at-strix |
| 2026-12-02 | [feat(skills): add internal corporate network pentesting skill (#1897)](https://github.com/usestrix/strix/commit/95686be728ff93e515a6d0b165305b26b6d2b007) | bearsyankees |
| 2026-12-02 | [Test that LiteLLM-mapped OpenAI quota errors are still classified](https://github.com/usestrix/strix/commit/36f8b2be9ab892d722147e09016541c2233c5a79) | 0xallam |
| 2026-12-02 | [Make the provider-quota pause opt-in and name it in the TUI](https://github.com/usestrix/strix/commit/c71b776e9b220caa9170abcef6bb2eb7abe50ff0) | 0xallam |

[See all commits ↗](https://github.com/usestrix/strix/commits)

## ⬇️ Get it

```bash
git clone https://github.com/usestrix/strix.git
```
