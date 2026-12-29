<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,45:4c1d95,100:2563eb&height=200&section=header&text=Chetan%20Mohite&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Full-Stack%20Developer%20%7C%20Systems%20and%20DevTools%20%7C%20Agentic%20AI&descSize=16&descAlignY=58&animation=fadeIn" alt="Chetan Mohite Header Banner" />
</div>

<p align="center">
  <a href="https://github.com/codes-by-chetan">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1200&color=BB9AF7&center=true&vCenter=true&width=640&height=32&lines=Building+scalable+apps%2C+APIs+%26+developer+tools;System+Design+%7C+Real-Time+Systems+%7C+Automation;Exploring+Agentic+AI+%26+Distributed+Systems;Powered+by+Phonk%2FFunk+%26+late-night+commits" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=codes-by-chetan&label=Profile%20Views&color=7c3aed&style=for-the-badge" alt="Profile Views" />
  <img src="https://img.shields.io/github/followers/codes-by-chetan?label=Followers&style=for-the-badge&color=2563eb&logo=github&labelColor=1a1b27" alt="GitHub Followers" />
  <img src="https://img.shields.io/badge/Pune%2C%20India-IST-4f46e5?style=for-the-badge&labelColor=1a1b27" alt="Location: Pune, India" />
  <a href="https://www.npmjs.com/~codes-by-chetan">
    <img src="https://img.shields.io/badge/Open%20Source-5%20npm%20packages-0ea5e9?style=for-the-badge&logo=npm&logoColor=white&labelColor=1a1b27" alt="5 published npm packages" />
  </a>
</p>

---

## 👋 About Me

<table>
<tr>
<td align="center" valign="middle" width="195">
  <img src="./assets/avatar.png" width="160" alt="Chetan Mohite" />
</td>
<td valign="middle">

I'm **Chetan Mohite**, a Full-Stack Developer who enjoys building scalable applications, developer tools, APIs, automation systems, and real-world software.

I enjoy working across the stack — from polished frontend experiences to backend architecture, databases, real-time systems, desktop applications, and AI-powered tooling.

* 💻 Full-Stack Developer working across **React, Angular, Node.js, TypeScript & .NET Core**
* 🏗️ Interested in **system design, scalable architecture & distributed systems**
* ⚡ Building **real-time systems, APIs, developer tools & desktop applications**
* 🤖 Exploring **Agentic AI, AI-assisted development & automation**
* 🌍 Open-source contributor with published **npm packages**

</td>
</tr>
</table>

---


## 🚀 Live Production Ecosystem

Two production platforms I built *(source is private/proprietary, with companion SDK & worker packages open on npm)* — designed to work together as a unified stack:

<table>
<tr>
<td valign="top" width="50%">

### 💎 [SwarnKosh POS](https://swarnkosh.in/)
*Live · Closed Source*

Offline-first desktop **jewellery billing, Girvi (gold loan) & inventory POS** built for Indian jewellers.

* Gold & silver billing, GST & multi-language invoices
* Girvi pledges, settlements & printable documents
* Live metal rates, backup/recovery & WhatsApp PDF sharing
* Public companion repos: [`whatsapp-plugin-swarnkosh`](https://github.com/codes-by-chetan/whatsapp-plugin-swarnkosh) · [`Image-server-swarnkosh`](https://github.com/codes-by-chetan/Image-server-swarnkosh)

</td>
<td valign="top" width="50%">

### ⚙️ [Apps Manager](https://apps-manager.in/)
*v1.3 · Live · Closed Source (public npm SDK & worker)*

Unified **Web Scraping API Builder** & **Ed25519 Software License Manager** control plane.

* Visual website-to-JSON API builder (Cheerio + Puppeteer)
* Distributed residential edge workers over outbound WebSockets (`wss://`) — bypasses Cloudflare with zero proxy cost
* Hardware node-locked **Ed25519** licenses, offline lease verification, storefronts & auto-heartbeat renewal
* Public npm packages: [`apps-manager-sdk`](https://www.npmjs.com/package/apps-manager-sdk) · [`app-manager-edge-worker`](https://www.npmjs.com/package/app-manager-edge-worker)

</td>
</tr>
</table>

### 🔗 How They Work Together

```mermaid
flowchart LR
    subgraph AM["Apps Manager (Control Plane)"]
        API["Scraping API Builder (Cheerio + Puppeteer)"]
        LIC["Ed25519 License Engine (Node-Locking + Billing)"]
    end

    EW["app-manager-edge-worker (Residential WSS Nodes)"]
    SDK["apps-manager-sdk (Offline Lease + IPC)"]
    SK["SwarnKosh POS (Offline-First Desktop App)"]
    WA["whatsapp-plugin-swarnkosh (Signed Updates)"]

    EW -->|"Outbound WSS (bypass WAF)"| API
    API -->|"JSON data feeds (e.g. live metal rates)"| SK
    LIC -->|"Signed Ed25519 leases & renewals"| SDK
    SDK -->|"Offline license & device verification"| SK
    WA -->|"Static signed updates"| SK
```

* **Licensing & Offline Activation:** SwarnKosh uses Apps Manager via `apps-manager-sdk` to enforce hardware-bound **Ed25519** leases and keep offline desktop installations verified during grace periods, with silent heartbeat renewals when online.
* **Live Data Automation:** Apps Manager's scraping gateway (backed by distributed `app-manager-edge-worker` nodes) turns external web pages into structured JSON endpoints — enabling live data feeds (such as metal rates) without maintaining brittle scrapers or paid proxy pools.

---

## 🌟 Featured Open-Source Projects

<table>
<tr>
<td valign="top" width="50%">

### 🛡️ [Backend Boilerplate (MongoDB & Express)](https://github.com/codes-by-chetan/Backend-Boilerplate-MongoDB-Express)
![Stars](https://img.shields.io/github/stars/codes-by-chetan/Backend-Boilerplate-MongoDB-Express?style=flat-square&color=7c3aed) ![Language](https://img.shields.io/badge/Express%205%20%7C%20Mongoose%209-1a1b27?style=flat-square)

Enterprise-grade, **AI-agent-ready** backend starter with an integrated React 18 + Vite Admin Dashboard and detailed security/architecture blueprints.

* **Multi-layer threat defense:** IP sliding-window rate limiter, per-account cooldowns, 3-attempt 24h lockout & single-use crypto unlock
* **Zero-leak logging:** AES-256-GCM encryption at rest for passwords/JWTs/cookies + dual-layer immutable decryption audit trail (SOC2/HIPAA/PCI-DSS flow)
* **Git-like versioning:** Document revision commits, delta diffs & time-travel rollback
* RBAC, multi-device JWT sessions & live Socket.IO log streaming

</td>
<td valign="top" width="50%">

### 💬 [TempChat](https://github.com/codes-by-chetan/temp-chat)
![Stars](https://img.shields.io/github/stars/codes-by-chetan/temp-chat?style=flat-square&color=2563eb) ![Forks](https://img.shields.io/github/forks/codes-by-chetan/temp-chat?style=flat-square&color=0ea5e9) [![Live Demo](https://img.shields.io/badge/Live-Demo-22c55e?style=flat-square)](https://temp-chat-nqzf.onrender.com/)

Fully **ephemeral real-time chat** — rooms and messages vanish the moment the last user leaves. No database, no logs, zero traces.

* Public & passkey-protected private rooms via Socket.IO
* WhatsApp-style contextual replies & emoji picker
* Mobile-first UI with dark/light themes

</td>
</tr>
<tr>
<td valign="top" width="50%">

### 🎵 [Bluedia](https://github.com/codes-by-chetan/bluedia)
![Stars](https://img.shields.io/github/stars/codes-by-chetan/bluedia?style=flat-square&color=7c3aed) ![Language](https://img.shields.io/badge/Python%20%7C%20GTK%203%20%7C%20BlueZ-1a1b27?style=flat-square)

Linux desktop **Bluetooth AVRCP media controller** with a native GTK interface and **Spotify integration**.

* Play, pause, skip, shuffle, repeat & progress tracking over BlueZ
* Fetches live track metadata & album art from Spotify

</td>
<td valign="top" width="50%">

### 🗄️ [GitDB](https://github.com/codes-by-chetan/GitDB)
![Language](https://img.shields.io/badge/TypeScript%20%7C%20Fastify%20%7C%20React-1a1b27?style=flat-square) ![AI Ready](https://img.shields.io/badge/AGENTS.md-AI%20Ready-7c3aed?style=flat-square)

Self-hosted, **GitHub-backed JSON document database** with TypeScript SDK (`@gitdb/client`, `@gitdb/schema`) and Admin control plane.

* BSON ObjectIds, schema validation & optimistic concurrency
* Zero external database dependencies — store data right in GitHub

</td>
</tr>
</table>

---

## 🧠 Tech Stack & Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=react%2Cnextjs%2Cangular%2Cts%2Ctailwind%2Cmaterialui%2Cnodejs%2Cexpress%2Cdotnet%2Cfastapi%2Cdjango&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=react%2Cnextjs%2Cangular%2Cts%2Ctailwind%2Cmaterialui%2Cnodejs%2Cexpress%2Cdotnet%2Cfastapi%2Cdjango&theme=light" />
    <img src="https://skillicons.dev/icons?i=react%2Cnextjs%2Cangular%2Cts%2Ctailwind%2Cmaterialui%2Cnodejs%2Cexpress%2Cdotnet%2Cfastapi%2Cdjango&theme=dark" alt="Frontend and Backend Stack" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=postgres%2Cmongodb%2Csqlite%2Cfirebase%2Cgit%2Cgithub%2Cgithubactions%2Cdocker%2Cazure%2Celectron%2Cvite%2Credux&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=postgres%2Cmongodb%2Csqlite%2Cfirebase%2Cgit%2Cgithub%2Cgithubactions%2Cdocker%2Cazure%2Celectron%2Cvite%2Credux&theme=light" />
    <img src="https://skillicons.dev/icons?i=postgres%2Cmongodb%2Csqlite%2Cfirebase%2Cgit%2Cgithub%2Cgithubactions%2Cdocker%2Cazure%2Celectron%2Cvite%2Credux&theme=dark" alt="Data, Tools and Platform Stack" />
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/shadcn%2Fui-1a1b27?style=flat-square&logo=shadcnui&logoColor=white" alt="shadcn/ui" />
  <img src="https://img.shields.io/badge/Socket.IO-1a1b27?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/WebSockets-4c1d95?style=flat-square" alt="WebSockets" />
  <img src="https://img.shields.io/badge/Nx%20%2F%20Monorepos-1a1b27?style=flat-square&logo=nx&logoColor=38bdf8" alt="Nx Monorepos" />
  <img src="https://img.shields.io/badge/Zustand-312e81?style=flat-square" alt="Zustand" />
  <img src="https://img.shields.io/badge/Zod-1a1b27?style=flat-square&logo=zod&logoColor=38bdf8" alt="Zod" />
  <img src="https://img.shields.io/badge/Playwright-166534?style=flat-square" alt="Playwright" />
  <img src="https://img.shields.io/badge/Puppeteer%20%2F%20CDP-1a1b27?style=flat-square&logo=puppeteer&logoColor=38bdf8" alt="Puppeteer and CDP" />
  <img src="https://img.shields.io/badge/Agentic%20AI-7c3aed?style=flat-square" alt="Agentic AI" />
</p>

<details>
  <summary><b>📋 Full stack breakdown (by category)</b></summary>
  <br />

  <table>
  <tr>
  <td valign="top" width="25%">

  **🎨 Frontend**
  * React / Next.js
  * Angular
  * TypeScript
  * Tailwind CSS
  * shadcn/ui
  * Material UI

  </td>
  <td valign="top" width="25%">

  **⚙️ Backend**
  * Node.js / Express.js
  * REST APIs
  * WebSockets / Socket.IO
  * Microservices
  * .NET / .NET Core
  * FastAPI / Django

  </td>
  <td valign="top" width="25%">

  **🗄️ Data**
  * PostgreSQL
  * MongoDB
  * SQLite
  * Firebase

  </td>
  <td valign="top" width="25%">

  **🛠️ Tools & Platform**
  * Git / GitHub Actions
  * Docker
  * Azure DevOps
  * Electron
  * Nx / Vite

  </td>
  </tr>
  </table>

  <table>
  <tr>
  <td valign="top" width="50%">

  **🧩 Architecture & State**
  * Zustand / Redux Toolkit / React Context
  * Zod / React Hook Form
  * Micro-Frontends / Module Federation
  * RBAC / Multi-Tenancy
  * Monorepos / Nx

  </td>
  <td valign="top" width="50%">

  **🤖 AI & Automation**
  * Agentic AI & LLM Integrations
  * AI-powered Developer Tools
  * Automation Workflows
  * Prompt & Agent Engineering
  * Browser Automation (Playwright / Puppeteer / CDP)

  </td>
  </tr>
  </table>

</details>

---

## 📊 GitHub Activity & Late-Night Coding

<p align="center">
  <img src="https://raw.githubusercontent.com/codes-by-chetan/codes-by-chetan/main/profile-summary-card-output/tokyonight/0-profile-details.svg" width="98%" alt="Profile Details" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/codes-by-chetan/codes-by-chetan/main/profile-summary-card-output/tokyonight/3-stats.svg" width="48%" alt="GitHub Stats" />
  <img src="https://raw.githubusercontent.com/codes-by-chetan/codes-by-chetan/main/profile-summary-card-output/tokyonight/4-productive-time.svg" width="48%" alt="Productive Time (IST)" />
</p>

<p align="center">
  <a href="https://git.io/streak-stats">
    <img src="https://streak-stats.demolab.com/?user=codes-by-chetan&theme=tokyonight&hide_border=true&ring=bb9af7&fire=7aa2f7&currStreakLabel=bb9af7" alt="GitHub Streak" />
  </a>
</p>

---

## 📦 Published npm Packages

| Package | Description | Version | Downloads |
| :--- | :--- | :---: | :---: |
| [`app-manager-edge-worker`](https://www.npmjs.com/package/app-manager-edge-worker) | Distributed scraper edge worker for Apps Manager | ![Version](https://img.shields.io/npm/v/app-manager-edge-worker?style=flat-square&color=2563eb&label=) | ![Downloads](https://img.shields.io/npm/dt/app-manager-edge-worker?style=flat-square&color=7c3aed&label=) |
| [`@gitdb/client`](https://www.npmjs.com/package/@gitdb/client) | TypeScript/JS HTTP client for GitDB server | ![Version](https://img.shields.io/npm/v/@gitdb/client?style=flat-square&color=2563eb&label=) | ![Downloads](https://img.shields.io/npm/dt/@gitdb/client?style=flat-square&color=7c3aed&label=) |
| [`@gitdb/schema`](https://www.npmjs.com/package/@gitdb/schema) | Schema validation, ObjectId & path utilities for GitDB | ![Version](https://img.shields.io/npm/v/@gitdb/schema?style=flat-square&color=2563eb&label=) | ![Downloads](https://img.shields.io/npm/dt/@gitdb/schema?style=flat-square&color=7c3aed&label=) |
| [`apps-manager-sdk`](https://www.npmjs.com/package/apps-manager-sdk) | Offline Ed25519 licensing client SDK for Electron & Node.js | ![Version](https://img.shields.io/npm/v/apps-manager-sdk?style=flat-square&color=2563eb&label=) | ![Downloads](https://img.shields.io/npm/dt/apps-manager-sdk?style=flat-square&color=7c3aed&label=) |
| [`cm-text_editor`](https://www.npmjs.com/package/cm-text_editor) | Customizable rich text editor for Angular | ![Version](https://img.shields.io/npm/v/cm-text_editor?style=flat-square&color=2563eb&label=) | ![Downloads](https://img.shields.io/npm/dt/cm-text_editor?style=flat-square&color=7c3aed&label=) |

---

## 🛠️ Focus & Direction

* **What I Care About:** `Scalable Architecture` · `Clean Code` · `Performance` · `Developer Experience` · `Real-Time Systems` · `Automation` · `Open Source`
* **Currently Exploring:** `Distributed Systems` · `Advanced System Design` · `Agentic AI` · `AI Developer Tools` · `High-Performance Backends` · `Desktop Software Architecture`

---

## 🎮 Beyond the Code

🎧 **Phonk / Funk** is basically part of my development environment.

🛠️ I enjoy building **tools and systems**, not just applications — especially when they automate something annoying or solve a real-world problem.

⚙️ I'm fascinated by **protocols, real-time communication, system internals, browser automation, and performance**.

🌙 A suspicious amount of my best code gets written late at night.

---

## 🕹️ Arcade Contribution Grid

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/codes-by-chetan/codes-by-chetan/output/galaga-contribution-graph-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/codes-by-chetan/codes-by-chetan/output/galaga-contribution-graph.svg" />
    <img alt="Galaga contribution graph" src="https://raw.githubusercontent.com/codes-by-chetan/codes-by-chetan/output/galaga-contribution-graph-dark.svg" width="100%" />
  </picture>
  <br />
  <sub>🚀 <b>Galaga Mode</b> — a fighter ship blasting through my live GitHub contribution grid, auto-updated daily via GitHub Actions.</sub>
</p>

<details>
  <summary><b>👻 Bonus: Play Pac-Man on my contribution grid</b></summary>
  <br />
  <p align="center">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/codes-by-chetan/codes-by-chetan/output/pacman-contribution-graph-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/codes-by-chetan/codes-by-chetan/output/pacman-contribution-graph.svg" />
      <img alt="Pac-Man contribution graph" src="https://raw.githubusercontent.com/codes-by-chetan/codes-by-chetan/output/pacman-contribution-graph-dark.svg" width="100%" />
    </picture>
  </p>
</details>

---

## 📫 Let's Connect

<p align="center">
  Always open to <b>collaboration, open-source contributions, interesting projects, and tech discussions</b>.
</p>

<p align="center">
  <a href="mailto:chetanmohite2128@gmail.com">
    <img src="https://img.shields.io/badge/Email-chetanmohite2128%40gmail.com-7c3aed?style=for-the-badge&logo=gmail&logoColor=white&labelColor=1a1b27" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/chetan-mohite-0703b5288/">
    <img src="https://img.shields.io/badge/LinkedIn-Chetan%20Mohite-0a66c2?style=for-the-badge&labelColor=1a1b27" alt="LinkedIn" />
  </a>
  <a href="https://www.instagram.com/chetan_p_mohite/">
    <img src="https://img.shields.io/badge/Instagram-%40chetan__p__mohite-db2777?style=for-the-badge&logo=instagram&logoColor=white&labelColor=1a1b27" alt="Instagram" />
  </a>
</p>

<p align="center">
  ⭐ <b>Check out my pinned repositories below to see what I'm building.</b>
</p>

<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,55:4c1d95,100:1a1b27&height=100&section=footer" alt="Footer Wave" />
</div>
