<div align="center">

<a href="https://intitech.dev">
  <img src="./assets/hero-banner.svg" alt="Abdulawwal Intisor — INTITECH Systems Engineer" width="100%" />
</a>

<p>
  <a href="https://intitech.dev"><img src="https://img.shields.io/badge/PORTFOLIO-intitech.dev-09090b?style=flat-square&labelColor=18181b" alt="Portfolio" /></a>
  <a href="https://zikfash.com"><img src="https://img.shields.io/badge/ZIKFASH-zikfash.com-09090b?style=flat-square&labelColor=18181b" alt="ZikFash" /></a>
  <a href="https://viidii.app"><img src="https://img.shields.io/badge/VIIDII-viidii.app-09090b?style=flat-square&labelColor=18181b" alt="VIIDII" /></a>
  <a href="https://iweoja.intitech.dev"><img src="https://img.shields.io/badge/IWE_OJA-live-09090b?style=flat-square&labelColor=18181b" alt="Iwe Oja" /></a>
  <a href="https://ojaprices.intitech.dev"><img src="https://img.shields.io/badge/ELONI-live-09090b?style=flat-square&labelColor=18181b" alt="Eloni" /></a>
  <a href="https://www.linkedin.com/in/intitechdev/"><img src="https://img.shields.io/badge/LINKEDIN-intitechdev-09090b?style=flat-square&labelColor=18181b" alt="LinkedIn" /></a>
  <a href="https://x.com/intitechdev"><img src="https://img.shields.io/badge/X-@intitechdev-09090b?style=flat-square&labelColor=18181b" alt="X" /></a>
</p>

</div>

---

### How I Build

<p align="center">
  <img src="./assets/architecture-strip.svg" alt="INTITECH Offline-First Write Path" width="100%" />
</p>

I build software for real constraints: **paper records, 2G networks, power cuts, and budget Android phones**. Every system starts on the device first, protects writes with idempotency and server-side RBAC, and leaves an auditable trail.

---

### Flagship Systems

<p align="center">
  <a href="https://intitech.dev/work/">
    <img src="./assets/projects-grid.svg" alt="Flagship Systems Card Deck" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://intitech.dev/work/zikfash.html"><strong>ZikFash</strong></a> (<code>zikfash.com</code>) &nbsp;·&nbsp;
  <a href="https://intitech.dev/work/viidii.html"><strong>VIIDII</strong></a> (<code>viidii.app</code>) &nbsp;·&nbsp;
  <a href="https://intitech.dev/work/sitepulse.html"><strong>SitePulse MEP</strong></a> &nbsp;·&nbsp;
  <a href="https://intitech.dev/work/iwe-oja.html"><strong>Iwe Oja</strong></a> (<code>iweoja.intitech.dev</code>) &nbsp;·&nbsp;
  <a href="https://intitech.dev/work/eloni.html"><strong>Eloni</strong></a> (<code>ojaprices.intitech.dev</code>) &nbsp;·&nbsp;
  <a href="https://intitech.dev/work/lendloop.html"><strong>LendLoop</strong></a>
</p>

---

### Connected Food-Commerce Flywheel

<p align="center">
  <img src="./assets/flywheel.svg" alt="Eloni to Iwe Oja to Kilanje Flywheel" width="100%" />
</p>

Instead of forcing traders into rigid SKU forms, **Eloni** tracks channel-separated commodity baselines, **Iwe Oja** captures informal supply through voice-first bookkeeping, and **Kilanje** turns household pantry stock into cookable meal plans.

---

### More Shipped Systems & Platforms

| System | Stack | What it does | Link |
| :--- | :--- | :--- | :--- |
| **Kilanje** | Flutter / RN · `.NET` · OCR | Household pantry & meal-planning OS with receipt OCR and expiry tracking | [`kilanje.intitech.dev`](https://kilanje.intitech.dev) |
| **AMSA Reporting** | Blazor Server · SQL Server · JWT | 4-tier institutional reporting state machine across 50+ units (2 weeks → 2 days) | [`Case study`](https://intitech.dev/work/amsa.html) |
| **Tazun** | `.NET` · CF Worker · SignalR | Music, lyrics & playback companion suite *(formerly Ujify/Alify)* | [`tazun.intitech.dev`](https://tazun.intitech.dev) |
| **OhunIslam** | `.NET` · Web | Islamic recording & audio streaming app | Internal |
| **ChatLasso** | Manifest V3 · TypeScript | Local-first AI chat → Markdown/JSON exporter (zero deps, zero network calls) | [`Case study`](https://intitech.dev/work/chatlasso.html) |
| **SmallURL** | ASP.NET Minimal API · SQLite | Self-hosted URL router with deterministic Hashids and zero tracker tax | [`i.intitech.dev`](https://i.intitech.dev) |
| **Digitance** | Node · WebAuthn | Headless attendance verification engine | [`digitance.intitech.dev`](https://digitance.intitech.dev) |
| **PoultryGuardV1** | Python · CV | Computer vision monitoring for poultry farms | [`poultry.intitech.dev`](https://poultry.intitech.dev) |
| **MustaCreates** | Web · Cloudflare Pages | Offline-first creative brand & story studio PWA | [`musta.intitech.dev`](https://musta.intitech.dev) |
| **Owomida** | Web · Cloudflare Pages | Market & payment utility web app | [`owomida.intitech.dev`](https://owomida.intitech.dev) |

---

### Open Source Micro-Tools

| Repo | What it solves | Install / Run |
| :--- | :--- | :--- |
| [`wireframe`](https://github.com/intisor/wireframe) | 48-byte telemetry frames, CRC16, ring buffer, Modbus decoders & simulator | `pip install git+https://github.com/intisor/wireframe` |
| [`clip-to-file`](https://github.com/intisor/clip-to-file) | Turn large clipboard copies into a real file for AI chats | `dotnet publish src` |
| [`wa-format`](https://github.com/intisor/wa-format) | Markdown → WhatsApp dialect (`**bold**` & `# headings` fixed) | `npm i github:intisor/wa-format` |
| [`logical-day`](https://github.com/intisor/logical-day) | Timezone-safe grace windows, DST & exempt weekdays for streaks | `npm i github:intisor/logical-day` |
| [`politeness`](https://github.com/intisor/politeness) | Pacing policy for scripted actions (caps, quiet hours, dedupe) | `npm i github:intisor/politeness` |
| [`qr-label-sheet`](https://github.com/intisor/qr-label-sheet) | Print-exact mm-true SVG & byte-level A4 PDF QR labels | `npm i github:intisor/qr-label-sheet` |
| [`polyhaven-fetch`](https://github.com/intisor/polyhaven-fetch) | Pull CC0 glTF & PBR textures into `public/assets` in one command | `npx github:intisor/polyhaven-fetch` |
| [`woo-price-index`](https://github.com/intisor/woo-price-index) | Price benchmarks from public WooCommerce stores with FX fallback | `npx github:intisor/woo-price-index` |

---

### Stack

<p>
  <img src="https://img.shields.io/badge/C%23-18181b?style=flat-square" alt="C#" />
  <img src="https://img.shields.io/badge/.NET_10-18181b?style=flat-square" alt=".NET 10" />
  <img src="https://img.shields.io/badge/TypeScript-18181b?style=flat-square" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React_19-18181b?style=flat-square" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-18181b?style=flat-square" alt="Next.js" />
  <img src="https://img.shields.io/badge/Python-18181b?style=flat-square" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-18181b?style=flat-square" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-18181b?style=flat-square" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQL_Server-18181b?style=flat-square" alt="SQL Server" />
  <img src="https://img.shields.io/badge/SQLite_WAL-18181b?style=flat-square" alt="SQLite" />
  <img src="https://img.shields.io/badge/Flutter-18181b?style=flat-square" alt="Flutter" />
  <img src="https://img.shields.io/badge/Kotlin-18181b?style=flat-square" alt="Kotlin" />
  <img src="https://img.shields.io/badge/ESP32--S3-18181b?style=flat-square" alt="ESP32-S3" />
  <img src="https://img.shields.io/badge/Cloudflare-18181b?style=flat-square" alt="Cloudflare" />
  <img src="https://img.shields.io/badge/Docker-18181b?style=flat-square" alt="Docker" />
  <img src="https://img.shields.io/badge/Azure-18181b?style=flat-square" alt="Azure" />
  <img src="https://img.shields.io/badge/Fly.io-18181b?style=flat-square" alt="Fly.io" />
</p>

## Availability

<div align="center">
  <sub>
    Built in Akure, Nigeria (WAT · UTC+1) &nbsp;·&nbsp;
    <a href="https://intitech.dev/work/"><strong>Architecture Diagrams &amp; Case Studies →</strong></a> &nbsp;·&nbsp;
    <a href="https://intitech.dev/cv/"><strong>CV →</strong></a> &nbsp;·&nbsp;
    <a href="mailto:abdulawwalintisor777@gmail.com"><strong>Email →</strong></a>
  </sub>
</div>
