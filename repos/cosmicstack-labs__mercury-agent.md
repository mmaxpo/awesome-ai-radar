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
| ⭐ **Stars** | 4.4k |
| 🍴 **Forks** | 458 |
| 🐞 **Open issues + PRs** | [42](https://github.com/cosmicstack-labs/mercury-agent/issues) |
| 💻 **Languages** | TypeScript 68% · Kotlin 11% · Swift 10% · Rust 4% · MDX 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `ai-assistant` `llm` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2026-04-20 |
| 📦 **Latest release** | [v1.5.7](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.7) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 109.6 MB |
| 🌐 **Website** | https://mercuryagent.sh/ |

## 📦 Recent releases

### [v1.5.7](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.7) — Mercury v1.5.7
<sub>2026-12-24 · 5d ago</sub>

> **☿ Mercury Agent v1.5.7**
> Undo any task in one step, Auto mode that stops interrupting, memory that recalls by meaning, and Windows that works like macOS.
> **Before you update: no more passwords**
> - **Mercury has no password any more.** Connect phones and Mercury Desktop on another computer with a QR code (`/server pair`, or "Pair a phone" in Desktop's Settings) or a device token (`/server token <name>`). Open the dashboard on this computer with `mercury web`.
> - **Older phone and Desktop builds that only sign in with a password can't connect** until they're updated or given a device token. Browser sessions keep working until they expire (7 days).
> **Undo**
> …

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [Merge pull request #401 from cosmicstack-labs/fix/release-bar](https://github.com/cosmicstack-labs/mercury-agent/commit/6f6d1dbb819248b6e661287421bf1aa6ae4cb487) | hotheadhacker |
| 2026-12-29 | [site: the top bar is for the latest release; the arena stays in the h…](https://github.com/cosmicstack-labs/mercury-agent/commit/1a313e3f1fe5d9079d442ef1b53a4db33c87d8f6) | hotheadhacker |
| 2026-12-29 | [Merge pull request #400 from cosmicstack-labs/feat/arena-vote](https://github.com/cosmicstack-labs/mercury-agent/commit/cadaea34b22f2628f20f0a20f64cef725ac8a286) | hotheadhacker |
| 2026-12-29 | [fix: 'OpenAI Compatible' in mercury doctor; fallback docs match the c…](https://github.com/cosmicstack-labs/mercury-agent/commit/f672ca93aa87a9571e0a9642b8ac219ebfb63e00) | hotheadhacker |
| 2026-12-29 | [site: temporary Harness Arena campaign (README, announcement bar, hom…](https://github.com/cosmicstack-labs/mercury-agent/commit/200bf9af4549b9dc85a3b00644a5d96674f10bde) | hotheadhacker |
| 2026-12-29 | [blog: MCP servers, Ollama, supported models, Mercury Weekly #6; 1.5.7…](https://github.com/cosmicstack-labs/mercury-agent/commit/88ffd585c0cc69390d320a7ec64832dfa3f98dd5) | tashiriskhan |
| 2026-12-29 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/863e7238c7b972fd3c5441faf4fc1c2c0951966b) | mercuryagent |
| 2026-12-28 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/80e0a677bb2dacb77ef6db41ecb7554a2c0dc10e) | mercuryagent |
| 2026-12-28 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/f063e39d634f93123dd7b862fd417043df93c84f) | mercuryagent |
| 2026-12-27 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/63d4b6bc8f9d479717e3b668844dcc5e6098d268) | mercuryagent |

[See all commits ↗](https://github.com/cosmicstack-labs/mercury-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cosmicstack-labs/mercury-agent.git
```
