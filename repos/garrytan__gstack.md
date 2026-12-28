# garrytan/gstack

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/garrytan/gstack)

> Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Garry Tan's Claude Code setup: 23 opinionated role tools |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 146.2k |
| 🍴 **Forks** | 21.6k |
| 🐞 **Open issues + PRs** | [76](https://github.com/garrytan/gstack/issues) |
| 💻 **Languages** | TypeScript 92% · Shell 5% · Go Template 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude-code` `code-review` `codex` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-03-11 |
| 📦 **Latest release** | [v1.116.0.0](https://github.com/garrytan/gstack/releases/tag/v1.116.0.0) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 350.3 MB |

## 📦 Recent releases

### [v1.116.0.0](https://github.com/garrytan/gstack/releases/tag/v1.116.0.0) — gstack v1.116.0.0
<sub>2026-12-27 · today</sub>

> **gstack 1.116.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **New installs now count how gstack is used, without your name or an ID for you or your computer.** If you already have gstack, nothing changes: your setting stays as it was, and an update never switches it on.
>   - On a new install, setup shows what is sent and how to turn it off. The first counts go out a day later at the earliest. In a European time zone, on UTC or without a time zone, setup asks first, and no answer means no.
>   - Turn it off with `~/.claude/skills/gstack/bin/gstack-config set telemetry off`, or set `DO_NOT_TRACK=1`. `gstack-telemetry-sync --show` in the same folder prints what would be sent. [What is sent, and what never is](https://github.com/garrytan/gstack/blob/v1.116.0.0/docs/privacy.md). ([#5917](https://github.com/garrytan/gstack/pull/5917), [#5916](https://github.com/garrytan/gstack/pull/5916))
> …

### [v1.115.0.0](https://github.com/garrytan/gstack/releases/tag/v1.115.0.0) — gstack v1.115.0.0
<sub>2026-12-26 · 2d ago</sub>

> **gstack 1.115.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **`/qa`, `/qa-only` and `/design-review` are gone.** Upgrading removes them from Claude Code, Codex and every other tool. In our tests, asking the agent directly did about as well or better, for less money. Ask instead:
>   - "Test <address or command> like a user would. Report what you saw happen; don't fix anything yet."
>   - "Open <address> at desktop and phone width. Fix what looks wrong, and show me before and after screenshots."
> …

### [v1.114.1.0](https://github.com/garrytan/gstack/releases/tag/v1.114.1.0) — gstack v1.114.1.0
<sub>2026-12-24 · 4d ago</sub>

> **gstack 1.114.1.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> **Before you update**
> - **Windows:** run `./setup` again after updating. The copies gstack makes for Codex and other tools now include the packages their commands need. We tested the install, not a full Claude Code or Codex session. ([#5811](https://github.com/garrytan/gstack/pull/5811))
> - **Your own gstack install now always wins over a copy kept inside a project.** If your team keeps gstack in a project, versions can now differ between teammates; `/gstack-upgrade` gets everyone on the latest. People without their own install still use the project's copy. ([#5819](https://github.com/garrytan/gstack/pull/5819))
> - **`browse` opens only browser profiles gstack made on this machine.** If a project already holds another one, gstack renames it, starts a new one and says where the old one is. After moving a project, or if you use `BROWSE_EXTENSIONS_DIR`, this happens once per project; the message says how to get your logins back. ([#5834](https://github.com/garrytan/gstack/pull/5834), [#5841](https://github.com/garrytan/gstack/pull/5841))
> …

### [v1.114.0.0](https://github.com/garrytan/gstack/releases/tag/v1.114.0.0) — gstack v1.114.0.0
<sub>2026-12-23 · 4d ago</sub>

> **gstack 1.114.0.0**
> **Includes a security fix. Please update.** Run `/gstack-upgrade`.
> gstack now needs far fewer model reviews, and no review stops because of how many rounds have run.
> **Before you update**
> - **Bun:** 1.4.2 is still the oldest supported version, and `./setup` refuses anything below 1.3.3. On Bun 1.4.2 or older you'll see one harmless extra line when gstack starts. `bun upgrade` removes it.
> - **Windows:** we tested the install, the core skills starting and the security fix, but not a full Claude Code or Codex session. Please update anyway.
> …

### [v1.113.3.0](https://github.com/garrytan/gstack/releases/tag/v1.113.3.0) — gstack v1.113.3.0
<sub>2026-12-22 · 5d ago</sub>

> **gstack v1.113.3.0**
> **This is a partial fix.** gstack now refuses to land in several cases where a serious review finding was still open; more changes to these checks will follow.
> v1.113.2.0 was never released. Everything it contained is here.
> **After upgrading:** Anyone with a pull request already marked ready needs to run `/gstack-ship` on it again, on the machine that reviewed it.
> **Claude Opus 5.6 data retention:** Default Anthropic Opus routing now uses Claude Opus 5.6 (`anthropic/claude-opus-5-6`), which requires 30-day data retention on the Claude API. If your organization uses zero data retention and is not eligible for Opus 5.6, requests will return a 400 error; the [full changelog](https://github.com/garrytan/gstack/blob/v1.113.3.0/CHANGELOG.md) shows how to stay on Opus 5.5 (`gstack-config set agent_model anthropic/claude-opus-5-5` and `gstack-config set autoplan_shadow_model claude-opus-5-5`).
> **Known limits**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [$gstack-review in Codex repairs the serious bugs it finds (#5949)](https://github.com/garrytan/gstack/commit/02281892935757bbb16d7a8b1ab6a279b01f538d) | garrytan |
| 2026-12-28 | [The daily model check no longer goes quiet while an older update is w…](https://github.com/garrytan/gstack/commit/a6c82ef453bdbd9e29f25f62fbb87707055d4ee3) | garrytan |
| 2026-12-28 | [Weekly jobs can finish green again: slow test files, one long test, t…](https://github.com/garrytan/gstack/commit/a7af9aec75430c0e04bc680a9e63fbe65a70e9b0) | garrytan |
| 2026-12-28 | [The daily model check skips Google's live and transcribe models (#5945)](https://github.com/garrytan/gstack/commit/0c2737435fd0c7635693b5de16dad79ef3ea3b15) | garrytan |
| 2026-12-28 | [/captain counts a day's money once (#5943)](https://github.com/garrytan/gstack/commit/126c6751e6440617cd1bc82ec811ef0270712652) | garrytan |
| 2026-12-28 | [The daily model check notices new model families (#5942)](https://github.com/garrytan/gstack/commit/18899acb00958c6dc54c44c1ee623e3eee99e5b9) | garrytan |
| 2026-12-27 | [Bring the README up to 1.116.0.0 (#5939)](https://github.com/garrytan/gstack/commit/09b19ebef0fdc27fa24251459a1b30035416491e) | garrytan |
| 2026-12-27 | [v1.116.0.0 release (#5938)](https://github.com/garrytan/gstack/commit/bde2664762177ed618a15366be6f36ec8f3d49ce) | garrytan |
| 2026-12-27 | [Tidy up the pre-push hook, browser skills and gstack-safe-git (#5935)](https://github.com/garrytan/gstack/commit/2f597b5fe3d82bbce115983b1faab588e7223aa4) | garrytan |
| 2026-12-27 | [Files behind redirects: one path for download and scrape (#5937)](https://github.com/garrytan/gstack/commit/c085d63f44d8d8d79f79098db73b8b09c10b6108) | garrytan |

[See all commits ↗](https://github.com/garrytan/gstack/commits)

## ⬇️ Get it

```bash
git clone https://github.com/garrytan/gstack.git
```
