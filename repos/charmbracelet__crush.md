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
| ⭐ **Stars** | 29.3k |
| 🍴 **Forks** | 2.4k |
| 🐞 **Open issues + PRs** | [590](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 44.1 MB |
| 🌐 **Website** | https://crush.charm.land/ |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-04 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)
<sub>2026-12-03 · today</sub>

> **Plugins + whole lot of speed 🔌**
> Hi! The exciting parts of this release are an initial foray into plugins, which allow custom OAuth providers and custom tools. We also made a bunch of things faster. Let's go!
> **Plugins**
> A plugin is a Bash script that adds providers or tools to Crush. If you've written a `crushrc`, you already know how: it's the same commands.
> Put one in `~/.config/crush/plugins/`, or in `.crush/plugins/` to keep it to a project, and Crush loads it the next time it starts. You can also install plugins straight from GitHub:
> ```bash
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 6d ago</sub>

> **Better onboarding + maintenance**
> Hey all, hope all americans are having a great Thanksgiving! 🦃
> **Onboarding**
> We plan to work on the onboarding to help new Crush users. On this release we're shipping a first pass:
> * Before, we skipped the onboarding if any API were found on your ENV. Now we'll always show for new installations.
> * ENVs keep working as expected. If one was found for the chosen provider, Crush will just use it and won't ask you to paste an API key.
> …

### [v0.103.0](https://github.com/charmbracelet/crush/releases/tag/v0.103.0)
<sub>2026-11-26 · 7d ago</sub>

> **Client/server, OSC 7511, Turtle 🐢**
> Lots of new stuff in this one, plus a ton of fixes. Read on!
> **Second life 🛟**
> <img width="1000" alt="Rex demo" src="https://github.com/user-attachments/assets/6c0aed7f-7a2e-40be-884b-2ecab27f482d" />
> Terminals that support the Program Resume Protocol (OSC 7577), such as [Rex](https://www.superlogical.com/rex), can now bring Crush back after they restart, whether from an update, a crash, or a reboot. You'll land in the same session, in the same project folder. If you started Crush with a custom data folder or server, those come back too.
> **Client/Server Mode, Now in Your Config**
> …

### [v0.102.0](https://github.com/charmbracelet/crush/releases/tag/v0.102.0)
<sub>2026-11-19 · 14d ago</sub>

> **Channels, custom prompts and server hardening**
> There's so much good stuff in this release and we're really proud of _all_ of it. Read on for more.
> **BYO Prompts**
> At last, you can replace the system prompts with…whatever you want. And not just the main agent but prompts for subagents, planning, compaction, session titles and `crush init`:
> ```bash
> option prompt coder ~/.config/crush/prompts/coder.md.tpl
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [fix(message): keep deleted messages deleted (#4356)](https://github.com/charmbracelet/crush/commit/064780fb6563f150f2aaa1d4044ffd131d4d8f55) | Amolith |
| 2026-12-03 | [fix(message): write deltas sent during a flush (#4355)](https://github.com/charmbracelet/crush/commit/8e9040cfa8cc82013e24263d0e8efe842dc3a653) | Amolith |
| 2026-12-03 | [perf(ui): redraw only what changed while the pointer moves over a dia…](https://github.com/charmbracelet/crush/commit/a92362901db653b209da90c900daa9efe81f7d7e) | Amolith |
| 2026-12-03 | [fix(ui): make clicks act once, with the left button, on what they lan…](https://github.com/charmbracelet/crush/commit/d2bf9173c1f12da28cffdf626a4f381a03dd2162) | Amolith |
| 2026-12-03 | [fix(ui): send pastes and pointer input to an open dialog, not what it…](https://github.com/charmbracelet/crush/commit/c915c3d08368d8db0ad9e3e0a52af508713c77c5) | Amolith |
| 2026-12-03 | [fix(ui): keep question note drafts and stop clipped buttons from taki…](https://github.com/charmbracelet/crush/commit/9f6a42b4125e1b975fa1f6b28296c6aadf689216) | Amolith |
| 2026-12-03 | [fix(ui): fix dialog list rows and MCP sign-in (#4351)](https://github.com/charmbracelet/crush/commit/a1fe34de434072e2166589aa3a0f649fc41f40d8) | Amolith |
| 2026-12-03 | [fix(ui): stop the models dialog rewriting recent models while drawing](https://github.com/charmbracelet/crush/commit/0f3641a4de9c47278dbdcdaad60a906c8fcde300) | taciturnaxolotl |
| 2026-12-03 | [test(config): hide host AWS settings in the plugin test sandbox](https://github.com/charmbracelet/crush/commit/27c675322dd70574091ce1a3ffa57e51e3256d6c) | taciturnaxolotl |
| 2026-12-03 | [fix(ui): show refreshed catalogs in an open models dialog](https://github.com/charmbracelet/crush/commit/90f1f8b23c650f709213fe6665d3ad55b0860ec8) | taciturnaxolotl |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
