# affaan-m/ECC

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/affaan-m/ECC)

> The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Agent harness optimization: skills, memory, security for Claude Code/Codex/Cursor |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 331.4k |
| 🍴 **Forks** | 48.2k |
| 🐞 **Open issues + PRs** | [314](https://github.com/affaan-m/ECC/issues) |
| 💻 **Languages** | JavaScript 76% · Python 11% · Rust 10% · Shell 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agents` `anthropic` `claude` `claude-code` `developer-tools` `llm` `mcp` `productivity` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2026-01-18 |
| 📦 **Latest release** | [v2.2.3](https://github.com/affaan-m/ECC/releases/tag/v2.2.3) — 2026-10-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 67.6 MB |
| 🌐 **Website** | https://ecc.tools |

## 📦 Recent releases

### [v2.2.3](https://github.com/affaan-m/ECC/releases/tag/v2.2.3)
<sub>2026-10-01 · 2mo ago</sub>

> **ECC 2.2.3**
> ECC 2.2.3 is a naming and release-reliability update. The project is called ECC
> everywhere it ships, starting with the `pi/core` profile, and the release
> workflow now waits long enough for npm to serve a freshly published version.
> **Naming**
> - `pi/core` no longer expands the project name: its README and the bundled
> …

### [v2.2.2](https://github.com/affaan-m/ECC/releases/tag/v2.2.2)
<sub>2026-09-30 · 2mo ago</sub>

> **ECC 2.2.2**
> ECC 2.2.2 adds `pi/core`, a curated Pi-native skills+prompts-only profile built for
> downstream packagers that mirror GitHub Releases, plus a set of packaging, memory,
> hooks, and Windows compatibility fixes.
> **Pi core profile**
> `pi/core/` is a self-contained package (`ecc-pi-core`) that downstream mirrors of the release
> …

### [v2.2.1](https://github.com/affaan-m/ECC/releases/tag/v2.2.1)
<sub>2026-09-08 · 3mo ago</sub>

> **ECC 2.2.1**
> ECC 2.2.1 is a bug and security patch for ECC 2.2. It keeps the published
> `v2.2.0` history immutable. These notes describe the prepared patch; publication
> and signing evidence are tracked separately in the release checklist.
> **Security and data protection**
> - GateGuard and governance capture recognize destructive PowerShell commands,
> …

### [v2.2.0](https://github.com/affaan-m/ECC/releases/tag/v2.2.0) — ECC 2.2.0: Guided Setup, Antigravity 2.0, and the Nasiko CLI Bridge
<sub>2026-08-28 · 4mo ago</sub>

> ECC 2.2 is here, led by one guided installer for Claude Code, Codex, and Kimi.
> It also adds native Antigravity 2.0 support and an experimental, opt-in Nasiko
> CLI lifecycle bridge.
> The release pipeline is stricter too: the exact npm archive must pass lifecycle
> tests on Linux, macOS, and Windows before `latest` moves.
> **One guided path into ECC**
> …

### [v2.1.0](https://github.com/affaan-m/ECC/releases/tag/v2.1.0) — ECC 2.1.0: Plan Canvas, Kimi Harness, and Self-Hosted Compute
<sub>2026-07-27 · 5mo ago</sub>

> **ECC 2.1.0: Plan Canvas, Kimi Harness, and Self-Hosted Compute**
> ECC 2.1 turns plan review into a visual loop and opens the harness to self-hosted models. Plan Canvas lets you review agent plans in the browser. Point at the part you mean instead of retyping it in chat. A new Kimi Code install target and a verified Itô GPU path make ECC + open-source models a first-class setup, backed by our public sponsors: Moonshot AI (Kimi), Itô, and Atlas Cloud.
> **Plan Canvas: review plans by pointing, not retyping**
> ![Plan Canvas demo: reviewing an ECC plan, attaching an annotation, chatting with the agent, and approving the plan](https://raw.githubusercontent.com/affaan-m/ECC/main/docs/releases/2.1.0/assets/ecc-plan-canvas-demo.gif)
> [Download the MP4 demo](https://raw.githubusercontent.com/affaan-m/ECC/main/docs/releases/2.1.0/assets/ecc-plan-canvas-demo.mp4)
> `/plan` ends with a confirm gate, and until now that review was a wall of markdown in the terminal. Now the agent opens the plan in a loopback-only browser canvas:
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [Revert "fix(hooks): detect OpenSSH/PGP keys, github_pat_, sk- keys, a…](https://github.com/affaan-m/ECC/commit/b5aa19e15c8fd370319ea22f8d1104d42aa0af34) | haelyra |
| 2026-12-28 | [fix(hooks): detect OpenSSH/PGP keys, github_pat_, sk- keys, and unquo…](https://github.com/affaan-m/ECC/commit/aa53ef14b8b27b56d504a1612e75b16efe16cbbf) | PraneetNS |
| 2026-12-28 | [Merge pull request #4600 from haelyra/maintainer/plan-canvas-markdown…](https://github.com/affaan-m/ECC/commit/c142035b501b4168681223f6ad3417e30ea6a594) | haelyra |
| 2026-12-28 | [fix(gateguard): classify commands that follow a shell reserved word (…](https://github.com/affaan-m/ECC/commit/5c589b6968c23a3abbf4f08b83d0cfba54ec8bb0) | uKeps |
| 2026-12-28 | [fix(hooks): accept quote marks inside unquoted Hookify values (#4490)](https://github.com/affaan-m/ECC/commit/6acabc299e46ac0a3df496d80a99e1463bda78df) | Jivhesh |
| 2026-12-28 | [fix(plan-canvas): keep parentheses in angle-bracketed addresses](https://github.com/affaan-m/ECC/commit/e1e022ed3b07e8f3b20e5f4f2968b3e5e0a2a050) | haelyra |
| 2026-12-28 | [fix(control-pane): order ancestor ecc2.toml paths root-to-leaf so clo…](https://github.com/affaan-m/ECC/commit/957202ab354defc87beb1eca755de696de8e5098) | lvhaojie456 |
| 2026-12-28 | [fix(plan-canvas): keep long gaps in link targets fast](https://github.com/affaan-m/ECC/commit/530faa489382ede157e358dfd0f6215a19c9c708) | Jivhesh |
| 2026-12-28 | [fix(plan-canvas): keep images and code spans out of link addresses](https://github.com/affaan-m/ECC/commit/bd711c09e581fbd6f5b71e0b228fb8adc5613837) | Jivhesh |
| 2026-12-28 | [fix(plan-canvas): link to the whole address when it has brackets or a…](https://github.com/affaan-m/ECC/commit/5d120e432ab2dbb4e8b56c839f1c9e0459b84899) | Jivhesh |

[See all commits ↗](https://github.com/affaan-m/ECC/commits)

## ⬇️ Get it

```bash
git clone https://github.com/affaan-m/ECC.git
```
