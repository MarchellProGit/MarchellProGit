<div align="center">

<img src="assets/hero.svg?v=20261220b" alt="Marchell Adi Pratama — Software Engineer" width="100%" />

[![Location](https://img.shields.io/badge/Salatiga,_Indonesia-0d1420?style=for-the-badge&logo=googlemaps&logoColor=d4af37)](https://maps.google.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0d1420?style=for-the-badge&logo=linkedin&logoColor=00f0ff)](https://www.linkedin.com/in/marchell-adi-pratama-407523247)
[![Email](https://img.shields.io/badge/Email-0d1420?style=for-the-badge&logo=gmail&logoColor=d4af37)](mailto:marchelladipratama05@gmail.com)
[![ChellHub](https://img.shields.io/badge/ChellHub-0d1420?style=for-the-badge&logo=cloudflare&logoColor=00ff88)](https://chellhub.web.id)
[![ChellSpace](https://img.shields.io/badge/ChellSpace-0d1420?style=for-the-badge&logo=vercel&logoColor=00f0ff)](https://chellspace.my.id)

<sub><b>16 public repos</b> &#183; <b>9 languages</b> &#183; <b>8 live services</b> &#183; <b>one ecosystem</b></sub>

</div>

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png)

## [ // MANIFESTO ]

> *"There is not a square inch in the whole domain of our human existence over which Christ, who is Sovereign over all, does not cry: 'Mine!'"* — **Abraham Kuyper**

> *"Human work, scientific inquiry, and technological craftsmanship are not autonomous monuments of self-glory, but the exercise of divine stewardship — ordering the raw potential of Creation to reflect the wisdom, beauty, and sovereignty of the Creator."* — **Marchell Adi Pratama**

Everything in this profile is built to serve with excellence and honor God (*Sola Dei Gloria*) — not for prestige, and not for a résumé. That is also why I refuse to write claims here that the repositories cannot prove.

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png)

## [ // WHOAMI ]

Informatics Engineering (Data Science) at **FTI UKSW**, Salatiga — and a software engineer in practice, working at the intersection of three things:

- **Commerce systems** — payments, stock, entitlements, and the anti-double-spend logic that keeps them honest.
- **Automation at scale** — Telegram bot fleets, browser automation, proxy health, mailbox pipelines.
- **Data & vision** — NLP, computer vision, and knowledge-graph experimentation from coursework and applied research.

I do not ship demos. I ship **systems that run on a live host, serve real users, and have to survive a restart.**

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png)

## [ // MEASURED, NOT DECLARED ]

<div align="center">
<img src="assets/metrics.svg?v=20261220b" alt="Measured metrics across the ecosystem" width="100%" />
</div>

> Every figure is counted from the repositories themselves — not estimated, not rounded up for effect.
> **If a number here disagrees with a repository, the repository wins and this file is wrong.**

| What | Figure | How it was counted |
|---|---|---|
| Unit tests on the commerce core | **currently 107 passing, 0 failing** | `node scripts/verify.mjs` on `Chell Store` |
| Service code across the local ecosystem | **~980,000 lines** | `.js/.ts/.tsx/.py/.sql/.css/.java/.cpp/.c/.php`, excluding `node_modules`, build output and vendored assets |
| Telegram bots operated as one fleet | **14** | `5.Panel_Pterodactyl/bots/` |
| Standalone tooling repos published | **16 public** | GitHub API |
| Data-science notebooks | **45** | `.ipynb` across 6 course folders |
| Web3 share of the NexusDAO repo | **93% Solidity** | GitHub language breakdown |
| Languages in production use | **9** | JS · TS · Python · SQL · C · C++ · Java · PHP · Solidity |

<div align="center">
<img src="assets/terminal.svg?v=20261220b" alt="The verification oracle running: 107 tests, 107 pass, 0 fail" width="100%" />
</div>

<details>
<summary><b>How the test count is enforced</b></summary>

<br/>

`Chell Store` runs its whole suite through a single oracle script:

```bash
node scripts/verify.mjs     # 107 tests · ~2.5s · node:test + node:assert/strict
```

The rule written into that repo's `AGENTS.md`:

> **Green, or it is not done.** If a test fails, fix the code — never weaken the test.
> Existing tests are the specification, not an obstacle.

One file is deliberately excluded: `merchant-filter-browser.test.js` needs a real Chrome via Puppeteer, so a failure there is an environment fault, not a code fault. An oracle that goes red for environmental reasons is worse than no oracle, because it trains everyone to ignore red.

</details>

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png)

## [ // ARSENAL ]

<table>
<tr>
<td valign="top" width="50%">

**SYSTEMS & CORE**
<br/>
[![Core](https://skillicons.dev/icons?i=js,ts,py,java,cpp,c,php,solidity)](https://skillicons.dev)

**WEB & INTERFACE**
<br/>
[![Web](https://skillicons.dev/icons?i=react,next,vite,tailwind,css,html)](https://skillicons.dev)

</td>
<td valign="top" width="50%">

**DATA, BACKEND & STORAGE**
<br/>
[![Data](https://skillicons.dev/icons?i=nodejs,express,supabase,sqlite,mysql,pytorch,opencv)](https://skillicons.dev)

**AUTOMATION & DEVOPS**
<br/>
[![Ops](https://skillicons.dev/icons?i=git,github,linux,bash,docker,selenium,vercel)](https://skillicons.dev)

</td>
</tr>
</table>

<div align="center">
<img src="assets/stack.svg?v=20261220b" alt="Framework adoption counted per project" width="100%" />
</div>

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png)

## [ // ECOSYSTEM MAP ]

My work is not a pile of unrelated repos — it is **one ecosystem with shared identity, shared auth, and shared payment rails.**

<div align="center">
<img src="assets/architecture.svg?v=20261220b" alt="Chell ecosystem — seven layers around one core" width="100%" />
</div>

<details open>
<summary><b>Layer by layer</b></summary>

<br/>

| Layer | System | What it actually does |
|---|---|---|
| **Commerce core** | [**Chell Store**](https://github.com/MarchellProGit/ChellStore) | Storefront + payment + stock engine. Node ESM, **Turso LibSQL** behind a Supabase-compatible adapter, idempotent payments, CAS-based stock claims, **107 tests green**. |
| **Identity** | **ChellNexusGateway** · **ChellNexus** | Single sign-on hub with HWID-bound licensing for CLI tools, plus the administration console that drives the rest of the estate. |
| **Public surface** | [**ChellSpace**](https://chellspace.my.id) · [**ChellHub**](https://chellhub.web.id) | Portfolio and master portal — the front doors of the estate. |
| **Bot fleet** | **Panel** (14 bots) | Telegram delivery layer: order routing, notifications, fulfillment, dev-ops agent. Fourteen bots, one shared token store, one deploy path. |
| **Web3** | [**NexusDAO**](https://github.com/MarchellProGit/NexusDAO) | Solidity smart contracts (**93% of the repo**) with Forge/Anvil testing on WSL, plus a TypeScript interface layer. |
| **Automation** | **DroSEx** | Account and workflow automation: Playwright/Puppeteer drivers, proxy rotation, retry and backoff — built to be re-run, not babysat. |
| **Applications** | **AbsenKu · DapoerKu · DuitKu · LumbungKu · GerejaKu · AgentAI** | Six focused apps on one stack (React 19 · Vite · TypeScript · Tailwind 4 · Supabase): attendance, operations, personal finance, inventory, community, and agent tooling. |

</details>

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png)

## [ // LIVE SURFACES ]

Not screenshots of a mockup — these are the running sites, captured as they serve today.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://chellhub.web.id"><img src="assets/live-chellhub.png?v=20261220b" alt="ChellHub portal" width="100%" /></a>
<br/>
<b>ChellHub</b> — master ecosystem portal: catalogue, payment (CHELLPAY), pricing engine and cloud hosting behind one account.<br/>
<sub>chellhub.web.id</sub>
</td>
<td width="50%" valign="top">
<a href="https://chellspace.my.id"><img src="assets/live-chellspace.png?v=20261220b" alt="ChellSpace portfolio" width="100%" /></a>
<br/>
<b>ChellSpace</b> — the personal engineering portfolio and documentation surface.<br/>
<sub>chellspace.my.id</sub>
</td>
</tr>
</table>

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png)

## [ // TOOLING FLEET ]

Eleven services that answer one question, fast: *is this entitlement real, and is it still alive?*

<details>
<summary><b>Entitlement & account verification</b></summary>

<br/>

| Tool | What it verifies |
|---|---|
| **ChellNetflixChecker** | Netflix authentication + plan tier, including 4K UHD entitlement |
| **ChellSteamChecker** | Steam Guard 2FA state, VAC ban audit, asset valuation |
| **ChellCrunchyrollChecker** | Crunchyroll Premium membership and expiration |
| **ChellExpressVPNChecker** | ExpressVPN subscription and entitlement state |
| **ChellTodTVChecker** | TOD.TV sports & OTT streaming privileges |
| **ChellTMailGenerator** | Disposable temp-mail engine with automated OTP retrieval |
| **ChellMicrosoftInboxer** | Hotmail/Outlook mailbox validation, alias parsing |
| **ChellProxyScraper** | Multi-source proxy harvesting |
| **ChellProxyChecker** | Multi-threaded proxy health + anonymity classification |
| **ChellHorus** | Web security and vulnerability audit engine |
| **ChellNexusGateway** | SSO + HWID license enforcement for internal CLIs |

</details>

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png)

## [ // DATA & VISION ]

Coursework that turned into applied practice — **45 notebooks across six courses**:

`Machine Learning` · `Deep Learning` · `Computer Vision & Applications` · `Exploratory Data Analysis` · `Optimization Techniques` · `Natural Language Processing`

Applied work includes **YOLOv8** object detection, **OpenCV** pipelines, **Transformers** for NLP, **NetworkX** for semantic knowledge graphs, and geospatial 3D modelling — WebGL maps built from raw spatial data for village-scale terrain analysis.

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png)

## [ // OPERATING PRINCIPLES ]

There are four, and they show up in the code rather than in this file:

1. **No claim without evidence.** Every number above is measured. A summary that cannot be re-run is an opinion.
2. **Green or it is not done.** A passing test suite is a gate, not a suggestion. Weakening a test to ship is lying with extra steps.
3. **Fail closed.** When entitlement, identity, or payment state is uncertain, the system denies. It never falls back to "probably fine".
4. **Automate the boring invariant.** Idempotency, retries, health checks, and drift detection belong in code — not in human memory.

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png)

## [ // CURRENT FOCUS ]

- Hardening the commerce core: durable orders, reconcilers, and payment idempotency under restart.
- Turning the bot fleet into a supervised, self-healing layer instead of fourteen processes holding hands.
- Moving automation onto verified oracles, so failures surface as red tests rather than silent drift.
- Finishing the degree at FTI UKSW, and publishing the parts of the journey worth sharing.

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png)

## [ // ACTIVITY ]

<div align="center">
<img src="assets/activity.svg?v=20261220b" alt="Contribution snapshot: 154 active days out of 371 tracked" width="100%" />
</div>

<sub>Snapshot of the real contribution calendar — regenerated on demand, not a third-party live widget. Live widgets were removed after their upstream services started answering `402` and empty bodies; a broken image is worse than no image.</sub>

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/aqua.png)

<div align="center">

> *"Translate formal domain rules and complex transactional logic into declarative, enterprise-ready pipelines — then prove it with a test."*

<sub>Salatiga, Indonesia &#183; <b>Soli Deo Gloria</b></sub>

</div>
