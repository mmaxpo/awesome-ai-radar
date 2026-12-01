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
| 🐞 **Open issues + PRs** | [593](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0) — 2026-11-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 42.2 MB |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-12-01 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 4d ago</sub>

> **Better onboarding + maintenance**
> Hey all, hope all americans are having a great Thanksgiving! 🦃
> **Onboarding**
> We plan to work on the onboarding to help new Crush users. On this release we're shipping a first pass:
> * Before, we skipped the onboarding if any API were found on your ENV. Now we'll always show for new installations.
> * ENVs keep working as expected. If one was found for the chosen provider, Crush will just use it and won't ask you to paste an API key.
> …

### [v0.103.0](https://github.com/charmbracelet/crush/releases/tag/v0.103.0)
<sub>2026-11-26 · 5d ago</sub>

> **Client/server, OSC 7511, Turtle 🐢**
> Lots of new stuff in this one, plus a ton of fixes. Read on!
> **Second life 🛟**
> <img width="1000" alt="Rex demo" src="https://github.com/user-attachments/assets/6c0aed7f-7a2e-40be-884b-2ecab27f482d" />
> Terminals that support the Program Resume Protocol (OSC 7577), such as [Rex](https://www.superlogical.com/rex), can now bring Crush back after they restart, whether from an update, a crash, or a reboot. You'll land in the same session, in the same project folder. If you started Crush with a custom data folder or server, those come back too.
> **Client/Server Mode, Now in Your Config**
> …

### [v0.102.0](https://github.com/charmbracelet/crush/releases/tag/v0.102.0)
<sub>2026-11-19 · 12d ago</sub>

> **Channels, custom prompts and server hardening**
> There's so much good stuff in this release and we're really proud of _all_ of it. Read on for more.
> **BYO Prompts**
> At last, you can replace the system prompts with…whatever you want. And not just the main agent but prompts for subagents, planning, compaction, session titles and `crush init`:
> ```bash
> option prompt coder ~/.config/crush/prompts/coder.md.tpl
> …

### [v0.101.0](https://github.com/charmbracelet/crush/releases/tag/v0.101.0)
<sub>2026-11-12 · 19d ago</sub>

> **Skill toggles, tool timers and a faster Hyper ⚡**
> This release was brought to you by our team and our favorite contributors! Long awaited features ahead, read along!
> **Toggle skills**
> <img width="600" alt="Screenshot 2026-11-12 at 19 58 39" src="https://github.com/user-attachments/assets/99d45606-bdb9-4f99-8501-72fa7fc4c648" />
> Skills can now be switched on and off right from the command palette. Broken skills are easy to spot, too! (they're marked with a red × and the reason they failed)
> **🕐 How long is this taking?**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [ci(labeler): stop passing fetched issues to jq as one huge argument](https://github.com/charmbracelet/crush/commit/3fb10fcbc734b08b75e2d25eab6a690c96fa5720) | taciturnaxolotl |
| 2026-12-01 | [feat(config): let people choose which global skill folders load (#4445)](https://github.com/charmbracelet/crush/commit/19a00228767e5a9a52b242100e2d3de1fe5ea0cc) | taciturnaxolotl |
| 2026-12-01 | [chore(deps): update mvdan/sh and shcoreutils](https://github.com/charmbracelet/crush/commit/299caf1185558c01ad0f21c83f1595e0acdd33d4) | andreynering |
| 2026-12-01 | [chore(deps): update turtle coreutils to v0.2.0](https://github.com/charmbracelet/crush/commit/2e7a47572ec8e8ff08a7e7d8a2fd281eaa1e4150) | andreynering |
| 2026-12-01 | [chore(legal): @qyb156 has signed the CLA](https://github.com/charmbracelet/crush/commit/bd48ef887f475ec5816bff037347fd0d6916f233) | charmcli |
| 2026-12-01 | [chore(deps): bump the all group across 1 directory with 18 updates (#…](https://github.com/charmbracelet/crush/commit/0244c5aed055d209ef4797a735e281d9d0ffc81c) | dependabot[bot] |
| 2026-12-01 | [chore: auto-update files](https://github.com/charmbracelet/crush/commit/6eea0bc47693040c9000565d12f49f873c430828) | charmcli |
| 2026-12-01 | [feat: custom tools via plugins (#4052)](https://github.com/charmbracelet/crush/commit/b8717435f81d1d6647d1585fda65599074dbe1e8) | andrinoff |
| 2026-12-01 | [feat: provider plugins (#4036)](https://github.com/charmbracelet/crush/commit/e6ce4a44f288dcd4203129cdeee2e1ecfa580969) | andrinoff |
| 2026-11-30 | [feat(agent): persist and show reasoning effort of prism-routed models…](https://github.com/charmbracelet/crush/commit/9bf5585070072fd68c29a7935ee1df0a2598ed10) | andreynering |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
