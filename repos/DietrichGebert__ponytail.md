# DietrichGebert/ponytail

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/DietrichGebert/ponytail)

> Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Rules for coding agents |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 208.5k |
| 🍴 **Forks** | 12.1k |
| 🐞 **Open issues + PRs** | [339](https://github.com/DietrichGebert/ponytail/issues) |
| 💻 **Languages** | JavaScript 53% · TypeScript 24% · Python 22% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude` `claude-code` `claude-code-plugin` `cursor-rules` `developer-tools` `llm` `prompt-engineering` `yagni` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2026-06-12 |
| 📦 **Latest release** | [v5.3.3](https://github.com/DietrichGebert/ponytail/releases/tag/v5.3.3) — 2026-10-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 12.9 MB |
| 🌐 **Website** | https://ponytail.dev |

## 📦 Recent releases

### [v5.3.3](https://github.com/DietrichGebert/ponytail/releases/tag/v5.3.3)
<sub>2026-10-29 · 1mo ago</sub>

> This one cleans up the band. On Team, Enterprise and managed machines the warning on your first prompt is gone, and the band shows your model and session name again. In VS Code it stays on one line, other plugins' commands no longer print under ponytail's name, and the noisy "duplicate?" hint is gone.
> **What's Changed**
> * fix(band): show the level again after /clear and /resume by @timofeevAV in https://github.com/DietrichGebert/ponytail/pull/1161
> * fix(map): raise the git ls-files buffer so large repos keep tracked files by @HyperionBurn in https://github.com/DietrichGebert/ponytail/pull/1156
> * ci: run agentic benchmark selftest in test workflow by @ml-lubich in https://github.com/DietrichGebert/ponytail/pull/1154
> * docs: clarify Cursor mode state scope by @Boulea7 in https://github.com/DietrichGebert/ponytail/pull/1135
> …

### [v5.3.2](https://github.com/DietrichGebert/ponytail/releases/tag/v5.3.2)
<sub>2026-10-16 · 1mo ago</sub>

> Ponytail 5.3.2 brings your old sessions to the board. `/ponytail band import` reads your past Claude Code sessions once and adds them with their cost, agent time and tokens, so you can compare them with today's. The board also shows which model each session used.
> **What's Changed**
> * feat(band): past sessions and the model on the board by @DietrichGebert in https://github.com/DietrichGebert/ponytail/pull/1152
> * chore: release v5.3.2 by @DietrichGebert in https://github.com/DietrichGebert/ponytail/pull/1153
> **Full Changelog**: https://github.com/DietrichGebert/ponytail/compare/v5.3.1...v5.3.2

### [v5.3.1](https://github.com/DietrichGebert/ponytail/releases/tag/v5.3.1)
<sub>2026-10-16 · 1mo ago</sub>

> Ponytail 5.3.1 fixes the band from 5.3. Other mods above the Claude Code prompt now show below the band instead of disappearing, and on Windows the band finds its files without `HOME` and writes the task ledger and board without `mkdir`. Thanks to @AllDmeat and @mohofo7 for the fixes, and to @tomkor and @1410822048 for the reports.
> **What's Changed**
> * fix(band): stack other mods' bands below ours instead of replacing them by @AllDmeat in https://github.com/DietrichGebert/ponytail/pull/1146
> * fix(band): fall back to USERPROFILE when HOME is unset by @mohofo7 in https://github.com/DietrichGebert/ponytail/pull/1144
> * fix(band): write the ledger and board without mkdir by @mohofo7 in https://github.com/DietrichGebert/ponytail/pull/1145
> * chore: release v5.3.1 by @DietrichGebert in https://github.com/DietrichGebert/ponytail/pull/1147
> …

### [v5.3.0](https://github.com/DietrichGebert/ponytail/releases/tag/v5.3.0)
<sub>2026-10-16 · 1mo ago</sub>

> Ponytail 5.3 puts a band above the Claude Code prompt: what the current task costs, its tokens and agent time, how much existing code it reused, and whether the tests still pass. One click opens the board, a local page with every task across your projects and a card to share. Everything stays on your machine by default, `/ponytail band` hides it, and it needs Claude Code 2.1.290 or later.
> ![The ponytail band in Claude Code](https://raw.githubusercontent.com/DietrichGebert/ponytail/v5.3.0/assets/band/band.png)
> **What's Changed**
> * fix(qoder): keep the ruleset on the /ponytail default turn by @htjworld in https://github.com/DietrichGebert/ponytail/pull/1115
> * fix(hermes): send the off notice after /ponytail off (#1121) by @szsunyuan in https://github.com/DietrichGebert/ponytail/pull/1122
> * fix(skills): remove misleading one-shot revert instructions by @kaya0s in https://github.com/DietrichGebert/ponytail/pull/1125
> …

### [v5.2.0](https://github.com/DietrichGebert/ponytail/releases/tag/v5.2.0)
<sub>2026-10-13 · 1mo ago</sub>

> Mostly fixes for the level you pick. It now survives context compaction instead of falling back to the default, and on macOS the hooks can no longer lose their output, so the ruleset always arrives.
> Also in here: the Cursor installer leaves hooks.json files it doesn't understand alone and no longer removes your own hooks with a similar name, OpenCode doesn't get stuck in review anymore and supports `/ponytail default`, pi completes `/ponytail` arguments, and OMP starts new sessions at the default level. Thanks to everyone who sent fixes!
> **What's Changed**
> * fix(bench): a crashed cell no longer crashes the run summary by @DietrichGebert in https://github.com/DietrichGebert/ponytail/pull/1110
> * docs: manual Hermes install until Hermes fixes its plugin.json check by @DietrichGebert in https://github.com/DietrichGebert/ponytail/pull/1111
> * feat(pi-extension): autocomplete /ponytail arguments by @ruttybob in https://github.com/DietrichGebert/ponytail/pull/1080
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [fix(band): import transcripts written before origin markers (#1593)](https://github.com/DietrichGebert/ponytail/commit/2f9ecb8af28c4a9382bf2004710a1b1078dc1ffb) | zhangkom |
| 2026-12-10 | [fix(band): drop malformed ledger rows from the board instead of count…](https://github.com/DietrichGebert/ponytail/commit/025dd5eee267e68e46ea0ef5cfdfe55b8f8c2f60) | NavpreetSSidhu |
| 2026-12-10 | [fix(band): import worktree copies as one session (#1594)](https://github.com/DietrichGebert/ponytail/commit/0e510e54ef677f9e5e4619f5264d20d9b107b297) | zhangkom |
| 2026-12-10 | [fix(band): keep distinct session IDs and resume old ledger entries (#…](https://github.com/DietrichGebert/ponytail/commit/5ddd8bd725208d5dfdc83d716c796c63b61108d3) | DietrichGebert |
| 2026-12-10 | [make webhook task names opt-in (#1322)](https://github.com/DietrichGebert/ponytail/commit/940053c896811bf20784db9f65986fe8bf3440fa) | AnuragVerma777 |
| 2026-12-10 | [fix(band): search only the source files the band parses at start-up (…](https://github.com/DietrichGebert/ponytail/commit/630f1a444fc389af97c32a8ff661581bb0744289) | Vaibhav2824 |
| 2026-12-10 | [fix(hooks): ignore a mode flag that isn't a known level (#1559)](https://github.com/DietrichGebert/ponytail/commit/f8fbfb1044dcd7e59ca6c14c81a8e1e6667bf0b7) | mirfalltnixein |
| 2026-12-10 | [fix(hooks): keep config.json when /ponytail default cannot parse it (…](https://github.com/DietrichGebert/ponytail/commit/c24a605132c44e8e222874146d280ee995d115ac) | danieldutu |
| 2026-12-10 | [fix(config): preserve settings on interrupted default-mode saves (#1623)](https://github.com/DietrichGebert/ponytail/commit/596f168726e3fa14f794cc4c1d7a2bb517f62898) | DietrichGebert |
| 2026-12-10 | [fix(hooks): run shared launchers in Windows PowerShell and cmd.exe (#…](https://github.com/DietrichGebert/ponytail/commit/1cd09b4a693d021a65b93ecfd9d931a1214cd6ce) | helmipradita |

[See all commits ↗](https://github.com/DietrichGebert/ponytail/commits)

## ⬇️ Get it

```bash
git clone https://github.com/DietrichGebert/ponytail.git
```
