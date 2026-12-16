# morluto/rea

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/morluto/rea)

> Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔌 MCP & SDKs |
| **Project** | — |
| **Why it's worth a look** | Reverse Engineer Anything: MCP server |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 500.6k |
| 🍴 **Forks** | 120.1k |
| 🐞 **Open issues + PRs** | [1.0k](https://github.com/morluto/rea/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 5% · HTML 1% · Java 1% · Python 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `cli` `mcp` `agent-skills` `dsh-plugin` `claude-code` `rea` `touhou` `android` `javascript` `python` `typescript` `nodejs` `linux` `ai` `security` `java` `cpp` `rust` `react` `html` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-04-14 |
| 📦 **Latest release** | [rea-agents-7.1.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.1.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 320.8 MB |
| 🌐 **Website** | https://rea.tools |

## 📦 Recent releases

### [rea-agents-7.1.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.1.0) — rea-agents: v7.1.0
<sub>2026-12-09 · 6d ago</sub>

> **[7.1.0](https://github.com/morluto/rea/compare/rea-agents-7.0.0...rea-agents-7.1.0) (2026-12-09)**
> **Highlights**
> - Large results fit what the agent can read. PE imports and resources and Debian package inventories return a summary when the complete result is too large, and many more views page within their byte budget. An over-budget summary and its delivery facts arrive together in both the structured result and the text, so the agent sees them whichever one its client forwards.
> - Failures tell the agent what to do next. Each error has one `retry_class`, codes follow the actual cause, and limit refusals state how much the request needs.
> - Analyze raw firmware further. Rank likely CPUs, byte orders, and load addresses for an unknown blob. Find memory-mapped I/O accesses across nine instruction sets and classify privileged hardware instructions. Read more vector tables, MCUboot images, and ESP32 images.
> - Look inside .NET applications: embedded resources, WPF BAML documents, protobuf schemas compiled into the assembly, and enums and GUID literals.
> …

### [rea-agents-7.0.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.0.0) — rea-agents: v7.0.0
<sub>2026-11-30 · 15d ago</sub>

> **[7.0.0](https://github.com/morluto/rea/compare/rea-agents-6.10.1...rea-agents-7.0.0) (2026-11-30)**
> **Highlights**
> - Large analyses stay usable in agent sessions. REA can return a compact answer and keep the complete Evidence available to page, including partial observations from failed calls.
> - Focused CLI commands and MCP sessions load less at startup. Native readers use bounded file reads, and JavaScript analysis reuses indexing work across passes.
> - Inspect more shipped software and acquired data offline, including macOS installers, Debian packages, VS Code extensions, OCI image layouts, console ROMs, and system audit logs.
> - Inspect firmware offline. Read Apple Image4 and Qualcomm MBN images, extract UBI volumes and Android DTBO blobs, and decode ARM M-profile and RISC-V interrupt vectors, ESP-IDF NVS partitions, and EDK2 UEFI variable stores.
> …

### [rea-agents-6.10.1](https://github.com/morluto/rea/releases/tag/rea-agents-6.10.1) — rea-agents: v6.10.1
<sub>2026-11-20 · 25d ago</sub>

> **[6.10.1](https://github.com/morluto/rea/compare/rea-agents-6.10.0...rea-agents-6.10.1) (2026-11-20)**
> This is the first 6.10 release published to npm. It includes the changes, migration notes, and contributor credits from 6.10.0 below, plus the patch fix.
> **Bug Fixes**
> * **kuna:** use one constant for the serial job count ([#12735](https://github.com/morluto/rea/issues/12735)) ([3e3faf2](https://github.com/morluto/rea/commit/3e3faf2fc32dbadc96a45f51f4361eb64ce6ed32))
> ---
> **[6.10.0](https://github.com/morluto/rea/compare/rea-agents-6.9.0...rea-agents-6.10.0) (2026-11-20)**
> …

### [rea-agents-6.10.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.10.0) — rea-agents: v6.10.0
<sub>2026-11-20 · 25d ago</sub>

> **[6.10.0](https://github.com/morluto/rea/compare/rea-agents-6.9.0...rea-agents-6.10.0) (2026-11-20)**
> **Highlights**
> - Inspect and extract UEFI firmware volumes, files, and AMI NVRAM with three offline CLI and MCP tools. [#12342](https://github.com/morluto/rea/pull/12342). Thanks @bartman081523.
> - Inspect Android boot images and OTA payloads, NES 2.0 containers, and Maven, Gradle, and NuGet package metadata. [a88c0a5](https://github.com/morluto/rea/commit/a88c0a55544e16a710ddaad2feb5a2c6e7011f4e) [#9487](https://github.com/morluto/rea/pull/9487) [#11378](https://github.com/morluto/rea/pull/11378) [#10674](https://github.com/morluto/rea/pull/10674) [05be423](https://github.com/morluto/rea/commit/05be423acbdf3a56673bdbd3004e4b500c0f5217) [#10353](https://github.com/morluto/rea/pull/10353) [43b9fa8](https://github.com/morluto/rea/commit/43b9fa87fbbaa74224731a1fe3a8e67a2d336ae3) [#10351](https://github.com/morluto/rea/pull/10351) [#8144](https://github.com/morluto/rea/issues/8144). Thanks @Davmunrey, @gensokyo-dev, @jayykernel, @mvanhorn.
> - Evidence revision 2 gives file, process, debugger, and browser observations explicit subject identities. See the migration details below.
> - The verified Ghidra 12.2 lane opens recognized DOS COM files and supports more RISC-V, MIPS32, and PowerPC64 ELF targets. [#4811](https://github.com/morluto/rea/pull/4811) [#4487](https://github.com/morluto/rea/issues/4487) [#2362](https://github.com/morluto/rea/pull/2362) [#2338](https://github.com/morluto/rea/issues/2338) [#12517](https://github.com/morluto/rea/pull/12517) [#12085](https://github.com/morluto/rea/issues/12085). Thanks @abhay-2108, @AurelioB, @Davmunrey, @kaoru0822-kitauji, @Rinkia.
> …

### [rea-agents-6.9.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.9.0) — rea-agents: v6.9.0
<sub>2026-11-12 · 1mo ago</sub>

> **[6.9.0](https://github.com/morluto/rea/compare/rea-agents-6.8.0...rea-agents-6.9.0) (2026-11-11)**
> **Highlights**
> - Build and test desktop tasks from recorded application state, including downloaded Linux apps, reusable build computers and multiple tasks per capture.
> - Inspect more shipped artifacts offline: standalone application bundles, embedded firmware, NTFS acquisitions, API contracts and V8 code-cache containers.
> - Keep native and runtime investigations grounded in retained Evidence, with paged results, explicit coverage and recoverable resource limits.
> **Changes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [perf(png): reuse single IDAT chunks during screenshot decoding (#19730)](https://github.com/morluto/rea/commit/a2e9613638feea564754cba4594ba2246ec99a3a) | vincentkoc |
| 2026-12-16 | [fix(sqlite): distinguish foreign files from damaged databases (#19764)](https://github.com/morluto/rea/commit/9aeab0c81e64d31788372858de012036951ec72c) | vincentkoc |
| 2026-12-16 | [fix(model): read legacy torch.save storage counts little-endian regar…](https://github.com/morluto/rea/commit/8c70c91219d370c0693b6fd8228380e1dcc7a123) | mvanhorn |
| 2026-12-16 | [fix(browser): preserve cancellation before a late Electron action suc…](https://github.com/morluto/rea/commit/577a548696f52e5b7a8246b9111695b78de52d23) | ShuaixinHuang01 |
| 2026-12-16 | [fix(kuna): detach cancelled export waiters during progress replay (#1…](https://github.com/morluto/rea/commit/0b6f943a28966845c576598273787515c0386cb8) | ShuaixinHuang |
| 2026-12-16 | [test(release): verify which PR head and steps run during candidate pr…](https://github.com/morluto/rea/commit/fbf62a53b6f266966776c75a2330456ac1ede4d9) | 2SinceJuly |
| 2026-12-16 | [fix(artifacts): account Deno standalone bytes outside VFS members (#1…](https://github.com/morluto/rea/commit/981b1cf8baa5e8db47024b552bf8bbd56db09a0a) | SwintexD |
| 2026-12-16 | [test(ci): check hosted APT inputs and installation failure handling (…](https://github.com/morluto/rea/commit/95fb866bc53816f1755c1f585114c2b37bfe20e0) | 2SinceJuly |
| 2026-12-16 | [fix(nuget): cancel in-flight ZIP member reads when abort propagation …](https://github.com/morluto/rea/commit/9ebfe32f37cddd6baf7c7372732be74ecfc4e83b) | ShuaixinHuang01 |
| 2026-12-16 | [fix(artifacts): retire idle .NET bundle streams on caller abort (#19744)](https://github.com/morluto/rea/commit/d7f795fba4161ba13009082dd85fde81d1e3295d) | ShuaixinHuang01 |

[See all commits ↗](https://github.com/morluto/rea/commits)

## ⬇️ Get it

```bash
git clone https://github.com/morluto/rea.git
```
