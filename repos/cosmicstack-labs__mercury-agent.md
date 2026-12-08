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
| 🐞 **Open issues + PRs** | [28](https://github.com/cosmicstack-labs/mercury-agent/issues) |
| 💻 **Languages** | TypeScript 68% · Kotlin 11% · Swift 10% · Rust 4% · MDX 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `ai-assistant` `llm` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2026-04-20 |
| 📦 **Latest release** | [captcha-v0.1.0](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/captcha-v0.1.0) — 2026-11-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 82.4 MB |
| 🌐 **Website** | https://mercuryagent.sh/ |

## 📦 Recent releases

### [captcha-v0.1.0](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/captcha-v0.1.0) — CAPTCHA Solver 0.1.0
<sub>2026-11-22 · 16d ago</sub>

> New plugin. Install with `/plugins install captcha`, or **Plugins → CAPTCHA Solver → Install** in Mercury Desktop. Needs Mercury 1.5.5 or newer.
> - **Cheapest first.** Your own vision models read simple image CAPTCHAs for free; two must agree before an answer is used.
> - **A solving service with your key** handles reCAPTCHA v2/v3 (Enterprise too), Cloudflare Turnstile, GeeTest and FunCaptcha: 2Captcha by default, or CapSolver, Anti-Captcha or CapMonster. Solved tokens come with a script that puts them into the page. A daily limit caps paid solves.
> - **You, as the last resort.** If nothing else can, the CAPTCHA goes to your chats, Mercury Desktop and your phones, and the plugin waits for your answer (up to 4 minutes).
> - Also `captcha__detect` (finds CAPTCHAs on a page) and `captcha__balance`.

### [v1.5.5](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.5) — Mercury v1.5.5
<sub>2026-11-22 · 16d ago</sub>

> **☿ Mercury Agent v1.5.5**
> Devices sign in with a device token, Mercury asks you for what only you can do, and bots use fewer tokens.
> **Devices sign in with a device token**
> - **Password sign-in from other devices is now off by default.** To connect a phone, Mercury Desktop or a browser on another computer, make a token on the computer Mercury runs on: `/server token <name>` (or `mercury devices add <name>`), and paste it in. Devices already signed in keep working. Turn password sign-in back on with `/server password on`.
> - **`/server` is easier:** add allowed addresses by typing them, copying a token closes the token screen, and in Mercury Desktop `/server` opens its own Remote access window.
> **Mercury asks you for what only you can do**
> …

### [v1.5.4](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.4) — Mercury v1.5.4
<sub>2026-11-17 · 21d ago</sub>

> **☿ Mercury Agent v1.5.4**
> Set up voice from your phone, and fewer approval prompts.
> **Voice from any device**
> - **Set voice keys from your phone**, with or without Optimus: OpenAI, Gemini, ElevenLabs, Deepgram and more. Mercury checks each key before saving it. A key is never shown back to a device, only its last four characters.
> - **One place for keys.** A key saved from the phone, Mercury Desktop or Optimus is the same key everywhere.
> **Fewer prompts**
> …

### [v1.5.3](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.3) — Mercury v1.5.3
<sub>2026-11-17 · 21d ago</sub>

> **☿ Mercury Agent v1.5.3**
> Ready for Mercury on your phone, Google Workspace in one command, and bots that can't be steered by what they read.
> **Mercury on your phone**
> The native iPhone and Android apps connect to this release. They aren't in the app stores yet.
> - **Real-time voice calls.** The phone gets a short-lived token from your Mercury and runs Mercury's own voice engine, so a call answers in about two seconds. Your API keys never leave your computer.
> - **Calls hear you, not the room.** Background talk and noise don't count as you speaking.
> …

### [optimus-v0.5.2](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/optimus-v0.5.2) — Optimus 0.5.2
<sub>2026-11-14 · 24d ago</sub>

> Plugin-only update. Install or update with `/plugins update optimus`, or **Plugins → Optimus → Update** in Mercury Desktop. Works with Mercury 1.3.9 and newer; screenshot sizing per model needs Mercury 1.5.2.
> - **Screenshots sized for the model in use.** Optimus resizes each capture to what the model reads best: Claude and OpenAI 1024×640, Gemini 768×480, open vision models 896×560. Click coordinates stay exact.
> - **No screenshot for models that can't see images.** Optimus says which window is in front instead of sending a picture the model can't read.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [docs(site): publish the Mercury vs Hermes Agent fleet benchmark](https://github.com/cosmicstack-labs/mercury-agent/commit/9121fc2c279fd6fcd33a8defa88f69814ed6bad2) | hotheadhacker |
| 2026-12-08 | [blog: publish 8 agents on a 4 GiB server: Mercury vs Hermes Agent](https://github.com/cosmicstack-labs/mercury-agent/commit/cfcf821ba5b2e12bed61a14f7b06e79e630fdd94) | hotheadhacker |
| 2026-12-08 | [blog: add the Mercury Agent author (github.com/mercuryagent); the fle…](https://github.com/cosmicstack-labs/mercury-agent/commit/3f1693353592779703684905517876f8ac7a46ac) | hotheadhacker |
| 2026-12-08 | [blog(fleet): approvals off on both agents, binary units throughout, m…](https://github.com/cosmicstack-labs/mercury-agent/commit/95376e0b6879182880e43013c305cb6e7c20907f) | hotheadhacker |
| 2026-12-08 | [blog: 8 agents on a 4 GB server: Mercury vs Hermes Agent (draft)](https://github.com/cosmicstack-labs/mercury-agent/commit/600339793ab4b258d4e5333fd6a781b5a117c7ed) | hotheadhacker |
| 2026-12-08 | [ci: register PSGallery when the runner image lacks it](https://github.com/cosmicstack-labs/mercury-agent/commit/5a2a8355d49e3ad297a41f44df9bcae93a5276af) | hotheadhacker |
| 2026-12-08 | [fix(permissions): Allow All covers every drive on Windows](https://github.com/cosmicstack-labs/mercury-agent/commit/40b069488101488c7dae4a9bfcd8dcb3c86d16be) | hotheadhacker |
| 2026-12-08 | [fix(memory): a meaning match must stand out for the question, measure…](https://github.com/cosmicstack-labs/mercury-agent/commit/4bf14255a86ef65d1c5e412b1a4ae28766b4db93) | hotheadhacker |
| 2026-12-08 | [docs(site): publish recall by meaning in the Second Brain docs](https://github.com/cosmicstack-labs/mercury-agent/commit/0dcd838c05f1731b78fd4f32fd541f1755027bf3) | hotheadhacker |
| 2026-12-08 | [fix(ci): lint back to its baseline; the Undo privacy test skips Windows](https://github.com/cosmicstack-labs/mercury-agent/commit/4d2c10651dae257117f32f6a0fb1dd03a81322ba) | hotheadhacker |

[See all commits ↗](https://github.com/cosmicstack-labs/mercury-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cosmicstack-labs/mercury-agent.git
```
