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
| 🐞 **Open issues + PRs** | [619](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 48.7 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-16 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)
<sub>2026-12-10 · 5d ago</sub>

> [Crush](https://github.com/charmbracelet/crush), is terminal-based coding agent that works with pretty much any model. It's a small, statically-linked binary, with first class support for macOS, Linux, Windows, FreeBSD, OpenBSD, and more. In runs in a TUI by default but is very powerful headless.
> For more on Crush see, the [README](https://github.com/charmbracelet/crush), or read on for the v1.0.0 release notes.
> <img width="600" alt="header" src="https://github.com/user-attachments/assets/d423ba4c-22ab-4278-b77e-f4334f52e528" />
> **It’s v1 time**
> Crush is now v1.0.0! While this is somewhat of a symbolic release, we still worked really hard on making this happen!
> **But actually,** you made this happen, with your love, support, acute critique, and contributions across not only Crush, but the entire Charm ecosystem, which Crush is built on. Thank you for everything, and let’s keep moving!
> …

### [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)
<sub>2026-12-03 · 12d ago</sub>

> **Plugins + whole lot of speed 🔌**
> Hi! The exciting parts of this release are an initial foray into plugins, which allow custom OAuth providers and custom tools. We also made a bunch of things faster. Let's go!
> **Plugins**
> A plugin is a Bash script that adds providers or tools to Crush. If you've written a `crushrc`, you already know how: it's the same commands.
> Put one in `~/.config/crush/plugins/`, or in `.crush/plugins/` to keep it to a project, and Crush loads it the next time it starts. You can also install plugins straight from GitHub:
> ```bash
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 18d ago</sub>

> **Better onboarding + maintenance**
> Hey all, hope all americans are having a great Thanksgiving! 🦃
> **Onboarding**
> We plan to work on the onboarding to help new Crush users. On this release we're shipping a first pass:
> * Before, we skipped the onboarding if any API were found on your ENV. Now we'll always show for new installations.
> * ENVs keep working as expected. If one was found for the chosen provider, Crush will just use it and won't ask you to paste an API key.
> …

### [v0.103.0](https://github.com/charmbracelet/crush/releases/tag/v0.103.0)
<sub>2026-11-26 · 19d ago</sub>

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
| 2026-12-16 | [test(ui): stop syntax highlighting timeouts from changing diff colors…](https://github.com/charmbracelet/crush/commit/020f5bc9f418d6dd4f74d2e69b7d52d7f295a2b9) | taciturnaxolotl |
| 2026-12-16 | [test(ui): skip the dialog grace period with a test clock instead of s…](https://github.com/charmbracelet/crush/commit/e2ef954ea2ff6336eb9826745f7b90e9d3b5dae0) | taciturnaxolotl |
| 2026-12-16 | [test(server): attach the first client before the second joins the wor…](https://github.com/charmbracelet/crush/commit/3e9b8ddb098365790a8f514060d154fb06b8d02f) | taciturnaxolotl |
| 2026-12-16 | [test(agent): run the request guard stream tests on a fake clock (#4701)](https://github.com/charmbracelet/crush/commit/e0b72034ccdc091d882cdd55d76c08f876e6dc55) | taciturnaxolotl |
| 2026-12-15 | [docs(readme): link catwalk online catalog](https://github.com/charmbracelet/crush/commit/e814c9858408bb3ed87e7885bb8a1715cefdd649) | andreynering |
| 2026-12-15 | [fix(redact): stop hiding grep locations, ARNs, and doc placeholders (…](https://github.com/charmbracelet/crush/commit/0a7f3a3a2edafc579b578e4378f502312392d5e7) | taciturnaxolotl |
| 2026-12-15 | [test: fix flaky tests on slow and windows runners (#4692)](https://github.com/charmbracelet/crush/commit/fb9d643e312959a79a75d3bb8b3717ea520436a1) | andrinoff |
| 2026-12-15 | [chore: add `.editorconfig`](https://github.com/charmbracelet/crush/commit/ec38a40cef17327990499e099013d5e80a1c6259) | andreynering |
| 2026-12-15 | [ci: start build and test from the latest main build (#4691)](https://github.com/charmbracelet/crush/commit/86a55835545dbcd1317d73401731b78a7f82963a) | andrinoff |
| 2026-12-15 | [fix(agent): drop duplicate tool call ids from history (#4680)](https://github.com/charmbracelet/crush/commit/f52fb8ad9ac73538d92b4dcfcc7e1bc453d0c697) | andrinoff |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
