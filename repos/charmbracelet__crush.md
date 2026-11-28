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
| 🐞 **Open issues + PRs** | [613](https://github.com/charmbracelet/crush/issues) |
| 💻 **Languages** | Go 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `agentic-ai` `ai` `llms` `ravishing` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2025-05-21 |
| 📦 **Latest release** | [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0) — 2026-11-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 40.9 MB |

## 📦 Recent releases

### [nightly](https://github.com/charmbracelet/crush/releases/tag/nightly) _(pre-release)_
<sub>2026-11-28 · today</sub>

> ---
> <details>
> <summary>Verifying the artifacts</summary>
> First, download the [`checksums.txt` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt) and the [`checksums.txt.sigstore.json` file](https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt.sigstore.json) files, for example, with `wget`:
> ```bash
> wget 'https://github.com/charmbracelet/crush/releases/download/nightly/checksums.txt'
> …

### [v0.104.0](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)
<sub>2026-11-27 · yesterday</sub>

> **Better onboarding + maintenance**
> Hey all, hope all americans are having a great Thanksgiving! 🦃
> **Onboarding**
> We plan to work on the onboarding to help new Crush users. On this release we're shipping a first pass:
> * Before, we skipped the onboarding if any API were found on your ENV. Now we'll always show for new installations.
> * ENVs keep working as expected. If one was found for the chosen provider, Crush will just use it and won't ask you to paste an API key.
> …

### [v0.103.0](https://github.com/charmbracelet/crush/releases/tag/v0.103.0)
<sub>2026-11-26 · yesterday</sub>

> **Client/server, OSC 7511, Turtle 🐢**
> Lots of new stuff in this one, plus a ton of fixes. Read on!
> **Second life 🛟**
> <img width="1000" alt="Rex demo" src="https://github.com/user-attachments/assets/6c0aed7f-7a2e-40be-884b-2ecab27f482d" />
> Terminals that support the Program Resume Protocol (OSC 7577), such as [Rex](https://www.superlogical.com/rex), can now bring Crush back after they restart, whether from an update, a crash, or a reboot. You'll land in the same session, in the same project folder. If you started Crush with a custom data folder or server, those come back too.
> **Client/Server Mode, Now in Your Config**
> …

### [v0.102.0](https://github.com/charmbracelet/crush/releases/tag/v0.102.0)
<sub>2026-11-19 · 8d ago</sub>

> **Channels, custom prompts and server hardening**
> There's so much good stuff in this release and we're really proud of _all_ of it. Read on for more.
> **BYO Prompts**
> At last, you can replace the system prompts with…whatever you want. And not just the main agent but prompts for subagents, planning, compaction, session titles and `crush init`:
> ```bash
> option prompt coder ~/.config/crush/prompts/coder.md.tpl
> …

### [v0.101.0](https://github.com/charmbracelet/crush/releases/tag/v0.101.0)
<sub>2026-11-12 · 15d ago</sub>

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
| 2026-11-28 | [test(ui): check quit wrapping and arguments help by their properties](https://github.com/charmbracelet/crush/commit/96b74dfe8af4be4541d621ae48d7431f1b2a3ed4) | taciturnaxolotl |
| 2026-11-28 | [refactor(ui): mark credential confirmations explicitly in the layout](https://github.com/charmbracelet/crush/commit/ba323c5de16f8c9ce6655720a0e42476669c13a1) | taciturnaxolotl |
| 2026-11-28 | [refactor(ui): measure the arguments dialog chrome once](https://github.com/charmbracelet/crush/commit/5e69de54d374e6be5a9cd905673f7306fa87c4bc) | taciturnaxolotl |
| 2026-11-28 | [refactor(ui): let questions claim esc before the form cancels](https://github.com/charmbracelet/crush/commit/4851bfa6cfe41303e6e9e032bb69d2456ee3e669) | taciturnaxolotl |
| 2026-11-28 | [fix(ui): show permission requests in full before their spacing](https://github.com/charmbracelet/crush/commit/f7a6c6d2bb7679cdc5a5ee9e28d6ff94d845ad19) | taciturnaxolotl |
| 2026-11-28 | [refactor(ui): size the quit dialog from its measured content](https://github.com/charmbracelet/crush/commit/2a4bf61d60016f55abeea4d40f3b6399694d08ce) | taciturnaxolotl |
| 2026-11-28 | [refactor(ui): keep the dialog text wrapping helpers in one place](https://github.com/charmbracelet/crush/commit/bac9be4572cedf278b22eae31da64b5df7262ada) | taciturnaxolotl |
| 2026-11-28 | [refactor(ssh): derive prompt hints and copy from the prompt style](https://github.com/charmbracelet/crush/commit/b9baeabc733312b4a5dc41af272c18ac3df32b52) | taciturnaxolotl |
| 2026-11-28 | [refactor(ui): clear security key touch hints only when still showing](https://github.com/charmbracelet/crush/commit/a5cdc460c1e48378eb72da24826fe2aea69922c7) | taciturnaxolotl |
| 2026-11-28 | [test(ui): move sign-in tests next to the dialogs they cover](https://github.com/charmbracelet/crush/commit/396d0c7255ca4563dcc6d0b493e5e58a1f706692) | taciturnaxolotl |

[See all commits ↗](https://github.com/charmbracelet/crush/commits)

## ⬇️ Get it

```bash
git clone https://github.com/charmbracelet/crush.git
```
