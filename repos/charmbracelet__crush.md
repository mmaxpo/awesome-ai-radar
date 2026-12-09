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
| 🐞 **Open issues + PRs** | [602](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 47.0 MB |
| 🌐 **Website** | https://crush.charm.land |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-09 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v0.105.0](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)
<sub>2026-12-03 · 6d ago</sub>

> **Plugins + whole lot of speed 🔌**
> Hi! The exciting parts of this release are an initial foray into plugins, which allow custom OAuth providers and custom tools. We also made a bunch of things faster. Let's go!
> **Plugins**
> A plugin is a Bash script that adds providers or tools to Crush. If you've written a `crushrc`, you already know how: it's the same commands.
> Put one in `~/.config/crush/plugins/`, or in `.crush/plugins/` to keep it to a project, and Crush loads it the next time it starts. You can also install plugins straight from GitHub:
> ```bash
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 12d ago</sub>

> **Better onboarding + maintenance**
> Hey all, hope all americans are having a great Thanksgiving! 🦃
> **Onboarding**
> We plan to work on the onboarding to help new Crush users. On this release we're shipping a first pass:
> * Before, we skipped the onboarding if any API were found on your ENV. Now we'll always show for new installations.
> * ENVs keep working as expected. If one was found for the chosen provider, Crush will just use it and won't ask you to paste an API key.
> …

### [v0.103.0](https://github.com/charmbracelet/crush/releases/tag/v0.103.0)
<sub>2026-11-26 · 13d ago</sub>

> **Client/server, OSC 7511, Turtle 🐢**
> Lots of new stuff in this one, plus a ton of fixes. Read on!
> **Second life 🛟**
> <img width="1000" alt="Rex demo" src="https://github.com/user-attachments/assets/6c0aed7f-7a2e-40be-884b-2ecab27f482d" />
> Terminals that support the Program Resume Protocol (OSC 7577), such as [Rex](https://www.superlogical.com/rex), can now bring Crush back after they restart, whether from an update, a crash, or a reboot. You'll land in the same session, in the same project folder. If you started Crush with a custom data folder or server, those come back too.
> **Client/Server Mode, Now in Your Config**
> …

### [v0.102.0](https://github.com/charmbracelet/crush/releases/tag/v0.102.0)
<sub>2026-11-19 · 20d ago</sub>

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
| 2026-12-09 | [docs: fix the broken server link](https://github.com/charmbracelet/crush/commit/6aa202d6c4019f89b27b8b45b265e65f50da1ac9) | andrinoff |
| 2026-12-09 | [fix: question tool interaction](https://github.com/charmbracelet/crush/commit/feec09215b3eb82cc46cbcda5848014dfb06ae38) | andrinoff |
| 2026-12-09 | [fix: make macos glyphs off by default (#4592)](https://github.com/charmbracelet/crush/commit/a513069088c56ac2a854128cc0f64edeac57ebce) | andrinoff |
| 2026-12-09 | [fix(agent): use session model for Assisted-by trailer and crush_info …](https://github.com/charmbracelet/crush/commit/2c6613af0c0ab5d94693811abfdf12f988bcb922) | kr-subh |
| 2026-12-09 | [docs: fix link refs](https://github.com/charmbracelet/crush/commit/fde187a21a4064b1fc42c95bdbad7d5c7f38e4b3) | sam0uly |
| 2026-12-08 | [chore(legal): @kr-subh has signed the CLA](https://github.com/charmbracelet/crush/commit/6db1e6d3ab549fdd2001036438c0ae2ed08e355e) | charmcli |
| 2026-12-08 | [docs: updated docs content (#4535)](https://github.com/charmbracelet/crush/commit/63b18f9477bdc8e40864b23f5cb389153ed1712e) | sam0uly |
| 2026-12-08 | [readme: restore Catwalk art](https://github.com/charmbracelet/crush/commit/d94db4193e2d3ec5696c67a78b987a6e22b23185) | meowgorithm |
| 2026-12-08 | [chore(legal): @iyuzhang has signed the CLA](https://github.com/charmbracelet/crush/commit/c534c311316d4001d59191fdb32da04ceadde1e8) | charmcli |
| 2026-12-08 | [feat(ui): show model response completion timestamps (#4068)](https://github.com/charmbracelet/crush/commit/e6863e3d746f0d1f9b4679fc337d94b965c0789e) | goetzc |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
