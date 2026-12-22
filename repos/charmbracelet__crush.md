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
| 🐞 **Open issues + PRs** | [625](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v1.1.0](https://github.com/charmbracelet/crush/releases/tag/v1.1.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 51.4 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-22 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v1.1.0](https://github.com/charmbracelet/crush/releases/tag/v1.1.0)
<sub>2026-12-17 · 4d ago</sub>

> **Secret redaction, images, and more**
> This release redacts secrets from the model model, adds image support in chat, and adds a cute little attachment viewer for text and image. Let's go!
> **Actual images in chat**
> <p><img width="800" alt="image" src="https://github.com/user-attachments/assets/87bea223-b430-4b33-8fd2-5557a32ca3f7" /></p>
> When the agent views an image with the `view` tool, you now see it right in the chat, instead of taking the model's word for what was in it. Terminals without graphics support get a colored half-block rendering. Don't want it?
> ```bash
> …

### [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)
<sub>2026-12-10 · 11d ago</sub>

> [Crush](https://github.com/charmbracelet/crush), is terminal-based coding agent that works with pretty much any model. It's a small, statically-linked binary, with first class support for macOS, Linux, Windows, FreeBSD, OpenBSD, and more. In runs in a TUI by default but is very powerful headless.
> For more on Crush see, the [README](https://github.com/charmbracelet/crush), or read on for the v1.0.0 release notes.
> <img width="600" alt="header" src="https://github.com/user-attachments/assets/d423ba4c-22ab-4278-b77e-f4334f52e528" />
> **It’s v1 time**
> Crush is now v1.0.0! While this is somewhat of a symbolic release, we still worked really hard on making this happen!
> **But actually,** you made this happen, with your love, support, acute critique, and contributions across not only Crush, but the entire Charm ecosystem, which Crush is built on. Thank you for everything, and let’s keep moving!
> …

### [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)
<sub>2026-12-03 · 18d ago</sub>

> **Plugins + whole lot of speed 🔌**
> Hi! The exciting parts of this release are an initial foray into plugins, which allow custom OAuth providers and custom tools. We also made a bunch of things faster. Let's go!
> **Plugins**
> A plugin is a Bash script that adds providers or tools to Crush. If you've written a `crushrc`, you already know how: it's the same commands.
> Put one in `~/.config/crush/plugins/`, or in `.crush/plugins/` to keep it to a project, and Crush loads it the next time it starts. You can also install plugins straight from GitHub:
> ```bash
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 24d ago</sub>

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
| 2026-12-22 | [feat(server): list MCP resources over the API (#4847)](https://github.com/charmbracelet/crush/commit/a925b62206b3e85cfcbd1436ce7e861c0bef0b91) | andrinoff |
| 2026-12-22 | [fix(server): answer client mistakes with 4xx instead of 500 or 200 (#…](https://github.com/charmbracelet/crush/commit/d8024331b80b52a4129e0407317d81e629c6479d) | andrinoff |
| 2026-12-22 | [feat(server): list custom commands over the API (#4846)](https://github.com/charmbracelet/crush/commit/591905f161c3b74da6fd5f4e9d890531ff59de89) | andrinoff |
| 2026-12-22 | [feat(server): notify clients when the prompt queue changes (#4839)](https://github.com/charmbracelet/crush/commit/814d85347b64812a1ab564e8a48806bf8b3ef82e) | andrinoff |
| 2026-12-22 | [feat(server): list project files over the API (#4845)](https://github.com/charmbracelet/crush/commit/8a92b938287548cf0ea161747c8e8609cfe2c2cd) | andrinoff |
| 2026-12-22 | [fix(server): resend waiting prompts when a client connects (#4844)](https://github.com/charmbracelet/crush/commit/d9d8b727d553b133a6b68c8adb1549c337a9a5a8) | andrinoff |
| 2026-12-22 | [fix(server): offer the interactive tools after a headless start (#4841)](https://github.com/charmbracelet/crush/commit/a0242e065ea9095c8eb6057e379bf06f98041607) | andrinoff |
| 2026-12-22 | [fix: keep gpg and ssh prompts working after the temp folder is cleane…](https://github.com/charmbracelet/crush/commit/d50d53243fe9e425a55646d251d7831f3fe68eaa) | andrinoff |
| 2026-12-22 | [fix(server): stop a session's run before deleting it (#4838)](https://github.com/charmbracelet/crush/commit/ca6c21d8279e66bd85b853f4a9664bb01c75679e) | andrinoff |
| 2026-12-22 | [feat(server): send a heartbeat on idle event streams (#4837)](https://github.com/charmbracelet/crush/commit/9693a8910f949c47824177046f6cca867c8f5064) | andrinoff |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
