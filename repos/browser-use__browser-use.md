# browser-use/browser-use

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/browser-use/browser-use)

> Browser Use: open source browser agent infrastructure

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Python library for AI browser agents |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 122.7k |
| 🍴 **Forks** | 13.7k |
| 🐞 **Open issues + PRs** | [589](https://github.com/browser-use/browser-use/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `ai-agents` `ai-tools` `browser-automation` `python` `browser-use` `playwright` `browser-agent` `cdp` `cloud-browser` `computer-use` `headless-browser` `mcp` `remote-browser` `stealth-browser` `web-automation` `web-scraping` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2024-10-31 |
| 📦 **Latest release** | [1.0.11](https://github.com/browser-use/browser-use/releases/tag/1.0.11) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 42.8 MB |
| 🌐 **Website** | https://browser-use.com |

## 📦 Recent releases

### [1.0.11](https://github.com/browser-use/browser-use/releases/tag/1.0.11)
<sub>2026-12-02 · yesterday</sub>

> **What's Changed**
> * Use browser-harness 0.1.14: captcha in CLI and MCP by @gregpr07 in https://github.com/browser-use/browser-use/pull/6434
> * One Browser Use: --mcp is browser_exec, captcha events in CLI and MCP by @gregpr07 in https://github.com/browser-use/browser-use/pull/6419
> * One CLI: use harness page_info/http_get/telemetry when available by @gregpr07 in https://github.com/browser-use/browser-use/pull/6428
> * release 1.0.11: browser-harness 0.1.14 (captcha in CLI and MCP) by @sarath-menon in https://github.com/browser-use/browser-use/pull/6594
> **Full Changelog**: https://github.com/browser-use/browser-use/compare/1.0.10...1.0.11

### [1.0.10](https://github.com/browser-use/browser-use/releases/tag/1.0.10) — browser-use 1.0.10
<sub>2026-11-30 · 3d ago</sub>

> `pip install 'browser-use==1.0.10'`
> - Security: `pillow==13.0.0` (was 12.3.0). It fixes the open Pillow advisories.
> - `browser-harness==0.1.13.1` (was 0.1.13): the same code with the `pillow==13.0.0` pin.
> No source change.

### [1.0.9](https://github.com/browser-use/browser-use/releases/tag/1.0.9) — browser-use 1.0.9
<sub>2026-11-26 · 7d ago</sub>

> `pip install 'browser-use==1.0.9'`
> - `rotate_proxy(country=None)`: the same Browser Use cloud browser gets a new exit IP, and its tabs, cookies and logins stay. It works over the browser's own connection with no API key; the API is only a fallback. The agent is pointed to it only when a page is a block for its IP, at most once per site. For a site that serves one country (.ru, .de, .co.uk, .kr), it's told to use an exit in that country. On 11 sites that block cloud browsers, the pass rate went from 48% to 62% (#6537, #6540).
> - `rotate_proxy()` now fails clearly when the cloud reports no new exit IP. A `Browser(cdp_url=...)` on any browser-use.com host counts as a cloud browser (#6540).
> - Claude prompt caching now works on every route: `openrouter:anthropic/...`, `bedrock:` Claude models, and `ChatOpenAI(..., base_url='https://openrouter.ai/api/v1')`. Before this, every step re-billed the whole prompt there (cache_read was always 0). Bedrock is covered by unit tests only and wasn't tested live (#6546, fixes #6543).
> PRs: https://github.com/browser-use/browser-use/pull/6540, https://github.com/browser-use/browser-use/pull/6546

### [1.0.8](https://github.com/browser-use/browser-use/releases/tag/1.0.8) — browser-use 1.0.8
<sub>2026-11-22 · 12d ago</sub>

> `pip install 'browser-use==1.0.8'`
> - The judge asks as one more turn of the run, so the provider reads the run from its cache instead of billing the trace again. It returns the same verdict fields, gotchas included (#6457).
> - No API key over SSH or on a headless machine: the run prints a link and a code to approve on any device, then continues (#6427).
> - DeepSeek and Qwen in thinking mode: when the model refuses the forced final call at the step limit, the agent asks again without forcing, so the run returns its answer (#6453).
> - `bu.type` never prints a password field's value (#6455).
> - `Browser(cdp_url=...)` attaches the one page already open instead of a new blank tab (#6456).
> …

### [1.0.8rc1](https://github.com/browser-use/browser-use/releases/tag/1.0.8rc1) — 1.0.8rc1: release candidate for 1.0.8 _(pre-release)_
<sub>2026-11-20 · 13d ago</sub>

> `pip install 'browser-use==1.0.8rc1'`
> - The judge asks as one more turn of the run, so the provider reads the run from its cache instead of billing the trace again. It returns the same verdict fields, gotchas included (#6457).
> - No API key over SSH or on a headless machine: the run prints a link and a code to approve on any device, then continues (#6427).
> - DeepSeek and Qwen in thinking mode: when the model refuses the forced final call at the step limit, the agent asks again without forcing, so the run returns its answer (#6453).
> - `bu.type` never prints a password field's value (#6455).
> - `Browser(cdp_url=...)` attaches the one page already open instead of a new blank tab (#6456).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [release 1.0.11: browser-harness 0.1.14 (captcha in CLI and MCP) (#6594)](https://github.com/browser-use/browser-use/commit/f109c3840bbbc707277928d5ffc0b3d3626f261b) | sarath-menon |
| 2026-12-02 | [release 1.0.11: browser-harness 0.1.14 (captcha in CLI and MCP)](https://github.com/browser-use/browser-use/commit/c3f25939848a3aabfb55d735e90bd4b3981abaeb) | sarath-menon |
| 2026-12-02 | [Use browser-harness 0.1.14: captcha in CLI and MCP (#6434)](https://github.com/browser-use/browser-use/commit/518b6393e4dc012ad53a8a8f072df9b59553c7d2) | sarath-menon |
| 2026-12-02 | [Keep CLI http_get local; library agents own their host session tabs](https://github.com/browser-use/browser-use/commit/dbf5fa000725298da6c6d4e2fd2075bbec220b2f) | sarath-menon |
| 2026-12-02 | [Merge remote-tracking branch 'origin/main' into bump/bh-0.1.14](https://github.com/browser-use/browser-use/commit/b1edad49b941a4a6886a9932942f7d555322d704) | sarath-menon |
| 2026-11-30 | [build(deps): pin pillow 13.0.0 and browser-harness 0.1.13.1 (1.0.10) …](https://github.com/browser-use/browser-use/commit/211fd14d6db10abbe843c2da8b567274776910f0) | reformedot |
| 2026-11-30 | [build(deps): pin pillow 13.0.0 and browser-harness 0.1.13.1, release …](https://github.com/browser-use/browser-use/commit/f2aa50e2cd2e57a18365e143f19e483fe1e7befa) | exe.dev user |
| 2026-11-30 | [ci: ignore major version updates in Dependabot (#6578)](https://github.com/browser-use/browser-use/commit/08b1616f96ffb761c1fee4766bd70e5e17b7d68f) | reformedot |
| 2026-11-30 | [ci: group all pre-commit updates, because Dependabot did not group th…](https://github.com/browser-use/browser-use/commit/9e83a7f78afeb327cafde9c1290b298d37494949) | reformedot |
| 2026-11-30 | [ci: ignore major version updates in Dependabot](https://github.com/browser-use/browser-use/commit/22369748bbecccebf4ae2bdcc590ab40fa9cf3b2) | reformedot |

[See all commits ↗](https://github.com/browser-use/browser-use/commits)

## ⬇️ Get it

```bash
git clone https://github.com/browser-use/browser-use.git
```
