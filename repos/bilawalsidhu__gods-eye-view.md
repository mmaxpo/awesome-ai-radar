# bilawalsidhu/gods-eye-view

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/bilawalsidhu/gods-eye-view)

> God's Eye View: a spy satellite simulator in your browser, except the data is real. Live open source spatial intelligence on a photorealistic 3D globe. Official site: godseyeview.ai

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Live 3D globe of public data feeds |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 69.3k |
| 🍴 **Forks** | 13.8k |
| 🐞 **Open issues + PRs** | [466](https://github.com/bilawalsidhu/gods-eye-view/issues) |
| 💻 **Languages** | JavaScript 95% · Vue 3% · CSS 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `3d-globe` `cesium` `flight-tracking` `geospatial` `geospatial-intelligence` `gis` `osint` `photogrammetry` `satellite-tracking` `spatial-intelligence` `webgl` `worldview` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2026-06-22 |
| 📦 **Latest release** | [v0.4.0](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.4.0) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 319.8 MB |
| 🌐 **Website** | https://godseyeview.ai/ |

## 📦 Recent releases

### [v0.4.0](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.4.0) — v0.4.0 — Ask the Globe, Ride a Satellite, Tell a Story
<sub>2026-12-04 · 10d ago</sub>

> v0.4.0 puts one field in charge of the globe, rides along with satellites and space stations, and tells stories on the live map. Type a place, a layer, a coordinate or a whole plan into the Omnibar; open any item into a single Context card; ride a satellite through its sensor, a ship from its bridge or the ISS from the Cupola; watch 121 new 3D models come in at true size with their rotors, gear and solar arrays moving; and play GEV Stories on the live globe. A world clock and timeline, ten new languages, the Data Library, and new News, Rail, Wildlife, Shipwrecks and worldwide Air Quality layers come with it.
> **The Omnibar**
> <img width="1600" alt="omnibar" src="https://github.com/user-attachments/assets/9310b5a8-7850-4ea0-95da-fe5a29da0731" />
> One field at the bottom of the screen for everything: places, coordinates, things on the map, layers, commands and questions. Type "go to Dubai and show flights and ships" and it lays out the plan (fly there, turn on Live Flights and Live Vessels) with **Do all** or each step on its own.
> - **Guided walks.** Ask the way you would ask a person ("how do I measure a distance", "how do I change the map style") and the Omnibar walks you through the real controls, one highlighted step at a time.
> - **Places as they are written.** Suggestions while you type, a strip of nearby places and landmarks, the place you found outlined by its real boundary ("Kathmandu" draws the metropolitan city, not the district of the same name), and the last 20 places you went to.
> …

### [v0.3.0](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.3.0) — v0.3.0 — Street Level, On Your Phone, in Your Language
<sub>2026-10-28 · 1mo ago</sub>

> v0.3.0 brings God's Eye View down to the street, into your pocket and into three new languages. Open street-level photos from four providers without leaving the globe, use the app on a phone with a layout built for it, and read the interface in Spanish, Russian or Simplified Chinese. Short share links, a rebuilt voice assistant, your own map files, GNSS interference and aircraft emergencies, ten new camera packs and about thirty new bikeshare systems come with it.
> **Street Level**
> <img width="1600"  alt="street-level-panoramax-photo-paris" src="https://github.com/user-attachments/assets/af9d1bc3-ecba-4493-8a09-8d8c1b83a087" />
> See the street from the globe (Cameras ▸ Street Level). Coverage lines drape on the terrain and Google 3D tiles; click a street and the nearest photo opens in the panel, flat or 360°, with view cones along its sequence and ‹ › to step through it.
> - **Four providers, one at a time**: **Panoramax** and **KartaView**, which need no key at all, **Mapillary** with a free client token, and **Google Street View** on the Google 3D map with your Google Maps key.
> - Every caption names the photo's author and licence and links to the original.
> …

### [v0.2.1](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.2.1) — v0.2.1 — God's Eye View through Your Agent (with security fixes and other featur…
<sub>2026-10-03 · 2mo ago</sub>

> v0.2.1 hardens the local server and the MCP panel, shrinks the build, and refines the Cyber HUD. It also catches up on everything new since v0.1.1 that the first v0.2.0 notes left out.
> **Security**
> - **Cross-site requests refused** for the endpoints that cost money or write logs (OpenAI realtime and HUD summary, Google Places, the voice debug log), and the dev and preview servers send one full Content-Security-Policy.
> - **Cost-bearing proxies throttled by default**: 30 requests a minute for OpenAI and 120 for Google per client, the caps Pinokio already ships. `0` opts out, and an unreadable value falls back to the default instead of unlimited.
> - **Host checks everywhere**: the Host check now runs before the app's own routes (they used to answer any Host, including DNS-rebinding names), and binding to all interfaces keeps the check, accepting IP addresses, `localhost` and the LAN names you list.
> - **The MCP server and panel**: the panel's requests need a key from its own page and refuse settings, credential and model routes in any spelling; panels share six requests in flight; `/mcp` applies the same proxy and origin checks as Provider Settings and times out request bodies; embed mode can no longer be framed unless you allow the framing page. [SECURITY.md](https://github.com/bilawalsidhu/gods-eye-view/blob/main/SECURITY.md) describes the MCP surface.
> …

### [v0.2.0](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.2.0) — v0.2.0 — God's Eye View through Your Agent
<sub>2026-10-03 · 2mo ago</sub>

> v0.2.0 brings God's Eye View to your agent: ask Claude, Codex or ChatGPT to show a place, and the live globe opens right in the conversation. It also adds Recent Imagery, drawing and directions, transit, local radio receivers, live weather, thousands more cameras and much more.
> **God's Eye View through your agent**
> - **MCP server and shared tool catalog.** About 40 tools — aircraft, ships, satellites, earthquakes, fires and fire perimeters, launches, CCTV and ALPR cameras, radio, places, routing, transit, traffic, weather, wind, cyclones, recent imagery, infrastructure, military awareness and situation briefs — defined once and used by MCP clients and by voice.
> - **The live globe in the conversation.** In Claude Desktop and the Codex and ChatGPT desktop apps, answers open as an interactive God's Eye View panel at the right place, with the right layers and style, following an aircraft or riding in its cockpit. Every answer also carries a link that opens the full app there.
> - **Works locally, with no HTTPS or tunnel.** The panel loads through the MCP server itself. Setup takes a minute: [docs/MCP_SETUP.md](https://github.com/bilawalsidhu/gods-eye-view/blob/main/docs/MCP_SETUP.md).
> - **Embed mode.** `?embed=1` shows the globe alone for pages that frame the app.
> …

### [v0.1.1](https://github.com/bilawalsidhu/gods-eye-view/releases/tag/v0.1.1) — v0.1.1 — Installation and live-data fixes
<sub>2026-09-01 · 3mo ago</sub>

> v0.1.1 is a reliability patch for one-click setup and live-data ingestion.
> **Fixed**
> - **Pinokio setup:** Completed clean installs now expose **Start** instead of returning to **Install**.
> - **macOS keyless launch:** `./scripts/dev-fresh.sh` no longer crashes under the stock Bash 3.2 runtime when no provider keys are exported.
> - **Active Fires:** All three VIIRS source batches are retained when global record counts exceed the JavaScript engine's argument limit.
> - **GBFS safety:** Response-size limits are now measured in bytes, including multi-byte upstream payloads.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [Merge pull request #2407 from bilawalsidhu/perf/label-pass-positions](https://github.com/bilawalsidhu/gods-eye-view/commit/55a3f2b7b6dc4708396754373ec5a245b03be86c) | samehkhamis |
| 2026-12-14 | [docs(changelog): label pass positions entry for #2407](https://github.com/bilawalsidhu/gods-eye-view/commit/06e8c9e2e7ed52a5f34dfce865cfa7207aedc538) | samehkhamis |
| 2026-12-14 | [review: the bracket-group sample always takes the numbers (its fallba…](https://github.com/bilawalsidhu/gods-eye-view/commit/4c5a05d4cf04f78d059e17a02f808990dc137799) | samehkhamis |
| 2026-12-14 | [perf(detection): the label pass reads each candidate's position once …](https://github.com/bilawalsidhu/gods-eye-view/commit/fa9093da86aa2fca2092f4da69ce4e3b6548c27c) | samehkhamis |
| 2026-12-14 | [Merge pull request #2405 from ZloyS/denis/wms-imagery-products](https://github.com/bilawalsidhu/gods-eye-view/commit/ff11aaaa2c71987b4fc04f1e7b36f20cbdc6675b) | ZloyS |
| 2026-12-14 | [docs(changelog): give the WMS products line its PR number](https://github.com/bilawalsidhu/gods-eye-view/commit/3709ab6580b7c0788a636dfa2cd600df085a9a36) | ZloyS |
| 2026-12-14 | [Merge branch 'main' into denis/wms-imagery-products](https://github.com/bilawalsidhu/gods-eye-view/commit/8e5f6af9e13846a74db647a641c67f3ed45d208c) | ZloyS |
| 2026-12-14 | [Merge pull request #2404 from bilawalsidhu/fix/unpickable-primitives-…](https://github.com/bilawalsidhu/gods-eye-view/commit/09cea14cb749b427dd70306aa6eb93313c367a58) | samehkhamis |
| 2026-12-14 | [docs(changelog): name the WMS products fragment after its PR](https://github.com/bilawalsidhu/gods-eye-view/commit/9570b1f7b4f924f5abd2abe01dd2a28f5f449573) | ZloyS |
| 2026-12-14 | [fix(render): unpickable overlays and lines stay out of the pick pass](https://github.com/bilawalsidhu/gods-eye-view/commit/0745d5a03029072e3381fa263db8f29bfc1b4f3a) | samehkhamis |

[See all commits ↗](https://github.com/bilawalsidhu/gods-eye-view/commits)

## ⬇️ Get it

```bash
git clone https://github.com/bilawalsidhu/gods-eye-view.git
```
