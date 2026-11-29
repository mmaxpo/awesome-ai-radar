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
| ⭐ **Stars** | 29.2k |
| 🍴 **Forks** | 2.4k |
| 🐞 **Open issues + PRs** | [598](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0) — 2026-11-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 41.7 MB |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-11-29 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 2d ago</sub>

> **Better onboarding + maintenance**
> Hey all, hope all americans are having a great Thanksgiving! 🦃
> **Onboarding**
> We plan to work on the onboarding to help new Crush users. On this release we're shipping a first pass:
> * Before, we skipped the onboarding if any API were found on your ENV. Now we'll always show for new installations.
> * ENVs keep working as expected. If one was found for the chosen provider, Crush will just use it and won't ask you to paste an API key.
> …

### [v0.103.0](https://github.com/charmbracelet/crush/releases/tag/v0.103.0)
<sub>2026-11-26 · 2d ago</sub>

> **Client/server, OSC 7511, Turtle 🐢**
> Lots of new stuff in this one, plus a ton of fixes. Read on!
> **Second life 🛟**
> <img width="1000" alt="Rex demo" src="https://github.com/user-attachments/assets/6c0aed7f-7a2e-40be-884b-2ecab27f482d" />
> Terminals that support the Program Resume Protocol (OSC 7577), such as [Rex](https://www.superlogical.com/rex), can now bring Crush back after they restart, whether from an update, a crash, or a reboot. You'll land in the same session, in the same project folder. If you started Crush with a custom data folder or server, those come back too.
> **Client/Server Mode, Now in Your Config**
> …

### [v0.102.0](https://github.com/charmbracelet/crush/releases/tag/v0.102.0)
<sub>2026-11-19 · 9d ago</sub>

> **Channels, custom prompts and server hardening**
> There's so much good stuff in this release and we're really proud of _all_ of it. Read on for more.
> **BYO Prompts**
> At last, you can replace the system prompts with…whatever you want. And not just the main agent but prompts for subagents, planning, compaction, session titles and `crush init`:
> ```bash
> option prompt coder ~/.config/crush/prompts/coder.md.tpl
> …

### [v0.101.0](https://github.com/charmbracelet/crush/releases/tag/v0.101.0)
<sub>2026-11-12 · 16d ago</sub>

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
| 2026-11-29 | [feat(agent): report background jobs back to the agent when they finis…](https://github.com/charmbracelet/crush/commit/3141f4fcb66aae1bf184e5b50bf5ed82c4d757f9) | taciturnaxolotl |
| 2026-11-29 | [feat: show and list background jobs, scoped to their session (#4358)](https://github.com/charmbracelet/crush/commit/4b6dd748bd128990b78a8d0e1ed819cd3091b5ff) | taciturnaxolotl |
| 2026-11-29 | [fix: use blocking delegation in local crush run (#4390)](https://github.com/charmbracelet/crush/commit/f5061c68da7ffb26f7305769255ba1251a95653b) | Luxe7 |
| 2026-11-29 | [fix(ui): keep sidebar, landing and pills within short and narrow term…](https://github.com/charmbracelet/crush/commit/d22914ee135957decae0f55bb89c280b2dcf5400) | taciturnaxolotl |
| 2026-11-29 | [fix(ui): keep resource lists inside narrow columns](https://github.com/charmbracelet/crush/commit/c9c7759308d367d8a9d77557972e7bfa57ce19e1) | taciturnaxolotl |
| 2026-11-29 | [fix(ui): show one list row in a picker with a single row to spare](https://github.com/charmbracelet/crush/commit/4be11b29f41caab881bb3f2169b61bbd7dfd9ae8) | taciturnaxolotl |
| 2026-11-29 | [fix(ui): let the image picker's file list regrow after a shrink](https://github.com/charmbracelet/crush/commit/a63b7ff93dba23a3d96ca4614d41985ff2209297) | taciturnaxolotl |
| 2026-11-29 | [fix(ui): let the reasoning picker shrink to fit a short terminal](https://github.com/charmbracelet/crush/commit/785537f76f44fb6d0b4444a7ad406c39988b4345) | taciturnaxolotl |
| 2026-11-29 | [fix(ui): keep the quit dialog's border in a short terminal](https://github.com/charmbracelet/crush/commit/1fa7a825402f3f76edc079390c241cf637843899) | taciturnaxolotl |
| 2026-11-29 | [fix(ui): drop blank rows around credential inputs before key details](https://github.com/charmbracelet/crush/commit/cd2f03fdaa5f3fc2d67fa7133f985177260253e3) | taciturnaxolotl |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
