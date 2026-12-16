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
| ⭐ **Stars** | 214.5k |
| 🍴 **Forks** | 12.7k |
| 🐞 **Open issues + PRs** | [403](https://github.com/DietrichGebert/ponytail/issues) |
| 💻 **Languages** | JavaScript 65% · TypeScript 20% · Python 15% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agent-skills` `ai-agents` `claude` `claude-code` `claude-code-plugin` `cursor-rules` `developer-tools` `llm` `prompt-engineering` `yagni` |
| 🕒 **Last activity** | 2026-12-14 (yesterday) |
| 📅 **Created** | 2026-06-12 |
| 📦 **Latest release** | [v5.4.0](https://github.com/DietrichGebert/ponytail/releases/tag/v5.4.0) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 14.0 MB |
| 🌐 **Website** | https://ponytail.dev |

## 📦 Recent releases

### [v5.4.0](https://github.com/DietrichGebert/ponytail/releases/tag/v5.4.0)
<sub>2026-12-12 · 4d ago</sub>

> 5.4.0 brings a new skill, `/ponytail-task-to-pr`. Give it a task (a ticket, an issue or plain text) and it builds the change in its own branch, opens a PR, then runs review rounds with a fresh ponytail-review agent until nothing is left. The rest is fixes: the band now counts forked sessions, worktree copies, older transcripts and subagent time correctly, hooks run in Windows PowerShell and cmd.exe, and your settings survive a broken or interrupted config save.
> **What's Changed**
> * docs: add PhotoReunion to Already built with Ponytail by @DietrichGebert in https://github.com/DietrichGebert/ponytail/pull/1313
> * docs: add Braids to Already built with Ponytail by @DietrichGebert in https://github.com/DietrichGebert/ponytail/pull/1537
> * fix(band): keep readable subagent usage during partial imports by @Afloat16 in https://github.com/DietrichGebert/ponytail/pull/1461
> * fix(hooks): decode stdin across UTF-8 chunk boundaries by @Afloat16 in https://github.com/DietrichGebert/ponytail/pull/1495
> …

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
<sub>2026-10-16 · 2mo ago</sub>

> Ponytail 5.3.2 brings your old sessions to the board. `/ponytail band import` reads your past Claude Code sessions once and adds them with their cost, agent time and tokens, so you can compare them with today's. The board also shows which model each session used.
> **What's Changed**
> * feat(band): past sessions and the model on the board by @DietrichGebert in https://github.com/DietrichGebert/ponytail/pull/1152
> * chore: release v5.3.2 by @DietrichGebert in https://github.com/DietrichGebert/ponytail/pull/1153
> **Full Changelog**: https://github.com/DietrichGebert/ponytail/compare/v5.3.1...v5.3.2

### [v5.3.1](https://github.com/DietrichGebert/ponytail/releases/tag/v5.3.1)
<sub>2026-10-16 · 2mo ago</sub>

> Ponytail 5.3.1 fixes the band from 5.3. Other mods above the Claude Code prompt now show below the band instead of disappearing, and on Windows the band finds its files without `HOME` and writes the task ledger and board without `mkdir`. Thanks to @AllDmeat and @mohofo7 for the fixes, and to @tomkor and @1410822048 for the reports.
> **What's Changed**
> * fix(band): stack other mods' bands below ours instead of replacing them by @AllDmeat in https://github.com/DietrichGebert/ponytail/pull/1146
> * fix(band): fall back to USERPROFILE when HOME is unset by @mohofo7 in https://github.com/DietrichGebert/ponytail/pull/1144
> * fix(band): write the ledger and board without mkdir by @mohofo7 in https://github.com/DietrichGebert/ponytail/pull/1145
> * chore: release v5.3.1 by @DietrichGebert in https://github.com/DietrichGebert/ponytail/pull/1147
> …

### [v5.3.0](https://github.com/DietrichGebert/ponytail/releases/tag/v5.3.0)
<sub>2026-10-16 · 2mo ago</sub>

> Ponytail 5.3 puts a band above the Claude Code prompt: what the current task costs, its tokens and agent time, how much existing code it reused, and whether the tests still pass. One click opens the board, a local page with every task across your projects and a card to share. Everything stays on your machine by default, `/ponytail band` hides it, and it needs Claude Code 2.1.290 or later.
> ![The ponytail band in Claude Code](https://raw.githubusercontent.com/DietrichGebert/ponytail/v5.3.0/assets/band/band.png)
> **What's Changed**
> * fix(qoder): keep the ruleset on the /ponytail default turn by @htjworld in https://github.com/DietrichGebert/ponytail/pull/1115
> * fix(hermes): send the off notice after /ponytail off (#1121) by @szsunyuan in https://github.com/DietrichGebert/ponytail/pull/1122
> * fix(skills): remove misleading one-shot revert instructions by @kaya0s in https://github.com/DietrichGebert/ponytail/pull/1125
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [Show recorded subagent usage when older chat totals disagree (#1663)](https://github.com/DietrichGebert/ponytail/commit/c01848810e995f356b91dfcf5d1d24fa8c5dda67) | DietrichGebert |
| 2026-12-13 | [Group board activity by chat and show related runs in the sidebar (#1…](https://github.com/DietrichGebert/ponytail/commit/5cc61361772831d090f2f4c37129580d3be692ff) | DietrichGebert |
| 2026-12-12 | [docs: task-to-pr diagram as a README card, same width and colors as t…](https://github.com/DietrichGebert/ponytail/commit/542ac6b59d2a178360218b27d3a4cd438fcea19e) | DietrichGebert |
| 2026-12-12 | [docs: task-to-pr section with the flow diagram in the README and its …](https://github.com/DietrichGebert/ponytail/commit/d8e53ca786223414e318c1ee57ee2706a6c3a39f) | DietrichGebert |
| 2026-12-12 | [chore: release v5.4.0 (#1637)](https://github.com/DietrichGebert/ponytail/commit/4b36f09c2754e7663f93afe1ee8b79b684e59356) | DietrichGebert |
| 2026-12-11 | [feat(skills): add /ponytail-task-to-pr, a task in, a reviewed PR out …](https://github.com/DietrichGebert/ponytail/commit/ebd1742556064e4e87d94a8060ab19626d48bef8) | DietrichGebert |
| 2026-12-11 | [fix(skills): check the values next to every limit in review (#1634)](https://github.com/DietrichGebert/ponytail/commit/c11c373e058aedea849669b2c5805535ffad368c) | DietrichGebert |
| 2026-12-11 | [fix(band): bring a session's row over when its project changes (#1616)](https://github.com/DietrichGebert/ponytail/commit/14f133a35df6c6e629faaec19135c0aa79d05665) | calixtemaraquin |
| 2026-12-11 | [fix(band): count subagent work in agent time (#1595)](https://github.com/DietrichGebert/ponytail/commit/5f482c56cfd51654a38164ab3222ded0b1d2bffa) | zhangkom |
| 2026-12-10 | [fix(band): count a forked session's copied replies once (#1597)](https://github.com/DietrichGebert/ponytail/commit/c0e8ebd941cbf4f7ccfa01895a1f494ad0c0098c) | markjoin123 |

[See all commits ↗](https://github.com/DietrichGebert/ponytail/commits)

## ⬇️ Get it

```bash
git clone https://github.com/DietrichGebert/ponytail.git
```
