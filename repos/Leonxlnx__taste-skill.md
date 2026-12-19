# Leonxlnx/taste-skill

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/Leonxlnx/taste-skill)

> Agent skills that give coding agents taste: art direction, reference images and a browser check instead of generic AI pages

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🪄 Agent skills & guidance |
| **Project** | — |
| **Why it's worth a look** | Skill that gives AI better design taste |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 131.2k |
| 🍴 **Forks** | 8.9k |
| 🐞 **Open issues + PRs** | [32](https://github.com/Leonxlnx/taste-skill/issues) |
| 💻 **Languages** | JavaScript 55% · HTML 37% · CSS 8% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `claude-code` `codex` `frontend` `agent-skills` `ai-agents` `anti-slop` `cursor` `design-system` `landing-page` `ui-design` `web-design` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2026-02-19 |
| 📦 **Latest release** | [v2.6.0](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.6.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 191.4 MB |
| 🌐 **Website** | https://tasteskill.dev |

## 📦 Recent releases

### [v2.6.0](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.6.0) — tasteskill v2.6
<sub>2026-12-17 · yesterday</sub>

> Taste Skill 2.6 helps your coding agent turn a brief into a working website, portfolio or dashboard. It uses the project’s own stack and checks the result in a browser.
> **[Try the two demos](https://github.com/Leonxlnx/taste-skill/releases/download/v2.6.0/taste-demos-2.6.0.zip)** · Unzip and open either HTML file. Line up two printing inks in Ink Club or turn the wheels on the Orbit desk calendar. Both examples work offline.
> **What changed**
> - **Design direction.** Start with your own photos, type, work or data. The agent narrows the options to layouts that fit your brief, then draws a direction. Compare an earlier browser report to catch repeated openings.
> - **Page structure.** Put the offer and next step together. Full websites, landing pages and portfolios get at least eight distinct sections unless you ask for less. Dashboards start with the task you need to complete.
> - **Writing.** The guide covers headings, navigation, buttons, forms and error messages. It comes with the design skill and works on its own as Taste Copywriting.
> …

### [v2.5.1](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.5.1) — tasteskill v2.5.1
<sub>2026-11-07 · 1mo ago</sub>

> What a 44-site test of 2.5.0 showed, fixed: builds now iterate until the checker is clean, every page moves, products without photographs are shown in photographs, palettes fit the trade, the copy gets a voice of its own, and nothing lies on anything else on a phone. The install name did not change.
> - **A finish gate:** `scripts/gate.mjs` runs the checker, the layout check and a copy lint, and a build is not done until its last line reads `GATE: PASS` (three rounds, five waivers with reasons at most). In Claude Code it runs as a Stop hook from the skill itself. It never traps an agent: a question to the user costs no round, and `gate.mjs --done` ends a build at the user's word.
> - **Motion on every page:** every hero enters once on load, and every page carries one or two scroll moments. Cafes, shops and services get photo- and type-led ones (new `photo-chapters`, a film look for `picture-develops`); shader effects stay on tech pages.
> - **Photographs over renders:** a product without the client's pictures is shown in licensed stand-in photographs (`photos.mjs search`: Wikimedia Commons, CC0, CC BY, CC BY-SA and public domain only). A 3D render only when the brief asks for one.
> - **Palettes by trade:** `start.mjs deal --trade cafe` deals palettes made for that trade, so two cafes no longer start alike. Eight new place palettes.
> - **A copy layer:** a fact sheet, a voice card, one register and the moves for each part of the page, plus `copy-lint.mjs`, which counts the tells of model-written copy. The gate runs it.
> …

### [v2.5.0](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.5.0) — tasteskill v2.5
<sub>2026-11-04 · 1mo ago</sub>

> A complete rebuild of `design-taste-frontend` around professional company websites at the figma.com and x.ai bar. The install name did not change.
> - **One page system:** every build starts from the same starter. The hero fills the first screen, one section per screen, equal left and right edges.
> - **Effects only where they fit:** shader grounds, scroll moments and big scenes only on software, tech and gaming pages. Cafes, shops, hotels and services get real photographs and no effects.
> - **Real product UI:** 19 HTML UI fragments (chat, diff review, terminal, pipeline board, voice and more), and a software page shows its product in one app window.
> - **Real photographs and icons:** vetted Unsplash and Wikimedia Commons frames by trade, no captions, one footer credit line; real brand icons, never drawn.
> - **No two pages alike:** the hero layout, palette, type pairing and ground are dealt at random.
> …

### [v2.1.5](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.1.5) — tasteskill v2.1.5
<sub>2026-10-24 · 1mo ago</sub>

> Fixes from the community. Thanks to everyone who reported and sent them.
> - **Safe text in charts and split headings** (#160, #169, thanks @jcastilla89 and @Pablolakotek): `charts.js` and the `Stage.split` fallback escape the text they insert, so a label or heading from user data can no longer inject markup.
> - **No lost screenshots when two widths share a class** (#162, #165, thanks @nosawavey-spec and @ketpatil77).
> - **Keyboard and accessible names** (#170, thanks @MrBinnacle): every control works from the keyboard and has an accessible name.
> - **The italic faces load** (#161, fix from #166, thanks @nosawavey-spec and @ketpatil77): Boska, Erode and Sentient request their italic weight.
> - **`edge-text` no longer fails ellipsised lines** (#156, thanks @shoctroper).
> …

### [v2.1.4](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.1.4) — tasteskill v2.1.4
<sub>2026-10-20 · 1mo ago</sub>

> This release makes the inspector's browser profiles safe when several runs go at once ([#157](https://github.com/Leonxlnx/taste-skill/issues/157), [#158](https://github.com/Leonxlnx/taste-skill/pull/158), [#159](https://github.com/Leonxlnx/taste-skill/pull/159)). The rules of `design-taste-frontend` are unchanged; only `scripts/lib/cdp.mjs` changed.
> - **Fix: one inspector run could delete the browser profile of another run that was still going.** Chrome keeps no `lockfile` on macOS and Linux, so the sweep added in 2.1.0 judged a profile unused by its age alone. A second run started during a long one could then pull that run's profile away. Thanks to @t4sh for the report and the fix.
> - **Leftover profiles are cleaned up again, safely.** Every profile now carries `taste-skill-owner.json` with the machine and the process IDs of the run and its Chrome. A later run removes a profile left by a killed run only when that file names this machine and neither process is alive. A profile without the file is never touched.
> Profiles left by earlier versions are not removed automatically. To clear them, delete the `ad-chrome-*` folders in your temp folder (or in `TASTE_SKILL_TMP`).
> Update:
> ```bash
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [Refresh the 2.6 showcase and harden the full kit (#267)](https://github.com/Leonxlnx/taste-skill/commit/bada7b70eb0c0f0d59ebfeac5c3022d54646b0eb) | Leonxlnx |
| 2026-12-17 | [Show the launch sites at desktop and phone widths in all five READMEs](https://github.com/Leonxlnx/taste-skill/commit/afcbaa76bd66271372cd6883996dd0157ed86d7d) | Leonxlnx |
| 2026-12-17 | [Keep shared shader parsing in the library, outside CLI discovery](https://github.com/Leonxlnx/taste-skill/commit/8c8be5a24a8a75e803079bdc9424bafc6dd89e0b) | Leonxlnx |
| 2026-12-17 | [Give CI read-only access and route reports to the private security form](https://github.com/Leonxlnx/taste-skill/commit/572f77d22f4e25cf10fcda700847137bb2fe0dc5) | Leonxlnx |
| 2026-12-17 | [Add issue forms and contributor guidance (#230)](https://github.com/Leonxlnx/taste-skill/commit/381ddb76c302bf7f16d24b63817b989fc629f20f) | Leonxlnx |
| 2026-12-17 | [Harden full-kit rendering and pass browser values separately (#254)](https://github.com/Leonxlnx/taste-skill/commit/e557b3788871fac6e369a490f6aa6d1f255f31a2) | Leonxlnx |
| 2026-12-17 | [Check Arabic copy and per-hit exceptions (#214)](https://github.com/Leonxlnx/taste-skill/commit/c4c01466fe5571c1d3febe31f7a757c599fdad29) | Leonxlnx |
| 2026-12-17 | [Keep uninstall coverage for unrelated skill names (#247)](https://github.com/Leonxlnx/taste-skill/commit/7f92589ee2b49ae44e0a5590057e82c3e27cc6bd) | Leonxlnx |
| 2026-12-17 | [Merge upstream main and retain the Arabic phrase rule for review](https://github.com/Leonxlnx/taste-skill/commit/c3f84f6b2cc7a465ca5474276e4499898d1cf581) | mlubbad |
| 2026-12-17 | [Merge main and adapt the gallery and script checks to 2.6.0](https://github.com/Leonxlnx/taste-skill/commit/71baed1b60449973371fc25c744b66a9f892969e) | vibecodooor |

[See all commits ↗](https://github.com/Leonxlnx/taste-skill/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Leonxlnx/taste-skill.git
```
