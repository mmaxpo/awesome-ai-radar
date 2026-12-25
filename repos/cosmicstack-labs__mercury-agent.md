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
| 🍴 **Forks** | 453 |
| 🐞 **Open issues + PRs** | [40](https://github.com/cosmicstack-labs/mercury-agent/issues) |
| 💻 **Languages** | TypeScript 68% · Kotlin 11% · Swift 10% · Rust 4% · MDX 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `ai-assistant` `llm` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2026-04-20 |
| 📦 **Latest release** | [v1.5.7](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.7) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 99.0 MB |
| 🌐 **Website** | https://mercuryagent.sh/ |

## 📦 Recent releases

### [v1.5.7](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.7) — Mercury v1.5.7
<sub>2026-12-24 · yesterday</sub>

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
| 2026-12-25 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/dc817e466837fb9e4e86b56e350ff340a6957a4c) | mercuryagent |
| 2026-12-24 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/a68e4de71f535f095887ccb76753e5d8feb2876e) | mercuryagent |
| 2026-12-24 | [release: v1.5.7 on mercuryagent.sh (downloads, updates, docs)](https://github.com/cosmicstack-labs/mercury-agent/commit/b28dd48642742e21ffd9f87d5a6d7e2ea7b872f9) | mercuryagent |
| 2026-12-24 | [Merge pull request #390 from cosmicstack-labs/release/sign-check-arm64](https://github.com/cosmicstack-labs/mercury-agent/commit/1c583868048e1c200630c69be36fca48139d56cd) | hotheadhacker |
| 2026-12-24 | [ci(release): check the signature only on the Apple Silicon binary](https://github.com/cosmicstack-labs/mercury-agent/commit/6898f5d1885dcc99e9b842da8c0a2fd66d17e71d) | hotheadhacker |
| 2026-12-24 | [Merge pull request #389 from cosmicstack-labs/release/intel-macs](https://github.com/cosmicstack-labs/mercury-agent/commit/9242c58a757b1eb7f5211975e3ffdfbb49b97c39) | hotheadhacker |
| 2026-12-24 | [ci(release): build on Intel Macs; Apple Silicon runners were unavailable](https://github.com/cosmicstack-labs/mercury-agent/commit/3036415e9b1a5e455b4e2b8d047b34ed470f491b) | hotheadhacker |
| 2026-12-24 | [Merge pull request #386: release: one 1.5.7 entry for everything sinc…](https://github.com/cosmicstack-labs/mercury-agent/commit/b3b812c75cc60b970da56b84327115d0aac59457) | hotheadhacker |
| 2026-12-24 | [release: one 1.5.7 entry for everything since 1.5.5](https://github.com/cosmicstack-labs/mercury-agent/commit/2951d926e27626a4a7e2a0e99324e540b4341db8) | hotheadhacker |
| 2026-12-24 | [Merge pull request #385: release: 1.5.7 notes cover everything since …](https://github.com/cosmicstack-labs/mercury-agent/commit/d1efddf3d68aaec5e4ae8854bd709abe807a4dad) | hotheadhacker |

[See all commits ↗](https://github.com/cosmicstack-labs/mercury-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cosmicstack-labs/mercury-agent.git
```
