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
| ⭐ **Stars** | 123.8k |
| 🍴 **Forks** | 10.9k |
| 🐞 **Open issues + PRs** | [107](https://github.com/thedotmack/claude-mem/issues) |
| 💻 **Languages** | TypeScript 67% · JavaScript 29% · Python 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `ai-memory` `anthropic` `artificial-intelligence` `claude` `claude-agent-sdk` `claude-agents` `claude-code` `claude-code-plugin` `claude-skills` `long-term-memory` `mem0` `openmemory` `supermemory` `chromadb` `sqlite` `embeddings` `memory-engine` `rag` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2025-08-31 |
| 📦 **Latest release** | [v17.18.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.18.1) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1211.3 MB |
| 🌐 **Website** | https://claude-mem.ai |

## 📦 Recent releases

### [v17.18.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.18.1)
<sub>2026-12-21 · today</sub>

> **Memory capture reliability**
> - `npx claude-mem doctor` now distinguishes intentionally disabled capture from a refused observer login, even when the worker answers health checks. It gives targeted repair advice without printing the provider response. (#7640)
> - Session startup skips a redundant probe when the worker version already matches and readiness is confirmed. This leaves more time for the first prompt to reach the worker. (#7641)
> - Claude stream authentication refusals now use the existing access-failure handling and cooldown. This keeps the session available for fresh work after access is restored. (#7642)
> - Observer setup failures now point to the correct dependency, including an unavailable working directory. Existing opt-in aggregate error reports distinguish failed starts from inference attempts. (#7643)
> If sessions appear without observations, run `npx claude-mem doctor`, resolve any reported setup or access issue, then try a new session. This patch does not re-enable disabled capture or replay missed activity.

### [v17.18.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.18.0)
<sub>2026-12-21 · yesterday</sub>

> **Follow a question back to the evidence**
> - **MemSearch can reuse what it learns from a follow-up.** Start with search, timeline and selected observations as usual. If a deployment note says a rollout succeeded but leaves out which service timed out, ask for a local re-observation. The focused TITANS observer checks existing notes and can revisit the relevant archived text, including turns that never produced a note. It searches the combined findings again and reports which saved notes it considered, which events it revisited and which findings it added. (#7625)
> - **Keep the new evidence when you choose.** Preview `reobserve_transcript` to see the scope and maximum model calls. Applying the request uses an installed local Ollama model. Save supported findings explicitly with `save_meta_observation` or the CLI’s `observer dream --dynamic --apply --save`. The local index keeps earlier notes alongside the additions. A later question can combine saved actions and quantities from the same source without sending the original event text to the model again.
> - **Check the citations before relying on a total.** The worker checks new quotes against archived text and computes sums from cited quantities. Partial or resumed pages yield no whole-series answer. Coverage is limited to the permitted archive, and deciding whether two accounts describe the same event still takes judgment. [How local re-observation works](https://github.com/thedotmack/claude-mem/blob/v17.18.0/docs/architecture/layer-3-replay.md#reusing-evidence-after-a-clarification)
> **More reliable history and knowledge exports**
> - Session batches and memory exports now put the newest sessions first even when older records use seconds and newer records use milliseconds. (#7604 by @dark13b)
> …

### [v17.17.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.17.0)
<sub>2026-12-20 · yesterday</sub>

> **Your year in review, at your pace**
> - **Come back to Wrapped when you are ready.** The native invitation in supported Claude and Codex windows stays open without a countdown. Switch windows to hide it and return to the same window to bring it back. Press Esc or click × to dismiss reminders for this profile. The recap command remains available. If startup could not show a panel, a later startup or compaction can try again. Text-only hosts keep the scheduled message. (#7559, #7561, #7592)
> - **Open your private recap** with `/2026` in Claude Code, `$2026` in Codex with the shortcut installed, or `npx claude-mem@latest 2026` in a terminal. The finale illustrates how your tools could share context. Watching it transfers no memories. Eligible visitors can explore a card-free Cloud Sync trial. **Draft on X** opens a composer with the caption and public link. You choose whether to attach your card and post. (#7591)
> - Fixed repeat invitations after a restart, reduced window polling on macOS and kept open panels from holding the Windows plugin directory during updates. (#7598)
> - **Privacy and measurement.** A local profile gets one of two invitation layouts, with or without a second button for the community post. Anonymous telemetry can report layout, delivery, visibility and outcomes. With telemetry explicitly enabled, the automatically opened local preview can report actions such as seeing an offer or opening a draft for up to three minutes. This excludes memory contents and paths. Saved reports reopen offline. Set `DO_NOT_TRACK=1` to opt out. [How measurement works](https://github.com/thedotmack/claude-mem/blob/v17.17.0/docs/year-in-review.md#measuring-the-2026-invitation) (#7560, #7592)
> **Setup, recall and everyday fixes**
> …

### [v17.16.1](https://github.com/thedotmack/claude-mem/releases/tag/v17.16.1)
<sub>2026-12-20 · 2d ago</sub>

> **Starting a Cloud Sync trial connects this computer in the same step**
> - **Choosing the free Cloud Sync trial on the setup page now brings this computer along** (#7548 by @thedotmack). Since 17.3.1 the trial opened in a separate tab, and you had to come back to setup and press Connect your device afterwards; most people stopped in between. Now the installer opens the trial with this computer attached: start the trial, type the code the setup page shows when cmem.ai asks, and this computer syncs.
>   - The trial never depends on the connection. If the installer can't attach this computer, or no new tab opens within 15 seconds, the setup page offers the direct trial link as before.

### [v17.16.0](https://github.com/thedotmack/claude-mem/releases/tag/v17.16.0)
<sub>2026-12-20 · 2d ago</sub>

> **A Cloud Sync status line at the top of every session**
> - **Every session now opens with one line about Cloud Sync** (#7516 by @thedotmack), where the free-trial pitch used to be. It shows whether sync is on, how many memories and computers you have, and when this computer last synced.
>   - **On a Cloud Sync trial**, the line shows the days left. Without a saved card it links to https://cmem.ai/add-card, where you can add one for $0 today.
>   - **When sync is behind or stuck**, the line says how many records are waiting to upload, or how many need attention.
>   - **Without Cloud Sync**, the line offers a 30-day free trial at https://cmem.ai/try-sync. A stopped plan links to https://cmem.ai/restart-sync.
>   - The line costs your session no wait: claude-mem asks cmem.ai for your plan at most every 15 minutes, in the background, and never asks any other server.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [feat(redaction): redact recognized secrets by default (#7650)](https://github.com/thedotmack/claude-mem/commit/6091875d4241e6096e217d619fd4bfee5b870e7c) | DeryFerd |
| 2026-12-22 | [docs(config): define provider, slot, service and endpoint (#7681)](https://github.com/thedotmack/claude-mem/commit/204e9908018a727830f1625e66e327ae98d6705f) | maxmad64bis |
| 2026-12-22 | [test(worker-utils): stub the tree kill so recycle tests never run tas…](https://github.com/thedotmack/claude-mem/commit/ca767124e6c71dfce2b30241bda64d73cdebaaeb) | Lupin133 |
| 2026-12-22 | [fix(claude-md): resolve a bare drive to its root when matching folder…](https://github.com/thedotmack/claude-mem/commit/44451dabb7f1a012b6b4c0e48d554a3ad18c726a) | Lupin133 |
| 2026-12-22 | [feat: record each agent open as its own row (#7678)](https://github.com/thedotmack/claude-mem/commit/5fbbec0b5d33da7b40b35cba4c414f54ccee2e75) | thedotmack |
| 2026-12-22 | [fix(project-name): name Windows project paths on POSIX workers (#7676)](https://github.com/thedotmack/claude-mem/commit/4842c99b4e44a18381c60397dd7c95b6882d2611) | wangshun |
| 2026-12-22 | [fix(observer): prefer content and usage chunk models over streaming k…](https://github.com/thedotmack/claude-mem/commit/d7a3371e43bb79a4b1f068eb8cb02b72f73998fb) | wangshun |
| 2026-12-22 | [feat: count agent opens of observations (#7671)](https://github.com/thedotmack/claude-mem/commit/92aa698e2f47b6cc4bc1fd34bd8da245491725ea) | thedotmack |
| 2026-12-21 | [fix(viewer): strip project paths from plain-string and JSON-string ob…](https://github.com/thedotmack/claude-mem/commit/843ccb2054b96759a53e4a717bb762768a14b575) | dark13b |
| 2026-12-21 | [fix(worker): guard TeamBrain and sync-recovery reads against foreign …](https://github.com/thedotmack/claude-mem/commit/f1835aa071840301848af2a5ce8611ebacbd43c0) | dark13b |

[See all commits ↗](https://github.com/thedotmack/claude-mem/commits)

## ⬇️ Get it

```bash
git clone https://github.com/thedotmack/claude-mem.git
```
