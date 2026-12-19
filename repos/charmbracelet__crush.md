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
| 🐞 **Open issues + PRs** | [616](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v1.1.0](https://github.com/charmbracelet/crush/releases/tag/v1.1.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 50.2 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-19 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v1.1.0](https://github.com/charmbracelet/crush/releases/tag/v1.1.0)
<sub>2026-12-17 · yesterday</sub>

> **Your secrets stay yours 🔒**
> This release keeps secrets away from the model, shows the pictures your agent looks at right in the chat, and lets you flip through attachments without ever touching the mouse. Plus a pile of fixes that make long sessions and MCP servers behave better. Read on!
> **Secret redaction**
> Crush now hides secrets in tool output before the model ever sees them. When it reads a `.env` file, for example, the model gets this instead of your real tokens:
> ```text
> GITHUB_TOKEN=[REDACTED:github-token#3f9a1c]
> …

### [v1.0.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)
<sub>2026-12-10 · 8d ago</sub>

> [Crush](https://github.com/charmbracelet/crush), is terminal-based coding agent that works with pretty much any model. It's a small, statically-linked binary, with first class support for macOS, Linux, Windows, FreeBSD, OpenBSD, and more. In runs in a TUI by default but is very powerful headless.
> For more on Crush see, the [README](https://github.com/charmbracelet/crush), or read on for the v1.0.0 release notes.
> <img width="600" alt="header" src="https://github.com/user-attachments/assets/d423ba4c-22ab-4278-b77e-f4334f52e528" />
> **It’s v1 time**
> Crush is now v1.0.0! While this is somewhat of a symbolic release, we still worked really hard on making this happen!
> **But actually,** you made this happen, with your love, support, acute critique, and contributions across not only Crush, but the entire Charm ecosystem, which Crush is built on. Thank you for everything, and let’s keep moving!
> …

### [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)
<sub>2026-12-03 · 15d ago</sub>

> **Plugins + whole lot of speed 🔌**
> Hi! The exciting parts of this release are an initial foray into plugins, which allow custom OAuth providers and custom tools. We also made a bunch of things faster. Let's go!
> **Plugins**
> A plugin is a Bash script that adds providers or tools to Crush. If you've written a `crushrc`, you already know how: it's the same commands.
> Put one in `~/.config/crush/plugins/`, or in `.crush/plugins/` to keep it to a project, and Crush loads it the next time it starts. You can also install plugins straight from GitHub:
> ```bash
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 21d ago</sub>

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
| 2026-12-18 | [fix(agent): show provider failures as a short readable message](https://github.com/charmbracelet/crush/commit/4a8f66b80cc15a9000c534bbfc27e5a5b4fe94c7) | taciturnaxolotl |
| 2026-12-18 | [docs(server): document resuming event streams](https://github.com/charmbracelet/crush/commit/23b827f310e2bb652d5380555087bd54ebbb23df) | taciturnaxolotl |
| 2026-12-18 | [feat(server): let event streams resume after a dropped connection](https://github.com/charmbracelet/crush/commit/95ef35e0342e205640a8d8e8e36be6bd2fce2402) | taciturnaxolotl |
| 2026-12-18 | [chore: add mistral provider (#4810)](https://github.com/charmbracelet/crush/commit/54891921900fbd0cc6997c0e207eb64f9f4db619) | andreynering |
| 2026-12-18 | [fix(tools): read 100 lines by default in a context window of 16K or less](https://github.com/charmbracelet/crush/commit/c23fb091a4a59c21facf521449cb058642e07f7f) | taciturnaxolotl |
| 2026-12-18 | [docs: guide for building and retiring tools](https://github.com/charmbracelet/crush/commit/de8b998dcc08fce90370cd5486ac00b55196ea53) | taciturnaxolotl |
| 2026-12-18 | [feat(agent): ask once for the real call when a reply writes a tool ca…](https://github.com/charmbracelet/crush/commit/d3220788903677f11d49f9e4ac6ee6647a92abc6) | taciturnaxolotl |
| 2026-12-18 | [fix(agent): stop compacting when the context window cannot fit one step](https://github.com/charmbracelet/crush/commit/2f0e289b0db7ec22b741155d4210171af0b67650) | taciturnaxolotl |
| 2026-12-18 | [refactor(agent): give queued continuations one model](https://github.com/charmbracelet/crush/commit/f49cd4e18cdf92f7e52766427f124e69ff648012) | taciturnaxolotl |
| 2026-12-18 | [fix(agent): size tool output to the model's context window](https://github.com/charmbracelet/crush/commit/b534cf23400ef810bb7267557b6fde68ca314164) | taciturnaxolotl |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
