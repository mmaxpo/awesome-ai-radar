# VRSEN/agency-swarm

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/VRSEN/agency-swarm)

> Reliable Multi-Agent Orchestration Framework

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Build an 'agency' of agents with roles, on OpenAI |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 4.6k |
| 🍴 **Forks** | 1.1k |
| 🐞 **Open issues + PRs** | [7](https://github.com/VRSEN/agency-swarm/issues) |
| 💻 **Languages** | Python 98% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-04 (yesterday) |
| 📅 **Created** | 2023-11-16 |
| 📦 **Latest release** | [v1.11.0](https://github.com/VRSEN/agency-swarm/releases/tag/v1.11.0) — 2026-08-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 40.2 MB |
| 🌐 **Website** | https://agency-swarm.ai/ |

## 📦 Recent releases

### [v2.0.0-beta.1](https://github.com/VRSEN/agency-swarm/releases/tag/v2.0.0-beta.1) _(pre-release)_
<sub>2026-10-30 · 1mo ago</sub>

> This release moves Agency Swarm onto the newest versions of its core libraries: the OpenAI Python SDK 3, MCP 2 and FastMCP 4. Long conversations now cost less, because OpenAI compacts them and later turns send only what comes after the compaction. The default model is now GPT-6 Luna.
> 2.0.0b1 is a pre-release, so `pip install --upgrade agency-swarm` still installs 1.11. To try it:
> ```bash
> pip install --pre "agency-swarm==2.0.0b1"
> ```
> Several changes need action when you upgrade. The [migration guide](https://agency-swarm.ai/migration/v2) lists each one with the code to change.
> …

### [v1.11.0](https://github.com/VRSEN/agency-swarm/releases/tag/v1.11.0)
<sub>2026-08-03 · 4mo ago</sub>

> This release adds realtime voice calls, per-user OAuth for MCP servers, and first-class system reminders. It also changes the default model, corrects usage-cost accounting, and fixes a token-isolation bug found by driving the OAuth flow end to end.
> **Voice agents**
> Run an existing agency as a realtime voice service. Use `run_realtime(agency=...)` for a dedicated server, add `/{agency}/realtime` to an existing app with `run_fastapi(enable_realtime=True)`, or call `Agency.to_realtime()` to build your own. Ships with OpenAI and xAI support, a packaged browser client, and a Twilio phone bridge ([#735](https://github.com/VRSEN/agency-swarm/pull/735)).
> **Limit worth knowing:** a call keeps one voice from start to finish. The realtime API refuses to change voices once the model has spoken, so the voice is chosen when the call starts and stays fixed even across handoffs. Set `voice=` on your entry agent, or pass it to `run_realtime()`.
> **OAuth for MCP servers**
> Connect OAuth-protected MCP servers with `MCPServerOAuth`. Sign-in is deferred until the agent calls `authenticate_mcp_server`, and tokens are stored in per-user buckets. FastAPI streams `oauth_redirect` and `oauth_status` events so a web client can drive the browser flow ([#734](https://github.com/VRSEN/agency-swarm/pull/734)).
> …

### [v1.10.5](https://github.com/VRSEN/agency-swarm/releases/tag/v1.10.5)
<sub>2026-07-17 · 4mo ago</sub>

> **What's Changed**
> * fix: keep runtime handoffs available across mid-run agent switches by @nicko-ai in https://github.com/VRSEN/agency-swarm/pull/727
> **Full Changelog**: https://github.com/VRSEN/agency-swarm/compare/v1.10.4...v1.10.5

### [v1.10.4](https://github.com/VRSEN/agency-swarm/releases/tag/v1.10.4)
<sub>2026-07-17 · 4mo ago</sub>

> **What's Changed**
> * fix(deps): constrain LiteLLM below 1.92 by @nicko-ai in https://github.com/VRSEN/agency-swarm/pull/726
> **Full Changelog**: https://github.com/VRSEN/agency-swarm/compare/v1.10.3...v1.10.4

### [v1.10.3](https://github.com/VRSEN/agency-swarm/releases/tag/v1.10.3)
<sub>2026-07-14 · 4mo ago</sub>

> Agency Swarm 1.10.3 prevents fresh installations from selecting an OpenAI release that is incompatible with the currently pinned Agents SDK. It also fixes invalid replay histories containing consecutive reasoning items.
> **What's Changed**
> **Reliability and compatibility**
> - Prevent fresh installs with `openai-agents==0.14.8` from resolving incompatible OpenAI 2.45+ versions in https://github.com/VRSEN/agency-swarm/pull/720.
> - Remove consecutive orphaned reasoning items transitively so invalid histories are not sent to the Responses API in https://github.com/VRSEN/agency-swarm/pull/707.
> - Expand supported datamodel-code-generator versions through 0.66.x in https://github.com/VRSEN/agency-swarm/pull/709.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [ci: filter push paths and cancel superseded runs in tests workflow (#…](https://github.com/VRSEN/agency-swarm/commit/3ff9ff5b6dda198299e37b3fa45be56ff53eb95a) | nicko-ai |
| 2026-12-04 | [chore(deps): upgrade openai-agents to 0.26.0, litellm to >=1.108.0, o…](https://github.com/VRSEN/agency-swarm/commit/9aea1992300ec403bd2dd2ad465d410e895a8b2c) | nicko-ai |
| 2026-12-03 | [fix(sessions): reset current agent attribution before guardrail retri…](https://github.com/VRSEN/agency-swarm/commit/2d701ef56e57c886824ac0b24bfb036cb92fb672) | nicko-ai |
| 2026-12-02 | [fix(mcp): cancel stuck SDK worker tasks when cleanup times out](https://github.com/VRSEN/agency-swarm/commit/1fc6ae790ba5680e74a25206ab226fb046cf9542) | nicko-ai |
| 2026-12-02 | [fix(mcp): await persistent manager futures without thread pool during…](https://github.com/VRSEN/agency-swarm/commit/ea8d051bc6609f04dd4a1cb124782eeb7c995433) | nicko-ai |
| 2026-12-02 | [fix(fastapi): fix per-request context_management overrides and model-…](https://github.com/VRSEN/agency-swarm/commit/fe14ef5a40e3aef2bd7d880218f69f04ab19b660) | nicko-ai |
| 2026-12-02 | [fix: use loop-scoped HTTP client in SDK OpenAI providers (#861)](https://github.com/VRSEN/agency-swarm/commit/e4c3b051de28bc819188ac842cdacf16c2649fea) | nicko-ai |
| 2026-12-02 | [docs(migration): rewrite the v1.x to v2.0 guide so readers find their…](https://github.com/VRSEN/agency-swarm/commit/43b0ad190bfd0d2a891b411afa931993b5fa10f8) | nicko-ai |
| 2026-11-27 | [fix: include Authorization header in run_mcp() Bearer auth (#865)](https://github.com/VRSEN/agency-swarm/commit/83f65744946f9450e8a5d7801d903d4f794ea010) | nicko-ai |
| 2026-11-27 | [fix(streaming): stop storing duplicate assistant replies for Chat Com…](https://github.com/VRSEN/agency-swarm/commit/bd6c081507d50e787f7b092ea1500d6aa7327e46) | nicko-ai |

[See all commits ↗](https://github.com/VRSEN/agency-swarm/commits)

## ⬇️ Get it

```bash
git clone https://github.com/VRSEN/agency-swarm.git
```
