# thedotmack/claude-mem

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/thedotmack/claude-mem)

> Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | Long-term memory for Claude Code |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 123.9k |
| 🍴 **Forks** | 10.9k |
| 🐞 **Open issues + PRs** | [115](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.19.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.19.0) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1214.6 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.19.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.19.0)
<sub>2026-12-23 · today</sub>

> **Your secrets stay out of memory**
> - **Recognized secrets are now redacted by default.** API keys, tokens and private keys that claude-mem recognizes are removed before notes and logs are written. To go back, set `CLAUDE_MEM_REDACT_ENABLED` to `false`. (#7650 by @DeryFerd)
> - Commands that print a bare credential, such as reading a Kubernetes secret, have their output left out of memory. (#7698 by @vinirib)
> - Pages from other local sites can no longer read My Work, setup or TeamBrain data from the worker. (#7638 by @DeryFerd, #7670 by @dark13b)
> **Codex settings are safe during install**
> - Installing claude-mem for Codex no longer deletes unrelated settings that sit below the old `mcp-search` server in `config.toml`. (#7710 by @MaxUaLLM)
> …

### [v17.18.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.18.1)
<sub>2026-12-21 · yesterday</sub>

> **Memory capture reliability**
> - `npx claude-mem doctor` now distinguishes intentionally disabled capture from a refused observer login, even when the worker answers health checks. It gives targeted repair advice without printing the provider response. (#7640)
> - Session startup skips a redundant probe when the worker version already matches and readiness is confirmed. This leaves more time for the first prompt to reach the worker. (#7641)
> - Claude stream authentication refusals now use the existing access-failure handling and cooldown. This keeps the session available for fresh work after access is restored. (#7642)
> - Observer setup failures now point to the correct dependency, including an unavailable working directory. Existing opt-in aggregate error reports distinguish failed starts from inference attempts. (#7643)
> If sessions appear without observations, run `npx claude-mem doctor`, resolve any reported setup or access issue, then try a new session. This patch does not re-enable disabled capture or replay missed activity.

### [v17.18.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.18.0)
<sub>2026-12-21 · 2d ago</sub>

> **Follow a question back to the evidence**
> - **MemSearch can reuse what it learns from a follow-up.** Start with search, timeline and selected observations as usual. If a deployment note says a rollout succeeded but leaves out which service timed out, ask for a local re-observation. The focused TITANS observer checks existing notes and can revisit the relevant archived text, including turns that never produced a note. It searches the combined findings again and reports which saved notes it considered, which events it revisited and which findings it added. (#7625)
> - **Keep the new evidence when you choose.** Preview `reobserve_transcript` to see the scope and maximum model calls. Applying the request uses an installed local Ollama model. Save supported findings explicitly with `save_meta_observation` or the CLI’s `observer dream --dynamic --apply --save`. The local index keeps earlier notes alongside the additions. A later question can combine saved actions and quantities from the same source without sending the original event text to the model again.
> - **Check the citations before relying on a total.** The worker checks new quotes against archived text and computes sums from cited quantities. Partial or resumed pages yield no whole-series answer. Coverage is limited to the permitted archive, and deciding whether two accounts describe the same event still takes judgment. [How local re-observation works](https://github.com/thedotmack/claude-mem/blob/v17.18.0/docs/architecture/layer-3-replay.md#reusing-evidence-after-a-clarification)
> **More reliable history and knowledge exports**
> - Session batches and memory exports now put the newest sessions first even when older records use seconds and newer records use milliseconds. (#7604 by @dark13b)
> …

### [v17.17.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.17.0)
<sub>2026-12-20 · 2d ago</sub>

> **Your year in review, at your pace**
> - **Come back to Wrapped when you are ready.** The native invitation in supported Claude and Codex windows stays open without a countdown. Switch windows to hide it and return to the same window to bring it back. Press Esc or click × to dismiss reminders for this profile. The recap command remains available. If startup could not show a panel, a later startup or compaction can try again. Text-only hosts keep the scheduled message. (#7559, #7561, #7592)
> - **Open your private recap** with `/2026` in Claude Code, `$2026` in Codex with the shortcut installed, or `npx claude-mem@latest 2026` in a terminal. The finale illustrates how your tools could share context. Watching it transfers no memories. Eligible visitors can explore a card-free Cloud Sync trial. **Draft on X** opens a composer with the caption and public link. You choose whether to attach your card and post. (#7591)
> - Fixed repeat invitations after a restart, reduced window polling on macOS and kept open panels from holding the Windows plugin directory during updates. (#7598)
> - **Privacy and measurement.** A local profile gets one of two invitation layouts, with or without a second button for the community post. Anonymous telemetry can report layout, delivery, visibility and outcomes. With telemetry explicitly enabled, the automatically opened local preview can report actions such as seeing an offer or opening a draft for up to three minutes. This excludes memory contents and paths. Saved reports reopen offline. Set `DO_NOT_TRACK=1` to opt out. [How measurement works](https://github.com/thedotmack/claude-mem/blob/v17.17.0/docs/year-in-review.md#measuring-the-2026-invitation) (#7560, #7592)
> **Setup, recall and everyday fixes**
> …

### [v17.16.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.16.1)
<sub>2026-12-20 · 3d ago</sub>

> **Starting a Cloud Sync trial connects this computer in the same step**
> - **Choosing the free Cloud Sync trial on the setup page now brings this computer along** (#7548 by @thedotmack). Since 17.3.1 the trial opened in a separate tab, and you had to come back to setup and press Connect your device afterwards; most people stopped in between. Now the installer opens the trial with this computer attached: start the trial, type the code the setup page shows when cmem.ai asks, and this computer syncs.
>   - The trial never depends on the connection. If the installer can't attach this computer, or no new tab opens within 15 seconds, the setup page offers the direct trial link as before.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [feat(teambrain): ask whether to add context to each shared folder (#7…](https://github.com/thedotmack/claude-mem/commit/f1e8b60107fa0dcbdd04334d65b2a4122ebb29c3) | Screddyice |
| 2026-12-23 | [fix(my-work): record git and gh commands run in shell blocks or behin…](https://github.com/thedotmack/claude-mem/commit/5e3e7195b7e3da2fa03979df5f7f6c26b7cdec4d) | LeviReisJs |
| 2026-12-23 | [fix(providers): let docker, Tailscale and .lan model servers run with…](https://github.com/thedotmack/claude-mem/commit/3553e49d3cb4c89de7ce598d36d5bd2f8ee99aec) | LeviReisJs |
| 2026-12-23 | [fix(hooks): keep file and memory context for wildcard and PowerShell …](https://github.com/thedotmack/claude-mem/commit/a063ed9a99317eb768b3c488c36fce8f37e340c7) | LeviReisJs |
| 2026-12-23 | [fix(search): stop skipping mixed memory results on later relevance pa…](https://github.com/thedotmack/claude-mem/commit/fc5ef456b2bb6a2932aadf9cd509e4a65fc99bfa) | guosh996 |
| 2026-12-23 | [fix(smart-read): parse files on Windows without a C compiler (#7751)](https://github.com/thedotmack/claude-mem/commit/ba327fccd1ecc92e9a3d378e2807bfe3ddc8cb1f) | tanmaythanvi |
| 2026-12-23 | [fix(my-work): keep a tapped suggestion card flat on phones (#7746)](https://github.com/thedotmack/claude-mem/commit/992dbfba958ea4c29fe4c3ee61e126858ce28869) | HEOJUNFO |
| 2026-12-23 | [fix(integrations): preserve trailing comments when removing sole JSON…](https://github.com/thedotmack/claude-mem/commit/61c4aa7a0fc40a1404ec4c2c0d09181e9cb43871) | zhengqiuyang |
| 2026-12-23 | [fix(my-work): record commits, branches and PRs however the command is…](https://github.com/thedotmack/claude-mem/commit/28fa93740d9641340766efd9e109766da52d91a3) | LeviReisJs |
| 2026-12-23 | [fix(cli): send local API token from observer recover and backfill-tit…](https://github.com/thedotmack/claude-mem/commit/e9d30530d244e66c67b0a9528f8119b6d9384221) | zhengqiuyang |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
