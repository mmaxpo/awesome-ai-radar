# cosmicstack-labs/mercury-agent

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/cosmicstack-labs/mercury-agent)

> Soul-driven AI agent with permission-hardened tools, token budgets, and multi-channel access. Runs 24/7 from CLI, Telegram or More.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Always-on AI agent you message via WhatsApp, Telegram or Slack |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 4.1k |
| 🍴 **Forks** | 428 |
| 🐞 **Open issues + PRs** | [27](https://github.com/cosmicstack-labs/mercury-agent/issues) |
| 💻 **Languages** | TypeScript 68% · Kotlin 11% · Swift 10% · Rust 4% · MDX 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `ai-assistant` `llm` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2026-04-20 |
| 📦 **Latest release** | [captcha-v0.1.0](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/captcha-v0.1.0) — 2026-11-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 75.5 MB |
| 🌐 **Website** | https://mercuryagent.sh/ |

## 📦 Recent releases

### [captcha-v0.1.0](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/captcha-v0.1.0) — CAPTCHA Solver 0.1.0
<sub>2026-11-22 · 12d ago</sub>

> New plugin. Install with `/plugins install captcha`, or **Plugins → CAPTCHA Solver → Install** in Mercury Desktop. Needs Mercury 1.5.5 or newer.
> - **Cheapest first.** Your own vision models read simple image CAPTCHAs for free; two must agree before an answer is used.
> - **A solving service with your key** handles reCAPTCHA v2/v3 (Enterprise too), Cloudflare Turnstile, GeeTest and FunCaptcha: 2Captcha by default, or CapSolver, Anti-Captcha or CapMonster. Solved tokens come with a script that puts them into the page. A daily limit caps paid solves.
> - **You, as the last resort.** If nothing else can, the CAPTCHA goes to your chats, Mercury Desktop and your phones, and the plugin waits for your answer (up to 4 minutes).
> - Also `captcha__detect` (finds CAPTCHAs on a page) and `captcha__balance`.

### [v1.5.5](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.5) — Mercury v1.5.5
<sub>2026-11-22 · 12d ago</sub>

> **☿ Mercury Agent v1.5.5**
> Devices sign in with a device token, Mercury asks you for what only you can do, and bots use fewer tokens.
> **Devices sign in with a device token**
> - **Password sign-in from other devices is now off by default.** To connect a phone, Mercury Desktop or a browser on another computer, make a token on the computer Mercury runs on: `/server token <name>` (or `mercury devices add <name>`), and paste it in. Devices already signed in keep working. Turn password sign-in back on with `/server password on`.
> - **`/server` is easier:** add allowed addresses by typing them, copying a token closes the token screen, and in Mercury Desktop `/server` opens its own Remote access window.
> **Mercury asks you for what only you can do**
> …

### [v1.5.4](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.4) — Mercury v1.5.4
<sub>2026-11-17 · 18d ago</sub>

> **☿ Mercury Agent v1.5.4**
> Set up voice from your phone, and fewer approval prompts.
> **Voice from any device**
> - **Set voice keys from your phone**, with or without Optimus: OpenAI, Gemini, ElevenLabs, Deepgram and more. Mercury checks each key before saving it. A key is never shown back to a device, only its last four characters.
> - **One place for keys.** A key saved from the phone, Mercury Desktop or Optimus is the same key everywhere.
> **Fewer prompts**
> …

### [v1.5.3](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.3) — Mercury v1.5.3
<sub>2026-11-17 · 18d ago</sub>

> **☿ Mercury Agent v1.5.3**
> Ready for Mercury on your phone, Google Workspace in one command, and bots that can't be steered by what they read.
> **Mercury on your phone**
> The native iPhone and Android apps connect to this release. They aren't in the app stores yet.
> - **Real-time voice calls.** The phone gets a short-lived token from your Mercury and runs Mercury's own voice engine, so a call answers in about two seconds. Your API keys never leave your computer.
> - **Calls hear you, not the room.** Background talk and noise don't count as you speaking.
> …

### [optimus-v0.5.2](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/optimus-v0.5.2) — Optimus 0.5.2
<sub>2026-11-14 · 21d ago</sub>

> Plugin-only update. Install or update with `/plugins update optimus`, or **Plugins → Optimus → Update** in Mercury Desktop. Works with Mercury 1.3.9 and newer; screenshot sizing per model needs Mercury 1.5.2.
> - **Screenshots sized for the model in use.** Optimus resizes each capture to what the model reads best: Claude and OpenAI 1024×640, Gemini 768×480, open vision models 896×560. Click coordinates stay exact.
> - **No screenshot for models that can't see images.** Optimus says which window is in front instead of sending a picture the model can't read.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/eda8cca21706057c4ed176675aced7605c6e97a9) | mercuryagent |
| 2026-12-04 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/b36fc19381f020531eb9c2347eacc923d55df98d) | mercuryagent |
| 2026-12-04 | [docs(site): publish the data deletion steps on the privacy page](https://github.com/cosmicstack-labs/mercury-agent/commit/22fc4672ab05dfa29800bdad4ac34439e1bac673) | hotheadhacker |
| 2026-12-04 | [docs(site): privacy policy spells out how to delete your data](https://github.com/cosmicstack-labs/mercury-agent/commit/9a3d61e3aa46adbbfe09963d25bed249a25bf73b) | hotheadhacker |
| 2026-12-04 | [docs(site): privacy policy for the Mercury phone and watch apps](https://github.com/cosmicstack-labs/mercury-agent/commit/19a82a3641896bfe20e2095a530f2919f0dc0f50) | hotheadhacker |
| 2026-12-04 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/3388a659d03f35d178dd282a7f6e54e6e5964ad5) | mercuryagent |
| 2026-12-03 | [Merge feat/watch-app: Undo on iOS/Android, Mercury on Apple Watch](https://github.com/cosmicstack-labs/mercury-agent/commit/81c05aefbe52223708aef0335b002407d8947bf8) | hotheadhacker |
| 2026-12-03 | [feat(watch): Mercury on the Apple Watch — Needs you, Status, Undo](https://github.com/cosmicstack-labs/mercury-agent/commit/7539f4ad891fe164827cab588bc0ed02a4275c37) | hotheadhacker |
| 2026-12-03 | [fix(undo): crash-safe, private and bounded by free disk space (ADR-054)](https://github.com/cosmicstack-labs/mercury-agent/commit/5f8324405f3870c26929cfca9df035381218a63a) | hotheadhacker |
| 2026-12-03 | [test(android): the undo_available event offers an undo](https://github.com/cosmicstack-labs/mercury-agent/commit/4bedbbe095a94f3a84ecc3b1b5d5a699a3f7334c) | hotheadhacker |

[See all commits ↗](https://github.com/cosmicstack-labs/mercury-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cosmicstack-labs/mercury-agent.git
```
