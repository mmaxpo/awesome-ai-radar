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
| ⭐ **Stars** | 29.8k |
| 🍴 **Forks** | 2.4k |
| 🐞 **Open issues + PRs** | [622](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v1.1.0](https://github.com/charmbracelet/crush/releases/tag/v1.1.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 52.4 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-23 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v1.1.0](https://github.com/charmbracelet/crush/releases/tag/v1.1.0)
<sub>2026-12-17 · 5d ago</sub>

> **Secret redaction, images, and more**
> This release redacts secrets from the model model, adds image support in chat, and adds a cute little attachment viewer for text and image. Let's go!
> **Actual images in chat**
> <p><img width="800" alt="image" src="https://github.com/user-attachments/assets/87bea223-b430-4b33-8fd2-5557a32ca3f7" /></p>
> When the agent views an image with the `view` tool, you now see it right in the chat, instead of taking the model's word for what was in it. Terminals without graphics support get a colored half-block rendering. Don't want it?
> ```bash
> …

### [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)
<sub>2026-12-10 · 12d ago</sub>

> [Crush](https://github.com/charmbracelet/crush), is terminal-based coding agent that works with pretty much any model. It's a small, statically-linked binary, with first class support for macOS, Linux, Windows, FreeBSD, OpenBSD, and more. In runs in a TUI by default but is very powerful headless.
> For more on Crush see, the [README](https://github.com/charmbracelet/crush), or read on for the v1.0.0 release notes.
> <img width="600" alt="header" src="https://github.com/user-attachments/assets/d423ba4c-22ab-4278-b77e-f4334f52e528" />
> **It’s v1 time**
> Crush is now v1.0.0! While this is somewhat of a symbolic release, we still worked really hard on making this happen!
> **But actually,** you made this happen, with your love, support, acute critique, and contributions across not only Crush, but the entire Charm ecosystem, which Crush is built on. Thank you for everything, and let’s keep moving!
> …

### [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)
<sub>2026-12-03 · 19d ago</sub>

> **Plugins + whole lot of speed 🔌**
> Hi! The exciting parts of this release are an initial foray into plugins, which allow custom OAuth providers and custom tools. We also made a bunch of things faster. Let's go!
> **Plugins**
> A plugin is a Bash script that adds providers or tools to Crush. If you've written a `crushrc`, you already know how: it's the same commands.
> Put one in `~/.config/crush/plugins/`, or in `.crush/plugins/` to keep it to a project, and Crush loads it the next time it starts. You can also install plugins straight from GitHub:
> ```bash
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 25d ago</sub>

> **Better onboarding + maintenance**
> Hey all, hope all americans are having a great Thanksgiving! 🦃
> **Onboarding**
> We plan to work on the onboarding to help new Crush users. On this release we're shipping a first pass:
> * Before, we skipped the onboarding if any API were found on your ENV. Now we'll always show for new installations.
> * ENVs keep working as expected. If one was found for the chosen provider, Crush will just use it and won't ask you to paste an API key.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [fix(ui): make paths in inline code clickable in the terminal (#4892)](https://github.com/charmbracelet/crush/commit/b80f6dbd0e7a44106443856193578236c933cd10) | andrinoff |
| 2026-12-23 | [fix(prompt): include each context file once (#4890)](https://github.com/charmbracelet/crush/commit/9d296fe2e8509ef8ff3de8528787d2cb4ecb8db5) | andrinoff |
| 2026-12-23 | [fix(server): give previews and waiting prompts their own result (#4882)](https://github.com/charmbracelet/crush/commit/b0051b1644bc4eb44fc339f9a152e5198b8f3719) | andrinoff |
| 2026-12-23 | [fix(mcp): keep the connection to servers on the newest protocol (#4883)](https://github.com/charmbracelet/crush/commit/8a271ca43e5e70f6c190a86cb48b5d0968d9d1df) | andrinoff |
| 2026-12-23 | [fix(shell): never start a command on another terminal (#4857)](https://github.com/charmbracelet/crush/commit/ad02a658325c78c60258722d7ac8a5ea84e04251) | andrinoff |
| 2026-12-23 | [feat(server): tell clients when GPG waits for a security key (#4868)](https://github.com/charmbracelet/crush/commit/0b1920878c366a8ce6ef98e80567ee09949edbf9) | andrinoff |
| 2026-12-23 | [feat(server): let a client open a terminal of the user (#4869)](https://github.com/charmbracelet/crush/commit/665734f8d0f08d0e14983533116bf93a61487c9b) | andrinoff |
| 2026-12-23 | [fix(shell): stop a program in the terminal from freezing Crush (#4881)](https://github.com/charmbracelet/crush/commit/4ad9bb90999e173320734afe06d4f63089c05b64) | andrinoff |
| 2026-12-23 | [fix(mcp): ask for a sign-in once and only if someone can answer (#4877)](https://github.com/charmbracelet/crush/commit/84e8cb3d6169a99dfa13a245ac8626b39334a506) | andrinoff |
| 2026-12-23 | [fix(ui): give attached files the colors of a newly chosen theme (#4876)](https://github.com/charmbracelet/crush/commit/98d9d98b8ca82bfed0c2aeda2c60b349e35110a2) | andrinoff |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
