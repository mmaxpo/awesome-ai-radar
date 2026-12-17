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
| 🐞 **Open issues + PRs** | [661](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 49.5 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-17 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)
<sub>2026-12-10 · 6d ago</sub>

> [Crush](https://github.com/charmbracelet/crush), is terminal-based coding agent that works with pretty much any model. It's a small, statically-linked binary, with first class support for macOS, Linux, Windows, FreeBSD, OpenBSD, and more. In runs in a TUI by default but is very powerful headless.
> For more on Crush see, the [README](https://github.com/charmbracelet/crush), or read on for the v1.0.0 release notes.
> <img width="600" alt="header" src="https://github.com/user-attachments/assets/d423ba4c-22ab-4278-b77e-f4334f52e528" />
> **It’s v1 time**
> Crush is now v1.0.0! While this is somewhat of a symbolic release, we still worked really hard on making this happen!
> **But actually,** you made this happen, with your love, support, acute critique, and contributions across not only Crush, but the entire Charm ecosystem, which Crush is built on. Thank you for everything, and let’s keep moving!
> …

### [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)
<sub>2026-12-03 · 13d ago</sub>

> **Plugins + whole lot of speed 🔌**
> Hi! The exciting parts of this release are an initial foray into plugins, which allow custom OAuth providers and custom tools. We also made a bunch of things faster. Let's go!
> **Plugins**
> A plugin is a Bash script that adds providers or tools to Crush. If you've written a `crushrc`, you already know how: it's the same commands.
> Put one in `~/.config/crush/plugins/`, or in `.crush/plugins/` to keep it to a project, and Crush loads it the next time it starts. You can also install plugins straight from GitHub:
> ```bash
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 19d ago</sub>

> **Better onboarding + maintenance**
> Hey all, hope all americans are having a great Thanksgiving! 🦃
> **Onboarding**
> We plan to work on the onboarding to help new Crush users. On this release we're shipping a first pass:
> * Before, we skipped the onboarding if any API were found on your ENV. Now we'll always show for new installations.
> * ENVs keep working as expected. If one was found for the chosen provider, Crush will just use it and won't ask you to paste an API key.
> …

### [v0.103.0](https://github.com/charmbracelet/crush/releases/tag/v0.103.0)
<sub>2026-11-26 · 20d ago</sub>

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
| 2026-12-17 | [fix(ui): decode pictures off the update loop and stop eating alt+a (#…](https://github.com/charmbracelet/crush/commit/513dc4523f4085003224cbb2808083316f0cfc8d) | andrinoff |
| 2026-12-17 | [fix(copilot): refresh the session token when copilot answers 403 (#4767)](https://github.com/charmbracelet/crush/commit/12fd1f1b192e077b0d3b648f702258e0ef809195) | andrinoff |
| 2026-12-17 | [chore: auto-update files](https://github.com/charmbracelet/crush/commit/bdc09d20dc196918bb04e78fec4033110267e6f5) | charmcli |
| 2026-12-17 | [feat(ui): preview attachments with the keyboard and mouse (#4708)](https://github.com/charmbracelet/crush/commit/950e2e5703f38d2793feedd029c387a960aa0b45) | andrinoff |
| 2026-12-17 | [feat(ui): show images the agent views in the chat (#4568)](https://github.com/charmbracelet/crush/commit/7ead0facd3c530ea3ac6236c842100cb3cbe53ba) | andrinoff |
| 2026-12-17 | [perf(redact): check only what an edit changes for exposed secrets (#4…](https://github.com/charmbracelet/crush/commit/954d1d800689fca8b01bcba0ae091eee096a697c) | taciturnaxolotl |
| 2026-12-16 | [fix(ui): replay each wheel axis into the terminal on its own](https://github.com/charmbracelet/crush/commit/43ebb5b6be664f169136ba16c9250123b0f1fe3d) | taciturnaxolotl |
| 2026-12-16 | [refactor(ui): call the interactive terminal a panel, not a dialog](https://github.com/charmbracelet/crush/commit/b8f3736a1f5753ca2f7a384b3f0455a50d9e9007) | taciturnaxolotl |
| 2026-12-16 | [refactor(ui): draw the interactive terminal as a layer under the dialogs](https://github.com/charmbracelet/crush/commit/7136df485ebf9f2b471d2a2480e03a45d1a25c54) | taciturnaxolotl |
| 2026-12-16 | [fix(pinentry): honor pinentry-cache-timeout for git signing prompts (…](https://github.com/charmbracelet/crush/commit/59d99e1743f445dae6281da2f912f6b995ef89ec) | BrunoKrugel |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
