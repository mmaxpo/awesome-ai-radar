# charmbracelet/crush

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/charmbracelet/crush)

> Glamourous agentic coding for all 💘

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Terminal coding agent for any LLM — swap models mid-session, LSP + MCP |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 29.9k |
| 🍴 **Forks** | 2.5k |
| 🐞 **Open issues + PRs** | [657](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v1.2.1](https://github.com/charmbracelet/crush/releases/tag/v1.2.1) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 54.4 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-31 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v1.2.1](https://github.com/charmbracelet/crush/releases/tag/v1.2.1)
<sub>2026-12-24 · 6d ago</sub>

> **Holiday Bonus**
> Right after the last release, @cdancy piped up [and said](https://github.com/charmbracelet/crush/pull/4670) the world needs his Cyberpunk theme for Christmas. So, here it is.
> It's a pretty sweet theme. If Cyberpunk doesn't say "holidays" we don't know what does.
> Cheers!
> Charm 🎁
> P.S. We also released a _ton_ of other great things today, like a smaller system prompt and ACP support. See [the v1.2.0 release notes](https://github.com/charmbracelet/crush/releases/tag/v1.2.0).
> …

### [v1.2.0](https://github.com/charmbracelet/crush/releases/tag/v1.2.0)
<sub>2026-12-24 · 6d ago</sub>

> **Speed, much smaller system prompt, and ACP!**
> So much good stuff in this one. Crush now works right inside editors like Zed and JetBrains IDEs. It also sends about half as many tokens before you've typed a word, uses less memory, and comes with a very large pile of fixes. Onward!
> **Crush × ACP**
> <p><img width="600" alt="image" src="https://github.com/user-attachments/assets/71a9d73c-9ed9-44c7-985e-14a1b9b8b875" /></p>
> Crush now supports the [Agent Client Protocol](https://agentclientprotocol.com) (ACP), so editors that also support it can use Crush as their agent. Each thread is a regular Crush session, with the same tools, permissions and history you have in the terminal.
> In Zed, add this to your `settings.json`:
> …

### [v1.1.0](https://github.com/charmbracelet/crush/releases/tag/v1.1.0)
<sub>2026-12-17 · 13d ago</sub>

> **Secret redaction, images, and more**
> This release redacts secrets from the model model, adds image support in chat, and adds a cute little attachment viewer for text and image. Let's go!
> **Actual images in chat**
> <p><img width="800" alt="image" src="https://github.com/user-attachments/assets/87bea223-b430-4b33-8fd2-5557a32ca3f7" /></p>
> When the agent views an image with the `view` tool, you now see it right in the chat, instead of taking the model's word for what was in it. Terminals without graphics support get a colored half-block rendering. Don't want it?
> ```bash
> …

### [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)
<sub>2026-12-10 · 20d ago</sub>

> [Crush](https://github.com/charmbracelet/crush), is terminal-based coding agent that works with pretty much any model. It's a small, statically-linked binary, with first class support for macOS, Linux, Windows, FreeBSD, OpenBSD, and more. In runs in a TUI by default but is very powerful headless.
> For more on Crush see, the [README](https://github.com/charmbracelet/crush), or read on for the v1.0.0 release notes.
> <img width="600" alt="header" src="https://github.com/user-attachments/assets/d423ba4c-22ab-4278-b77e-f4334f52e528" />
> **It’s v1 time**
> Crush is now v1.0.0! While this is somewhat of a symbolic release, we still worked really hard on making this happen!
> **But actually,** you made this happen, with your love, support, acute critique, and contributions across not only Crush, but the entire Charm ecosystem, which Crush is built on. Thank you for everything, and let’s keep moving!
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [test: wait on signals instead of racing timers (#4985)](https://github.com/charmbracelet/crush/commit/3c9d72dca61fb24fa67cdaa403746f3fe3b7aec9) | taciturnaxolotl |
| 2026-12-30 | [fix(compaction): leave room for thinking so summaries are not cut off](https://github.com/charmbracelet/crush/commit/06a0c72f964fe65770e10d8bcb0fbbefc28ebb69) | taciturnaxolotl |
| 2026-12-30 | [fix(ui): let the external editor and permission-only mode steps run m…](https://github.com/charmbracelet/crush/commit/406b972ae61b2f25ec2aebe9c59f4ce63e30672d) | taciturnaxolotl |
| 2026-12-30 | [fix(ui): select the word that was double-clicked in reports and shell…](https://github.com/charmbracelet/crush/commit/ec32563ae0a8eb3027a15f37bc997e1d7f5780b2) | taciturnaxolotl |
| 2026-12-30 | [feat(agent): report background jobs to the subagent that started them](https://github.com/charmbracelet/crush/commit/820f936f321a14df202054343ab284e6f93e9d4e) | taciturnaxolotl |
| 2026-12-30 | [feat(ui): show what is attached to queued prompts](https://github.com/charmbracelet/crush/commit/f66ec56d5f436a20f21c359e1751dced45e5e4fb) | taciturnaxolotl |
| 2026-12-30 | [fix(ui): name every queued item and step through the lists with ctrl+t](https://github.com/charmbracelet/crush/commit/da2f4c0fc6d0d84962c9a3ee880db6c09171632c) | taciturnaxolotl |
| 2026-12-30 | [feat: resume interrupted subagents and say which jobs were lost](https://github.com/charmbracelet/crush/commit/40c10eeea8c6e31164805c7f27f8feb0c8c46d11) | taciturnaxolotl |
| 2026-12-30 | [feat(agent): keep the todo list current and follow through on it](https://github.com/charmbracelet/crush/commit/bef096d291284437e05baa01d816ba2d8160ffb1) | taciturnaxolotl |
| 2026-12-30 | [fix(agent): warm the prompt cache on time after a long reply](https://github.com/charmbracelet/crush/commit/a9e1c7eecfc3d11082f7083156e27f676e34d9e5) | taciturnaxolotl |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
