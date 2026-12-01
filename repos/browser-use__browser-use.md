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
| ⭐ **Stars** | 122.5k |
| 🍴 **Forks** | 13.7k |
| 🐞 **Open issues + PRs** | [599](https://github.com/browser-use/browser-use/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `ai-agents` `ai-tools` `browser-automation` `python` `browser-use` `playwright` `browser-agent` `cdp` `cloud-browser` `computer-use` `headless-browser` `mcp` `remote-browser` `stealth-browser` `web-automation` `web-scraping` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2024-10-31 |
| 📦 **Latest release** | [1.0.10](https://github.com/browser-use/browser-use/releases/tag/1.0.10) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 42.6 MB |
| 🌐 **Website** | https://browser-use.com |

## 📦 Recent releases

### [1.0.10](https://github.com/browser-use/browser-use/releases/tag/1.0.10) — browser-use 1.0.10
<sub>2026-11-30 · yesterday</sub>

> `pip install 'browser-use==1.0.10'`
> - Security: `pillow==13.0.0` (was 12.3.0). It fixes the open Pillow advisories.
> - `browser-harness==0.1.13.1` (was 0.1.13): the same code with the `pillow==13.0.0` pin.
> No source change.

### [1.0.9](https://github.com/browser-use/browser-use/releases/tag/1.0.9) — browser-use 1.0.9
<sub>2026-11-26 · 5d ago</sub>

> `pip install 'browser-use==1.0.9'`
> - `rotate_proxy(country=None)`: the same Browser Use cloud browser gets a new exit IP, and its tabs, cookies and logins stay. It works over the browser's own connection with no API key; the API is only a fallback. The agent is pointed to it only when a page is a block for its IP, at most once per site. For a site that serves one country (.ru, .de, .co.uk, .kr), it's told to use an exit in that country. On 11 sites that block cloud browsers, the pass rate went from 48% to 62% (#6537, #6540).
> - `rotate_proxy()` now fails clearly when the cloud reports no new exit IP. A `Browser(cdp_url=...)` on any browser-use.com host counts as a cloud browser (#6540).
> - Claude prompt caching now works on every route: `openrouter:anthropic/...`, `bedrock:` Claude models, and `ChatOpenAI(..., base_url='https://openrouter.ai/api/v1')`. Before this, every step re-billed the whole prompt there (cache_read was always 0). Bedrock is covered by unit tests only and wasn't tested live (#6546, fixes #6543).
> PRs: https://github.com/browser-use/browser-use/pull/6540, https://github.com/browser-use/browser-use/pull/6546

### [1.0.8](https://github.com/browser-use/browser-use/releases/tag/1.0.8) — browser-use 1.0.8
<sub>2026-11-22 · 9d ago</sub>

> `pip install 'browser-use==1.0.8'`
> - The judge asks as one more turn of the run, so the provider reads the run from its cache instead of billing the trace again. It returns the same verdict fields, gotchas included (#6457).
> - No API key over SSH or on a headless machine: the run prints a link and a code to approve on any device, then continues (#6427).
> - DeepSeek and Qwen in thinking mode: when the model refuses the forced final call at the step limit, the agent asks again without forcing, so the run returns its answer (#6453).
> - `bu.type` never prints a password field's value (#6455).
> - `Browser(cdp_url=...)` attaches the one page already open instead of a new blank tab (#6456).
> …

### [1.0.8rc1](https://github.com/browser-use/browser-use/releases/tag/1.0.8rc1) — 1.0.8rc1: release candidate for 1.0.8 _(pre-release)_
<sub>2026-11-20 · 11d ago</sub>

> `pip install 'browser-use==1.0.8rc1'`
> - The judge asks as one more turn of the run, so the provider reads the run from its cache instead of billing the trace again. It returns the same verdict fields, gotchas included (#6457).
> - No API key over SSH or on a headless machine: the run prints a link and a code to approve on any device, then continues (#6427).
> - DeepSeek and Qwen in thinking mode: when the model refuses the forced final call at the step limit, the agent asks again without forcing, so the run returns its answer (#6453).
> - `bu.type` never prints a password field's value (#6455).
> - `Browser(cdp_url=...)` attaches the one page already open instead of a new blank tab (#6456).
> …

### [1.0.7](https://github.com/browser-use/browser-use/releases/tag/1.0.7) — browser-use 1.0.7
<sub>2026-11-20 · 11d ago</sub>

> `pip install 'browser-use==1.0.7'`
> - **MCP calls no longer time out at 60 s.** A long `browser_exec` now replies within 50 s with the output so far, so Cursor and other clients with a 60 s limit get a result instead of `Request timed out`. The cell keeps running, and calling `browser_exec` again with empty code returns the rest. Calls under 50 s reply exactly as before (#6477).
> - README: Browser Use for enterprises, and the Cloud API key link is back in the Python quickstart (#6442, #6422).
> - Skills, README, CLI and MCP ask coding agents for integration feedback (#6454).

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [build(deps): pin pillow 13.0.0 and browser-harness 0.1.13.1 (1.0.10) …](https://github.com/browser-use/browser-use/commit/211fd14d6db10abbe843c2da8b567274776910f0) | reformedot |
| 2026-11-30 | [build(deps): pin pillow 13.0.0 and browser-harness 0.1.13.1, release …](https://github.com/browser-use/browser-use/commit/f2aa50e2cd2e57a18365e143f19e483fe1e7befa) | exe.dev user |
| 2026-11-30 | [ci: ignore major version updates in Dependabot (#6578)](https://github.com/browser-use/browser-use/commit/08b1616f96ffb761c1fee4766bd70e5e17b7d68f) | reformedot |
| 2026-11-30 | [ci: group all pre-commit updates, because Dependabot did not group th…](https://github.com/browser-use/browser-use/commit/9e83a7f78afeb327cafde9c1290b298d37494949) | reformedot |
| 2026-11-30 | [ci: ignore major version updates in Dependabot](https://github.com/browser-use/browser-use/commit/22369748bbecccebf4ae2bdcc590ab40fa9cf3b2) | reformedot |
| 2026-11-30 | [build(deps): bump pytest to 9.0.3 and group Dependabot updates (#6567)](https://github.com/browser-use/browser-use/commit/a9938efda3f2867c3928b644b031a97d7fe6d8b1) | reformedot |
| 2026-11-30 | [build(deps): bump pytest to 9.0.3 and group Dependabot updates](https://github.com/browser-use/browser-use/commit/9efb1ef0c7f2d675c0f837164210613bc85c51ad) | reformedot |
| 2026-11-27 | [ci: run pytest on every core with pytest-xdist (#6493)](https://github.com/browser-use/browser-use/commit/456ff150afb8fd09fc32db1a0d4d64bd85c505cd) | gregpr07 |
| 2026-11-27 | [Merge origin/main into ci/parallel-pytest](https://github.com/browser-use/browser-use/commit/ceaec9df65a603648691d4791f1d4027b4143282) | gregpr07 |
| 2026-11-26 | [Cache Claude on OpenRouter, Bedrock and ChatOpenAI(base_url=OpenRoute…](https://github.com/browser-use/browser-use/commit/717694f63b61319cb20fe0359378e07aaa2baa2d) | gregpr07 |

[See all commits ↗](https://github.com/browser-use/browser-use/commits)

## ⬇️ Get it

```bash
git clone https://github.com/browser-use/browser-use.git
```
