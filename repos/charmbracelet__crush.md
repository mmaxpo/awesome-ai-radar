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
| 🐞 **Open issues + PRs** | [618](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v1.1.0](https://github.com/charmbracelet/crush/releases/tag/v1.1.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 51.2 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-20 · yesterday</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v1.1.0](https://github.com/charmbracelet/crush/releases/tag/v1.1.0)
<sub>2026-12-17 · 3d ago</sub>

> **Secret redaction, images, and more**
> This release redacts secrets from the model model, adds image support in chat, and adds a cute little attachment viewer for text and image. Let's go!
> **Actual images in chat**
> <p><img width="800" alt="image" src="https://github.com/user-attachments/assets/87bea223-b430-4b33-8fd2-5557a32ca3f7" /></p>
> When the agent views an image with the `view` tool, you now see it right in the chat, instead of taking the model's word for what was in it. Terminals without graphics support get a colored half-block rendering. Don't want it?
> ```bash
> …

### [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)
<sub>2026-12-10 · 10d ago</sub>

> [Crush](https://github.com/charmbracelet/crush), is terminal-based coding agent that works with pretty much any model. It's a small, statically-linked binary, with first class support for macOS, Linux, Windows, FreeBSD, OpenBSD, and more. In runs in a TUI by default but is very powerful headless.
> For more on Crush see, the [README](https://github.com/charmbracelet/crush), or read on for the v1.0.0 release notes.
> <img width="600" alt="header" src="https://github.com/user-attachments/assets/d423ba4c-22ab-4278-b77e-f4334f52e528" />
> **It’s v1 time**
> Crush is now v1.0.0! While this is somewhat of a symbolic release, we still worked really hard on making this happen!
> **But actually,** you made this happen, with your love, support, acute critique, and contributions across not only Crush, but the entire Charm ecosystem, which Crush is built on. Thank you for everything, and let’s keep moving!
> …

### [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)
<sub>2026-12-03 · 17d ago</sub>

> **Plugins + whole lot of speed 🔌**
> Hi! The exciting parts of this release are an initial foray into plugins, which allow custom OAuth providers and custom tools. We also made a bunch of things faster. Let's go!
> **Plugins**
> A plugin is a Bash script that adds providers or tools to Crush. If you've written a `crushrc`, you already know how: it's the same commands.
> Put one in `~/.config/crush/plugins/`, or in `.crush/plugins/` to keep it to a project, and Crush loads it the next time it starts. You can also install plugins straight from GitHub:
> ```bash
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 23d ago</sub>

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
| 2026-12-21 | [fix(config): keep catalog model details when a model override is part…](https://github.com/charmbracelet/crush/commit/eff9c97a7c08b748fc2c19eeba894f3756d1e548) | andrinoff |
| 2026-12-21 | [fix(ui): keep list scroll offset valid when the list is empty (#4805)](https://github.com/charmbracelet/crush/commit/143a4543f10cb97b94ec5ed7da0e49a90c32731e) | przemekperon |
| 2026-12-21 | [chore(legal): @tazhate has signed the CLA](https://github.com/charmbracelet/crush/commit/1bc48917271afcecdbbff9bcdaf2e213d82ef9ba) | charmcli |
| 2026-12-21 | [fix(shell): recover exec handler panics inside mvdan goroutines (#4819)](https://github.com/charmbracelet/crush/commit/5a6677cc52ea37212fd42e7fb8209b334eac019e) | taciturnaxolotl |
| 2026-12-21 | [fix(terminal): let sysadmin mode run blocked commands in terminals (#…](https://github.com/charmbracelet/crush/commit/cc9863d0961e8a460f2e49a6a863350207bfa009) | andrinoff |
| 2026-12-21 | [fix(db): stop database work on a full disk instead of crashing (#4823)](https://github.com/charmbracelet/crush/commit/a51016c42b822fcacbc80aac7ca3bdbb1750b85b) | andrinoff |
| 2026-12-21 | [chore(legal): @sundaysebasidian-byte has signed the CLA](https://github.com/charmbracelet/crush/commit/7ff8bf3f17bade3bdb4616e0d3205beb27b8f6da) | charmcli |
| 2026-12-19 | [fix(ui): load the sessions list without blocking (#4799)](https://github.com/charmbracelet/crush/commit/6b6bdf829a8b287ba78b0b4fc7cc80c72f933583) | Amolith |
| 2026-12-18 | [fix(agent): show provider failures as a short readable message](https://github.com/charmbracelet/crush/commit/4a8f66b80cc15a9000c534bbfc27e5a5b4fe94c7) | taciturnaxolotl |
| 2026-12-18 | [docs(server): document resuming event streams](https://github.com/charmbracelet/crush/commit/23b827f310e2bb652d5380555087bd54ebbb23df) | taciturnaxolotl |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
