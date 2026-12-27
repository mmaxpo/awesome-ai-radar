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
| 🍴 **Forks** | 2.4k |
| 🐞 **Open issues + PRs** | [645](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v1.2.1](https://github.com/charmbracelet/crush/releases/tag/v1.2.1) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 53.7 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-27 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v1.2.1](https://github.com/charmbracelet/crush/releases/tag/v1.2.1)
<sub>2026-12-24 · 2d ago</sub>

> **Holiday Bonus**
> Right after the last release, @cdancy piped up [and said](https://github.com/charmbracelet/crush/pull/4670) the world needs his Cyberpunk theme for Christmas. So, here it is.
> It's a pretty sweet theme. If Cyberpunk doesn't say "holidays" we don't know what does.
> Cheers!
> Charm 🎁
> P.S. We also released a _ton_ of other great things today, like a smaller system prompt and ACP support. See [the v1.2.0 release notes](https://github.com/charmbracelet/crush/releases/tag/v1.2.0).
> …

### [v1.2.0](https://github.com/charmbracelet/crush/releases/tag/v1.2.0)
<sub>2026-12-24 · 2d ago</sub>

> **Speed, much smaller system prompt, and ACP!**
> So much good stuff in this one. Crush now works right inside editors like Zed and JetBrains IDEs. It also sends about half as many tokens before you've typed a word, uses less memory, and comes with a very large pile of fixes. Onward!
> **Crush × ACP**
> <p><img width="600" alt="image" src="https://github.com/user-attachments/assets/71a9d73c-9ed9-44c7-985e-14a1b9b8b875" /></p>
> Crush now supports the [Agent Client Protocol](https://agentclientprotocol.com) (ACP), so editors that also support it can use Crush as their agent. Each thread is a regular Crush session, with the same tools, permissions and history you have in the terminal.
> In Zed, add this to your `settings.json`:
> …

### [v1.1.0](https://github.com/charmbracelet/crush/releases/tag/v1.1.0)
<sub>2026-12-17 · 9d ago</sub>

> **Secret redaction, images, and more**
> This release redacts secrets from the model model, adds image support in chat, and adds a cute little attachment viewer for text and image. Let's go!
> **Actual images in chat**
> <p><img width="800" alt="image" src="https://github.com/user-attachments/assets/87bea223-b430-4b33-8fd2-5557a32ca3f7" /></p>
> When the agent views an image with the `view` tool, you now see it right in the chat, instead of taking the model's word for what was in it. Terminals without graphics support get a colored half-block rendering. Don't want it?
> ```bash
> …

### [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)
<sub>2026-12-10 · 16d ago</sub>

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
| 2026-12-26 | [fix(mcp): refresh lists that timed out, and cancel calls sent late](https://github.com/charmbracelet/crush/commit/cac8b605bd0e145e713c32df7a4602197997d460) | taciturnaxolotl |
| 2026-12-26 | [chore(legal): @Arsen302 has signed the CLA](https://github.com/charmbracelet/crush/commit/b0fff61e1e55bf250e7afd688bfc325d283567ba) | charmcli |
| 2026-12-25 | [fix(permissions): let queued prompts follow a switch to yolo](https://github.com/charmbracelet/crush/commit/04b3db339972b36d9362ae939139acea80457111) | taciturnaxolotl |
| 2026-12-25 | [fix(ui): color heredocs beside backticks, parentheses and shifts (#4920)](https://github.com/charmbracelet/crush/commit/beeb7a656dfaf8f150461e02e9397af373326309) | taciturnaxolotl |
| 2026-12-25 | [fix(mcp): give up on tool calls a server never answers (#4898)](https://github.com/charmbracelet/crush/commit/61108771843f5ba65ba91e41ec0256bf6cae497a) | taciturnaxolotl |
| 2026-12-25 | [fix(ui): color shell heredocs up to their real end (#4901)](https://github.com/charmbracelet/crush/commit/12484e5156d24448185dc99647e51c29aea3d1b2) | taciturnaxolotl |
| 2026-12-25 | [fix(permissions): let a stopped agent leave the prompt queue (#4897)](https://github.com/charmbracelet/crush/commit/bc5444435819840efc359eed109891bf10cf3039) | taciturnaxolotl |
| 2026-12-25 | [chore(deps): bump glamour to v2.1.0 and lipgloss to v2.1.1](https://github.com/charmbracelet/crush/commit/0751c259145fdb10476a1aee544727608592e092) | taciturnaxolotl |
| 2026-12-24 | [v1.2.1](https://github.com/charmbracelet/crush/commit/1cda8eb5cab02556d0dc93ea99e9fe42c57a5288) | meowgorithm |
| 2026-12-24 | [themes: add built-in `cyberpunk` theme](https://github.com/charmbracelet/crush/commit/9035978fa2c72623fd914651df222a7d0265cc8b) | cdancy |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
