# openai/openai-python

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/openai/openai-python)

> The official Python library for the OpenAI API

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔌 MCP & SDKs |
| **Project** | — |
| **Why it's worth a look** | Official OpenAI Python library |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 32.4k |
| 🍴 **Forks** | 5.3k |
| 🐞 **Open issues + PRs** | [70](https://github.com/openai/openai-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `openai` `python` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2020-10-25 |
| 📦 **Latest release** | [v3.74.1](https://github.com/openai/openai-python/releases/tag/v3.74.1) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 31.8 MB |
| 🌐 **Website** | https://pypi.org/project/openai/ |

## 📦 Recent releases

### [v3.74.1](https://github.com/openai/openai-python/releases/tag/v3.74.1)
<sub>2026-12-18 · today</sub>

> **[3.74.1](https://github.com/openai/openai-python/compare/v3.74.0...v3.74.1) (2026-12-18)**
> **Performance Improvements**
> * avoid copying growing text while draining Responses streams ([#4495](https://github.com/openai/openai-python/issues/4495)) ([0512170](https://github.com/openai/openai-python/commit/0512170184dd7b40a053c1330949388dbce9fd60))
> * avoid copying unused initial WebSocket metadata ([#4501](https://github.com/openai/openai-python/issues/4501)) ([a142b53](https://github.com/openai/openai-python/commit/a142b53ef29695e4023ef15cf723e4445c664660))
> * avoid importing NumPy for the first embedding ([#4484](https://github.com/openai/openai-python/issues/4484)) ([6928eb8](https://github.com/openai/openai-python/commit/6928eb862bbf72d956b9912ca0359971cfb4d262))
> * consider the combined size of inline images ([#4498](https://github.com/openai/openai-python/issues/4498)) ([644a9c1](https://github.com/openai/openai-python/commit/644a9c12bff29fd8e9ce8815b0fa24c02689eb0a))
> …

### [v3.74.0](https://github.com/openai/openai-python/releases/tag/v3.74.0)
<sub>2026-12-18 · today</sub>

> **[3.74.0](https://github.com/openai/openai-python/compare/v3.73.0...v3.74.0) (2026-12-18)**
> **Features**
> * **api:** add Live speech eagerness, audio delegation and WebRTC video ([#4469](https://github.com/openai/openai-python/issues/4469)) ([e5c61a9](https://github.com/openai/openai-python/commit/e5c61a964e4c0a20a5018d2bbdc1d17c220ed327))
> * **api:** support Responses tool updates and preserve replayed fields ([#4459](https://github.com/openai/openai-python/issues/4459)) ([1675455](https://github.com/openai/openai-python/commit/16754553ca4abc146c08a5be9e64ce29d44bda0c))
> * **examples:** share embedding billing pauses across local workers ([#4467](https://github.com/openai/openai-python/issues/4467)) ([a271f60](https://github.com/openai/openai-python/commit/a271f60225a19749441079d7bcb7ba2685c477d2))

### [v3.73.0](https://github.com/openai/openai-python/releases/tag/v3.73.0)
<sub>2026-12-18 · yesterday</sub>

> **[3.73.0](https://github.com/openai/openai-python/compare/v3.72.0...v3.73.0) (2026-12-18)**
> **Features**
> * **api:** support audio in Responses tool results ([#4461](https://github.com/openai/openai-python/issues/4461)) ([563d025](https://github.com/openai/openai-python/commit/563d025d4042686d7bde53a8360a40bc891c2d51))
> **Bug Fixes**
> * check that an upload can be replayed before retrying a 401 ([#4441](https://github.com/openai/openai-python/issues/4441)) ([cd844ea](https://github.com/openai/openai-python/commit/cd844ea3b1b1334aa7003d5367dbe5d39fe99fcb))
> * close paused async stream readers before returning ([#4439](https://github.com/openai/openai-python/issues/4439)) ([b5636ce](https://github.com/openai/openai-python/commit/b5636cedadbc48752046d9407b4d24e35c77f6cf))
> …

### [v3.72.0](https://github.com/openai/openai-python/releases/tag/v3.72.0)
<sub>2026-12-16 · 2d ago</sub>

> **[3.72.0](https://github.com/openai/openai-python/compare/v3.71.0...v3.72.0) (2026-12-16)**
> **Features**
> * **api:** expose agent session outcome status ([#4426](https://github.com/openai/openai-python/issues/4426)) ([43ed97a](https://github.com/openai/openai-python/commit/43ed97a9f81357944cdb16a380eeaf811767eb4c))
> * **api:** support agent session outcome commands and events ([#4435](https://github.com/openai/openai-python/issues/4435)) ([5a4c302](https://github.com/openai/openai-python/commit/5a4c3022f555750967d2f65f07c2f848db867005))

### [v3.71.0](https://github.com/openai/openai-python/releases/tag/v3.71.0)
<sub>2026-12-16 · 3d ago</sub>

> **[3.71.0](https://github.com/openai/openai-python/compare/v3.70.0...v3.71.0) (2026-12-16)**
> **Features**
> * **api:** manage organization webhook endpoints ([#4431](https://github.com/openai/openai-python/issues/4431)) ([4084de6](https://github.com/openai/openai-python/commit/4084de629c05c2ded31825c0a4371b72d833dee6))
> **Bug Fixes**
> * **api:** correct model choices in request documentation ([#4428](https://github.com/openai/openai-python/issues/4428)) ([d0aebdd](https://github.com/openai/openai-python/commit/d0aebdd8b3bd56901f215764c2d06f7bc251380d))
> **Chores**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [fix(examples): Preserve safe Flex retries on unrecognized retry heade…](https://github.com/openai/openai-python/commit/da79333394eaad9c64a4d277cd0ddfcd2562f413) | markstuart-oai |
| 2026-12-19 | [feat(examples): pace Responses workers sharing rate limits (#4512)](https://github.com/openai/openai-python/commit/f1bed0b29f822c69cb6a915856440b3c64ad69cc) | markstuart-oai |
| 2026-12-19 | [fix(examples): report missing targets for strict schema references (#…](https://github.com/openai/openai-python/commit/76efda3ffa2ccc63487f96a34f0d487347656aa1) | markstuart-oai |
| 2026-12-19 | [fix(examples): Keep the Flex queue running after an unreadable reply …](https://github.com/openai/openai-python/commit/e9c1970378fa9585acc15eb10f000b56a8243dd2) | markstuart-oai |
| 2026-12-19 | [fix(examples): keep conflicting embedding throttles out of retries (#…](https://github.com/openai/openai-python/commit/0d8e91fd24caf91235f3f831e7e756fd4ec045fe) | markstuart-oai |
| 2026-12-19 | [fix(examples): keep ambiguous Flex replies out of the retry queue (#4…](https://github.com/openai/openai-python/commit/223eabe3aa2df9414021062b476f0c50a7afcb3a) | markstuart-oai |
| 2026-12-19 | [feat(examples): share verified billing pauses across embedding worker…](https://github.com/openai/openai-python/commit/d6988336872dff5dea0b4c030fdc8ee951ce3b8d) | markstuart-oai |
| 2026-12-19 | [fix(examples): keep oversized embedding jobs from blocking peers (#4510)](https://github.com/openai/openai-python/commit/9c9aeb0190191aa1cb9606968ecb6d0f471f9374) | markstuart-oai |
| 2026-12-19 | [fix(examples): keep embedding jobs running when a billing denial name…](https://github.com/openai/openai-python/commit/6eac0e853af98b1b110fa9cb6066e1e4c54c6115) | markstuart-oai |
| 2026-12-18 | [chore(api): correct audio and image reference examples (#4505)](https://github.com/openai/openai-python/commit/dfe4ff4872772b15233c6a1c19b9f4282a24f6a8) | jbeckwith-oai |

[See all commits ↗](https://github.com/openai/openai-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-python.git
```
