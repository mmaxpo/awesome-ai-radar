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
| ⭐ **Stars** | 29.7k |
| 🍴 **Forks** | 2.4k |
| 🐞 **Open issues + PRs** | [634](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 48.0 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-14 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)
<sub>2026-12-10 · 4d ago</sub>

> [Crush](https://github.com/charmbracelet/crush), is terminal-based coding agent that works with pretty much any model. It's a small, statically-linked binary, with first class support for macOS, Linux, Windows, FreeBSD, OpenBSD, and more. In runs in a TUI by default but is very powerful headless.
> For more on Crush see, the [README](https://github.com/charmbracelet/crush), or read on for the v1.0.0 release notes.
> <img width="600" alt="header" src="https://github.com/user-attachments/assets/d423ba4c-22ab-4278-b77e-f4334f52e528" />
> **It’s v1 time**
> Crush is now v1.0.0! While this is somewhat of a symbolic release, we still worked really hard on making this happen!
> **But actually,** you made this happen, with your love, support, acute critique, and contributions across not only Crush, but the entire Charm ecosystem, which Crush is built on. Thank you for everything, and let’s keep moving!
> …

### [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)
<sub>2026-12-03 · 11d ago</sub>

> **Plugins + whole lot of speed 🔌**
> Hi! The exciting parts of this release are an initial foray into plugins, which allow custom OAuth providers and custom tools. We also made a bunch of things faster. Let's go!
> **Plugins**
> A plugin is a Bash script that adds providers or tools to Crush. If you've written a `crushrc`, you already know how: it's the same commands.
> Put one in `~/.config/crush/plugins/`, or in `.crush/plugins/` to keep it to a project, and Crush loads it the next time it starts. You can also install plugins straight from GitHub:
> ```bash
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 17d ago</sub>

> **Better onboarding + maintenance**
> Hey all, hope all americans are having a great Thanksgiving! 🦃
> **Onboarding**
> We plan to work on the onboarding to help new Crush users. On this release we're shipping a first pass:
> * Before, we skipped the onboarding if any API were found on your ENV. Now we'll always show for new installations.
> * ENVs keep working as expected. If one was found for the chosen provider, Crush will just use it and won't ask you to paste an API key.
> …

### [v0.103.0](https://github.com/charmbracelet/crush/releases/tag/v0.103.0)
<sub>2026-11-26 · 18d ago</sub>

> **Client/server, OSC 7511, Turtle 🐢**
> Lots of new stuff in this one, plus a ton of fixes. Read on!
> **Second life 🛟**
> <img width="1000" alt="Rex demo" src="https://github.com/user-attachments/assets/6c0aed7f-7a2e-40be-884b-2ecab27f482d" />
> Terminals that support the Program Resume Protocol (OSC 7577), such as [Rex](https://www.superlogical.com/rex), can now bring Crush back after they restart, whether from an update, a crash, or a reboot. You'll land in the same session, in the same project folder. If you started Crush with a custom data folder or server, those come back too.
> **Client/Server Mode, Now in Your Config**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [chore(legal): @mgood has signed the CLA](https://github.com/charmbracelet/crush/commit/01c54f5b1f56127850d00e9428bddd0e080e174d) | charmcli |
| 2026-12-14 | [feat(agent): hide secrets in tool output before it reaches the model …](https://github.com/charmbracelet/crush/commit/f58b9be115548552078de30ef52c0834a3612200) | andrinoff |
| 2026-12-14 | [test(workspace): stop the terminal routing test failing on unlucky cl…](https://github.com/charmbracelet/crush/commit/2feaaf328594850544d9f7df80b692fa4573cb8d) | taciturnaxolotl |
| 2026-12-14 | [test(ui): stop the image cache tests racing on the shared cache (#4635)](https://github.com/charmbracelet/crush/commit/3af8d486866791f614abd4d88e69604f912dc97f) | taciturnaxolotl |
| 2026-12-14 | [docs(release): explain why non-arm64 Android targets are excluded (#4…](https://github.com/charmbracelet/crush/commit/3fd6ada943edcc6c96d88cc6095a05c4122a6971) | mvanhorn |
| 2026-12-14 | [chore(deps): update turtle](https://github.com/charmbracelet/crush/commit/c0c773f1e8f1a2ab5a4109c23bf67da44842fa78) | andreynering |
| 2026-12-14 | [chore(legal): @FazeelUsmani has signed the CLA](https://github.com/charmbracelet/crush/commit/95a6c8daa4b0c48124c67e3d2fcc851d831026d0) | charmcli |
| 2026-12-14 | [chore: add xiaomi mimo provider (#4658)](https://github.com/charmbracelet/crush/commit/9940f2bd8e085d1303aa80828b0c0f13e9c7a52f) | andreynering |
| 2026-12-14 | [fix(sec): keep plan mode subagents from running shell commands (#4654)](https://github.com/charmbracelet/crush/commit/cc5c3f5baa0ee7d48a2177216b643c925bbc289b) | andrinoff |
| 2026-12-14 | [fix(agent): apply model provider options to session title generation …](https://github.com/charmbracelet/crush/commit/5a25fa7b8b86a5055955d71b8ee4f85666678fcd) | joestump |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
