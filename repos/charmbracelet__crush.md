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
| 🐞 **Open issues + PRs** | [597](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 47.5 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-08 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)
<sub>2026-12-03 · 5d ago</sub>

> **Plugins + whole lot of speed 🔌**
> Hi! The exciting parts of this release are an initial foray into plugins, which allow custom OAuth providers and custom tools. We also made a bunch of things faster. Let's go!
> **Plugins**
> A plugin is a Bash script that adds providers or tools to Crush. If you've written a `crushrc`, you already know how: it's the same commands.
> Put one in `~/.config/crush/plugins/`, or in `.crush/plugins/` to keep it to a project, and Crush loads it the next time it starts. You can also install plugins straight from GitHub:
> ```bash
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 11d ago</sub>

> **Better onboarding + maintenance**
> Hey all, hope all americans are having a great Thanksgiving! 🦃
> **Onboarding**
> We plan to work on the onboarding to help new Crush users. On this release we're shipping a first pass:
> * Before, we skipped the onboarding if any API were found on your ENV. Now we'll always show for new installations.
> * ENVs keep working as expected. If one was found for the chosen provider, Crush will just use it and won't ask you to paste an API key.
> …

### [v0.103.0](https://github.com/charmbracelet/crush/releases/tag/v0.103.0)
<sub>2026-11-26 · 12d ago</sub>

> **Client/server, OSC 7511, Turtle 🐢**
> Lots of new stuff in this one, plus a ton of fixes. Read on!
> **Second life 🛟**
> <img width="1000" alt="Rex demo" src="https://github.com/user-attachments/assets/6c0aed7f-7a2e-40be-884b-2ecab27f482d" />
> Terminals that support the Program Resume Protocol (OSC 7577), such as [Rex](https://www.superlogical.com/rex), can now bring Crush back after they restart, whether from an update, a crash, or a reboot. You'll land in the same session, in the same project folder. If you started Crush with a custom data folder or server, those come back too.
> **Client/Server Mode, Now in Your Config**
> …

### [v0.102.0](https://github.com/charmbracelet/crush/releases/tag/v0.102.0)
<sub>2026-11-19 · 18d ago</sub>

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
| 2026-12-08 | [chore(legal): @iyuzhang has signed the CLA](https://github.com/charmbracelet/crush/commit/c534c311316d4001d59191fdb32da04ceadde1e8) | charmcli |
| 2026-12-08 | [feat(ui): show model response completion timestamps (#4068)](https://github.com/charmbracelet/crush/commit/e6863e3d746f0d1f9b4679fc337d94b965c0789e) | goetzc |
| 2026-12-08 | [feat(ui): use macOS modifier glyphs in key hints (#4130)](https://github.com/charmbracelet/crush/commit/d099c1e9a50b28b2777b5ded63cac6d605d8d8e2) | LarsArtmann |
| 2026-12-08 | [fix(agent): cap oversized tool results before they reach the model (#…](https://github.com/charmbracelet/crush/commit/2d5e33f5df23ca8d049dc4ce2172878064045cc2) | andrinoff |
| 2026-12-08 | [fix(ui): accept alt+enter as newline for terminals sending ESC CR (#4…](https://github.com/charmbracelet/crush/commit/7c7e19cb79292cd31f17de9570e1fdf90a6cb8c5) | andrinoff |
| 2026-12-08 | [fix(message): keep reasoning signatures when updating reasoning (#4569)](https://github.com/charmbracelet/crush/commit/a80e4ccb8960c8c37cdbb8d93b986f692c005503) | andrinoff |
| 2026-12-08 | [feat(ui): clickable hyperlinks (#4397)](https://github.com/charmbracelet/crush/commit/0ea3a8a5e731a1dc26efad055e0dbb6936be52f1) | BrunoKrugel |
| 2026-12-08 | [chore: auto-update files](https://github.com/charmbracelet/crush/commit/b9372cdf5d282ea4607b322fe48dbffe0fc80429) | charmcli |
| 2026-12-08 | [feat: configure how full the context gets before auto-summarizing (#4…](https://github.com/charmbracelet/crush/commit/589aecf23046c31283e964a5c8df94bbb0a329d2) | andrinoff |
| 2026-12-08 | [chore(legal): @rajdip-b has signed the CLA](https://github.com/charmbracelet/crush/commit/f795d85bd043f84350a8052b8d1e15a438e3817b) | charmcli |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
