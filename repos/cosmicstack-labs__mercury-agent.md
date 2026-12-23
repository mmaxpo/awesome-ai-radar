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
| ⭐ **Stars** | 4.3k |
| 🍴 **Forks** | 451 |
| 🐞 **Open issues + PRs** | [31](https://github.com/cosmicstack-labs/mercury-agent/issues) |
| 💻 **Languages** | TypeScript 68% · Kotlin 11% · Swift 10% · Rust 4% · MDX 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `ai-assistant` `llm` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2026-04-20 |
| 📦 **Latest release** | [captcha-v0.1.0](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/captcha-v0.1.0) — 2026-11-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 92.0 MB |
| 🌐 **Website** | https://mercuryagent.sh/ |

## 📦 Recent releases

### [captcha-v0.1.0](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/captcha-v0.1.0) — CAPTCHA Solver 0.1.0
<sub>2026-11-22 · 1mo ago</sub>

> New plugin. Install with `/plugins install captcha`, or **Plugins → CAPTCHA Solver → Install** in Mercury Desktop. Needs Mercury 1.5.5 or newer.
> - **Cheapest first.** Your own vision models read simple image CAPTCHAs for free; two must agree before an answer is used.
> - **A solving service with your key** handles reCAPTCHA v2/v3 (Enterprise too), Cloudflare Turnstile, GeeTest and FunCaptcha: 2Captcha by default, or CapSolver, Anti-Captcha or CapMonster. Solved tokens come with a script that puts them into the page. A daily limit caps paid solves.
> - **You, as the last resort.** If nothing else can, the CAPTCHA goes to your chats, Mercury Desktop and your phones, and the plugin waits for your answer (up to 4 minutes).
> - Also `captcha__detect` (finds CAPTCHAs on a page) and `captcha__balance`.

### [v1.5.5](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.5) — Mercury v1.5.5
<sub>2026-11-22 · 1mo ago</sub>

> **☿ Mercury Agent v1.5.5**
> Devices sign in with a device token, Mercury asks you for what only you can do, and bots use fewer tokens.
> **Devices sign in with a device token**
> - **Password sign-in from other devices is now off by default.** To connect a phone, Mercury Desktop or a browser on another computer, make a token on the computer Mercury runs on: `/server token <name>` (or `mercury devices add <name>`), and paste it in. Devices already signed in keep working. Turn password sign-in back on with `/server password on`.
> - **`/server` is easier:** add allowed addresses by typing them, copying a token closes the token screen, and in Mercury Desktop `/server` opens its own Remote access window.
> **Mercury asks you for what only you can do**
> …

### [v1.5.4](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.4) — Mercury v1.5.4
<sub>2026-11-17 · 1mo ago</sub>

> **☿ Mercury Agent v1.5.4**
> Set up voice from your phone, and fewer approval prompts.
> **Voice from any device**
> - **Set voice keys from your phone**, with or without Optimus: OpenAI, Gemini, ElevenLabs, Deepgram and more. Mercury checks each key before saving it. A key is never shown back to a device, only its last four characters.
> - **One place for keys.** A key saved from the phone, Mercury Desktop or Optimus is the same key everywhere.
> **Fewer prompts**
> …

### [v1.5.3](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.3) — Mercury v1.5.3
<sub>2026-11-17 · 1mo ago</sub>

> **☿ Mercury Agent v1.5.3**
> Ready for Mercury on your phone, Google Workspace in one command, and bots that can't be steered by what they read.
> **Mercury on your phone**
> The native iPhone and Android apps connect to this release. They aren't in the app stores yet.
> - **Real-time voice calls.** The phone gets a short-lived token from your Mercury and runs Mercury's own voice engine, so a call answers in about two seconds. Your API keys never leave your computer.
> - **Calls hear you, not the room.** Background talk and noise don't count as you speaking.
> …

### [optimus-v0.5.2](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/optimus-v0.5.2) — Optimus 0.5.2
<sub>2026-11-14 · 1mo ago</sub>

> Plugin-only update. Install or update with `/plugins update optimus`, or **Plugins → Optimus → Update** in Mercury Desktop. Works with Mercury 1.3.9 and newer; screenshot sizing per model needs Mercury 1.5.2.
> - **Screenshots sized for the model in use.** Optimus resizes each capture to what the model reads best: Claude and OpenAI 1024×640, Gemini 768×480, open vision models 896×560. Click coordinates stay exact.
> - **No screenshot for models that can't see images.** Optimus says which window is in front instead of sending a picture the model can't read.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/3b137e3d108d49ef9c8cc5fe988188f48b58522a) | mercuryagent |
| 2026-12-22 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/c440aa04d3f71680ece76082ec9f22fc8f5f9c5e) | mercuryagent |
| 2026-12-22 | [test: type the Signal and fetch_url test internals instead of any](https://github.com/cosmicstack-labs/mercury-agent/commit/0f79bec21e1515a59060ad37c447c13399faf3e9) | hotheadhacker |
| 2026-12-22 | [Merge pull request #359: feat(signal): forward signal-cli image and d…](https://github.com/cosmicstack-labs/mercury-agent/commit/3a6ff172232d2cf7cf9db00491927d5f4886e524) | hotheadhacker |
| 2026-12-22 | [Merge pull request #340: fix(web): list every model an OpenAI-compati…](https://github.com/cosmicstack-labs/mercury-agent/commit/1ccf04bcde9bb16ca1b045e1d0ce768a44f05772) | hotheadhacker |
| 2026-12-22 | [Merge pull request #356: fix(bots): deliver artifacts without blockin…](https://github.com/cosmicstack-labs/mercury-agent/commit/b3fa1960f8f1f535b899cd8f8c85e58e18e0faf6) | hotheadhacker |
| 2026-12-22 | [Merge pull request #355: fix(skills): discover shared skills whose fo…](https://github.com/cosmicstack-labs/mercury-agent/commit/033f372fba343a010b229938e63fa4b49e62f921) | hotheadhacker |
| 2026-12-22 | [Merge pull request #334: chore(ci): enable Dependabot with grouped up…](https://github.com/cosmicstack-labs/mercury-agent/commit/2ef75ed0f3d903799ef3af97ff2727a0f4984074) | hotheadhacker |
| 2026-12-22 | [Merge pull request #343: fix(spotify): replay a request after a rejec…](https://github.com/cosmicstack-labs/mercury-agent/commit/7d02209708be78a1e181b2f3ed0ab27492a63270) | hotheadhacker |
| 2026-12-22 | [Merge pull request #358: fix(signal): resolve group-scoped pendingRep…](https://github.com/cosmicstack-labs/mercury-agent/commit/3a1f4d352846cf4ec99abed0d423730c546afd5f) | hotheadhacker |

[See all commits ↗](https://github.com/cosmicstack-labs/mercury-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cosmicstack-labs/mercury-agent.git
```
