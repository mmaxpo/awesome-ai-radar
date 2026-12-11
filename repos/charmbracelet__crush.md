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
| ⭐ **Stars** | 29.5k |
| 🍴 **Forks** | 2.4k |
| 🐞 **Open issues + PRs** | [604](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 47.1 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-11 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)
<sub>2026-12-10 · yesterday</sub>

> [Crush](https://github.com/charmbracelet/crush), is terminal-based coding agent that works with pretty much any model. It's a small, statically-linked binary, with first class support for macOS, Linux, Windows, FreeBSD, OpenBSD, and more. In runs in a TUI by default but is very powerful headless.
> For more on Crush see, the [README](https://github.com/charmbracelet/crush), or read on for the v1.0.0 release notes.
> <img width="600" alt="header" src="https://github.com/user-attachments/assets/d423ba4c-22ab-4278-b77e-f4334f52e528" />
> **It’s v1 time**
> Crush is now v1.0.0! While this is somewhat of a symbolic release, we still worked really hard on making this happen!
> **But actually,** you made this happen, with your love, support, acute critique, and contributions across not only Crush, but the entire Charm ecosystem, which Crush is built on. Thank you for everything, and let’s keep moving!
> …

### [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)
<sub>2026-12-03 · 8d ago</sub>

> **Plugins + whole lot of speed 🔌**
> Hi! The exciting parts of this release are an initial foray into plugins, which allow custom OAuth providers and custom tools. We also made a bunch of things faster. Let's go!
> **Plugins**
> A plugin is a Bash script that adds providers or tools to Crush. If you've written a `crushrc`, you already know how: it's the same commands.
> Put one in `~/.config/crush/plugins/`, or in `.crush/plugins/` to keep it to a project, and Crush loads it the next time it starts. You can also install plugins straight from GitHub:
> ```bash
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 14d ago</sub>

> **Better onboarding + maintenance**
> Hey all, hope all americans are having a great Thanksgiving! 🦃
> **Onboarding**
> We plan to work on the onboarding to help new Crush users. On this release we're shipping a first pass:
> * Before, we skipped the onboarding if any API were found on your ENV. Now we'll always show for new installations.
> * ENVs keep working as expected. If one was found for the chosen provider, Crush will just use it and won't ask you to paste an API key.
> …

### [v0.103.0](https://github.com/charmbracelet/crush/releases/tag/v0.103.0)
<sub>2026-11-26 · 15d ago</sub>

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
| 2026-12-11 | [docs: update catwalk logo](https://github.com/charmbracelet/crush/commit/566aef0689e6a0395a93372d53822a6248275d67) | andreynering |
| 2026-12-11 | [chore: auto-update files](https://github.com/charmbracelet/crush/commit/902906aee31cd5c0f7ab517d042e0e187cda65d4) | charmcli |
| 2026-12-11 | [feat(cli): add `--sysadmin` as alias to `-yy` (#4617)](https://github.com/charmbracelet/crush/commit/8d885f5075f3bc111e763c7832d482dd65369a90) | andreynering |
| 2026-12-10 | [fix: don't repeat onboarding when a config defines providers (#4603)](https://github.com/charmbracelet/crush/commit/e833ada3a10a084c2068539a110d0f9cd72fed43) | andreynering |
| 2026-12-10 | [feat(ui): show how long job tools ran in their headers](https://github.com/charmbracelet/crush/commit/262d1d998ec7d564e0999438b024f9e8a0b24619) | taciturnaxolotl |
| 2026-12-10 | [feat(ui): time tool calls from when they run and keep the turn timer …](https://github.com/charmbracelet/crush/commit/1aa942d1cf0d74cac902e3baa434a4c6b8d5a789) | taciturnaxolotl |
| 2026-12-10 | [readme: update charm usage numbers](https://github.com/charmbracelet/crush/commit/d0d0fc1859cf2fe8f1392d1b50029a5aed2ac1dc) | meowgorithm |
| 2026-12-10 | [v1.0.0](https://github.com/charmbracelet/crush/commit/4ffa23c99ecc5d125c5770605bbe2999f10dd9f0) | andrinoff |
| 2026-12-10 | [test(ui): confirm a Sysadmin default with a deliberate second click](https://github.com/charmbracelet/crush/commit/379d2e50b7cb04cf0a5a68942ff6883c1b74b64f) | andrinoff |
| 2026-12-10 | [fix(ui): fill the normal mode badge green like the other mode badges](https://github.com/charmbracelet/crush/commit/16572f2c385255b7500c80ec135dff3098124bbc) | andrinoff |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
