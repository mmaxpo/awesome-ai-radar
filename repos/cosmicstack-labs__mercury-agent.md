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
| 🐞 **Open issues + PRs** | [48](https://github.com/cosmicstack-labs/mercury-agent/issues) |
| 💻 **Languages** | TypeScript 68% · Kotlin 11% · Swift 10% · Rust 4% · MDX 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `ai-assistant` `llm` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2026-04-20 |
| 📦 **Latest release** | [captcha-v0.1.0](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/captcha-v0.1.0) — 2026-11-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 88.0 MB |
| 🌐 **Website** | https://mercuryagent.sh/ |

## 📦 Recent releases

### [captcha-v0.1.0](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/captcha-v0.1.0) — CAPTCHA Solver 0.1.0
<sub>2026-11-22 · 28d ago</sub>

> New plugin. Install with `/plugins install captcha`, or **Plugins → CAPTCHA Solver → Install** in Mercury Desktop. Needs Mercury 1.5.5 or newer.
> - **Cheapest first.** Your own vision models read simple image CAPTCHAs for free; two must agree before an answer is used.
> - **A solving service with your key** handles reCAPTCHA v2/v3 (Enterprise too), Cloudflare Turnstile, GeeTest and FunCaptcha: 2Captcha by default, or CapSolver, Anti-Captcha or CapMonster. Solved tokens come with a script that puts them into the page. A daily limit caps paid solves.
> - **You, as the last resort.** If nothing else can, the CAPTCHA goes to your chats, Mercury Desktop and your phones, and the plugin waits for your answer (up to 4 minutes).
> - Also `captcha__detect` (finds CAPTCHAs on a page) and `captcha__balance`.

### [v1.5.5](https://github.com/cosmicstack-labs/mercury-agent/releases/tag/v1.5.5) — Mercury v1.5.5
<sub>2026-11-22 · 28d ago</sub>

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
| 2026-12-21 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/8d960018532dae4122ae48d55b7ee998fc8d84cd) | mercuryagent |
| 2026-12-20 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/4eccfe007e12536fbcc4b40a4d10a5df4c7930a5) | mercuryagent |
| 2026-12-20 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/2162df00c927a8a1c92ac929df1e73c6d905ae50) | mercuryagent |
| 2026-12-20 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/7808595912dce9d0fa9b7c05547a27d481d55f37) | mercuryagent |
| 2026-12-19 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/987ba8b6026333bc3ce30c1598f77e1958bdcd81) | mercuryagent |
| 2026-12-19 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/68a25b75bc870055b2be6b4b3093eb4548591dcd) | mercuryagent |
| 2026-12-19 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/dc5ddcf126a18c8ba76cc776bf48ab3a3a47d379) | mercuryagent |
| 2026-12-18 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/011c25df64efb3adea2ad6b0c2b6487eae6406e1) | mercuryagent |
| 2026-12-18 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/98fa5568477e1ec2a419a37eddea724132ed18a7) | mercuryagent |
| 2026-12-18 | [chore(badges): refresh download totals [skip ci]](https://github.com/cosmicstack-labs/mercury-agent/commit/da59929277a80c6d18f24dc18f4201038ee65b43) | mercuryagent |

[See all commits ↗](https://github.com/cosmicstack-labs/mercury-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cosmicstack-labs/mercury-agent.git
```
