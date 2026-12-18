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
| 🐞 **Open issues + PRs** | [637](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v1.1.0](https://github.com/charmbracelet/crush/releases/tag/v1.1.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 49.7 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-18 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v1.1.0](https://github.com/charmbracelet/crush/releases/tag/v1.1.0)
<sub>2026-12-17 · today</sub>

> **Your secrets stay yours 🔒**
> This release keeps secrets away from the model, shows the pictures your agent looks at right in the chat, and lets you flip through attachments without ever touching the mouse. Plus a pile of fixes that make long sessions and MCP servers behave better. Read on!
> **Secret redaction**
> Crush now hides secrets in tool output before the model ever sees them. When it reads a `.env` file, for example, the model gets this instead of your real tokens:
> ```text
> GITHUB_TOKEN=[REDACTED:github-token#3f9a1c]
> …

### [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)
<sub>2026-12-10 · 7d ago</sub>

> [Crush](https://github.com/charmbracelet/crush), is terminal-based coding agent that works with pretty much any model. It's a small, statically-linked binary, with first class support for macOS, Linux, Windows, FreeBSD, OpenBSD, and more. In runs in a TUI by default but is very powerful headless.
> For more on Crush see, the [README](https://github.com/charmbracelet/crush), or read on for the v1.0.0 release notes.
> <img width="600" alt="header" src="https://github.com/user-attachments/assets/d423ba4c-22ab-4278-b77e-f4334f52e528" />
> **It’s v1 time**
> Crush is now v1.0.0! While this is somewhat of a symbolic release, we still worked really hard on making this happen!
> **But actually,** you made this happen, with your love, support, acute critique, and contributions across not only Crush, but the entire Charm ecosystem, which Crush is built on. Thank you for everything, and let’s keep moving!
> …

### [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)
<sub>2026-12-03 · 14d ago</sub>

> **Plugins + whole lot of speed 🔌**
> Hi! The exciting parts of this release are an initial foray into plugins, which allow custom OAuth providers and custom tools. We also made a bunch of things faster. Let's go!
> **Plugins**
> A plugin is a Bash script that adds providers or tools to Crush. If you've written a `crushrc`, you already know how: it's the same commands.
> Put one in `~/.config/crush/plugins/`, or in `.crush/plugins/` to keep it to a project, and Crush loads it the next time it starts. You can also install plugins straight from GitHub:
> ```bash
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 20d ago</sub>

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
| 2026-12-18 | [test(pinentry): keep the caller's prompt scope out of runner tests (#…](https://github.com/charmbracelet/crush/commit/8ea18e454256c36e4a9213b60040123a9383f7af) | taciturnaxolotl |
| 2026-12-18 | [fix(ui): draw every spinner label in the dim thinking color (#4784)](https://github.com/charmbracelet/crush/commit/144094ea1b086d515244a39100c670ff5dd5d32e) | taciturnaxolotl |
| 2026-12-18 | [fix(pinentry): only hand over the terminal to a pinentry drawing on i…](https://github.com/charmbracelet/crush/commit/00af7f073aa644d6b246229ffe552ce991cb76a9) | taciturnaxolotl |
| 2026-12-18 | [fix: stop tests and killed processes from leaving temp dirs behind (#…](https://github.com/charmbracelet/crush/commit/dc5b65e4ec0574373c88e714455ed290b99fd283) | taciturnaxolotl |
| 2026-12-17 | [perf(ui): time-box chat warm-up batches](https://github.com/charmbracelet/crush/commit/7fada4682fd4826aa2f39e1d8fec1ab006c9c7f9) | taciturnaxolotl |
| 2026-12-17 | [perf(ui): warm chat heights after loading a session](https://github.com/charmbracelet/crush/commit/a80335eb143755e49196c78be44e7c627dd32ca6) | taciturnaxolotl |
| 2026-12-17 | [perf(tools): stop blocking view and edit on LSP diagnostics](https://github.com/charmbracelet/crush/commit/f9b483003dbb0f4c2f9ed64f670992a2ff69dcd2) | taciturnaxolotl |
| 2026-12-17 | [perf(message): show the first streamed token without waiting for the …](https://github.com/charmbracelet/crush/commit/d0c231541020d393f8d9825c0bae952b9da33631) | taciturnaxolotl |
| 2026-12-17 | [perf(prompt): gather git context in parallel without the shell](https://github.com/charmbracelet/crush/commit/53e352ac27ddcb0dc3e43c9bd49820c23cb1ea8c) | taciturnaxolotl |
| 2026-12-17 | [test: re-record vcs after system prompt change](https://github.com/charmbracelet/crush/commit/04f4875f51b172b3bf22862403959044145fe15f) | andreynering |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
