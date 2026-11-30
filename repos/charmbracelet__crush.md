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
| 🐞 **Open issues + PRs** | [589](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0) — 2026-11-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 41.3 MB |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-11-30 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · 3d ago</sub>

> **Better onboarding + maintenance**
> Hey all, hope all americans are having a great Thanksgiving! 🦃
> **Onboarding**
> We plan to work on the onboarding to help new Crush users. On this release we're shipping a first pass:
> * Before, we skipped the onboarding if any API were found on your ENV. Now we'll always show for new installations.
> * ENVs keep working as expected. If one was found for the chosen provider, Crush will just use it and won't ask you to paste an API key.
> …

### [v0.103.0](https://github.com/charmbracelet/crush/releases/tag/v0.103.0)
<sub>2026-11-26 · 4d ago</sub>

> **Client/server, OSC 7511, Turtle 🐢**
> Lots of new stuff in this one, plus a ton of fixes. Read on!
> **Second life 🛟**
> <img width="1000" alt="Rex demo" src="https://github.com/user-attachments/assets/6c0aed7f-7a2e-40be-884b-2ecab27f482d" />
> Terminals that support the Program Resume Protocol (OSC 7577), such as [Rex](https://www.superlogical.com/rex), can now bring Crush back after they restart, whether from an update, a crash, or a reboot. You'll land in the same session, in the same project folder. If you started Crush with a custom data folder or server, those come back too.
> **Client/Server Mode, Now in Your Config**
> …

### [v0.102.0](https://github.com/charmbracelet/crush/releases/tag/v0.102.0)
<sub>2026-11-19 · 10d ago</sub>

> **Channels, custom prompts and server hardening**
> There's so much good stuff in this release and we're really proud of _all_ of it. Read on for more.
> **BYO Prompts**
> At last, you can replace the system prompts with…whatever you want. And not just the main agent but prompts for subagents, planning, compaction, session titles and `crush init`:
> ```bash
> option prompt coder ~/.config/crush/prompts/coder.md.tpl
> …

### [v0.101.0](https://github.com/charmbracelet/crush/releases/tag/v0.101.0)
<sub>2026-11-12 · 18d ago</sub>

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
| 2026-11-30 | [feat: add a configurable default mode (#4503)](https://github.com/charmbracelet/crush/commit/dd81dd1ce5ca1c24526127a0aaa01377c3fe60de) | andrinoff |
| 2026-11-30 | [fix(agent): frame messages that land mid-turn so the model acts on th…](https://github.com/charmbracelet/crush/commit/0fe8c376c9f17fa406aeb8199c0b8450aacf7c37) | taciturnaxolotl |
| 2026-11-30 | [feat(mouse): add configurable scroll speed (#3946)](https://github.com/charmbracelet/crush/commit/11e29ce16c40355ea9a9c5e1e5ac05218b97d2b1) | BrunoKrugel |
| 2026-11-30 | [fix(ui): show description when cycling back to the default mode (#4343)](https://github.com/charmbracelet/crush/commit/6e4a007d32fee0c0a474396557da1f003a6d09d5) | BrunoKrugel |
| 2026-11-30 | [feat(agent): warm prompt cache during long tool calls (#4011)](https://github.com/charmbracelet/crush/commit/1bdb16082ebb266e8be079ac612b16e2794cd89e) | taigrr |
| 2026-11-30 | [fix: support Copilot messages authentication (#4399)](https://github.com/charmbracelet/crush/commit/63e20424a90ea62498166ff84f99cecb4b77180c) | dmsft |
| 2026-11-30 | [fix(ui): break long paths in tool errors at slashes](https://github.com/charmbracelet/crush/commit/ca5ca5584d16f1044eefe0556d55b0ca191124ed) | taciturnaxolotl |
| 2026-11-30 | [fix(ui): keep the landing page's top row when everything fits](https://github.com/charmbracelet/crush/commit/81f07b94c15ed5121e2cb289b2c58ba2dd1fac75) | taciturnaxolotl |
| 2026-11-30 | [fix(ui): keep the compact details panel off the editor row](https://github.com/charmbracelet/crush/commit/90f9fad5b9f01bffc58381badeba9100b2eef7a6) | taciturnaxolotl |
| 2026-11-30 | [fix(ui): show answers before padding on a short confirm tab](https://github.com/charmbracelet/crush/commit/976cd73c1770bf937ecc8b1da078b4af9a13a8c7) | taciturnaxolotl |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
