### Abdulawwal Intisor

**I build systems that keep working when the network, the budget, or the grid doesn't.**
.NET and TypeScript, shipped to real users in Nigeria — classrooms, plant rooms, storefronts,
and phone-only businesses. Most of it is private; the parts worth sharing are below.

<sub>[intitech.dev](https://intitech.dev) · [zikfash.com](https://zikfash.com) · [viidii.app](https://viidii.app)</sub>

---

## Flagship systems

**VIIDII / CIIVA** — live classroom infrastructure
Blazor Web App on .NET 10 with SignalR room hubs, EF Core persistence split into transient
presence versus durable attendance segments, and an audio path built for sub-50 kbps so
captions survive a bad connection. Ships as a PWA plus Google Meet and Microsoft Teams
add-ins that inject a roster drawer into an active call.

**SitePulse MEP** — offline-first MEP field operations
.NET 10 minimal APIs over SQLite WAL (or Postgres + TimescaleDB), idempotent UUIDv7 telemetry
sync, and a SignalR-fed Three.js plant-room twin. The field probe is an ESP32-S3 Modbus RTU
master emitting an exact 48-byte CRC16 BLE frame into a 10k-slot ring buffer; SLA reports are
signed on-device with ECDSA P-256 so a field engineer can produce a verifiable PDF with no
connectivity.

**KILANJE** — autonomous food and metabolic OS
Flutter client over a .NET 10 FastEndpoints API. A "culinary compiler" turns pantry state
into a cookable plan, backed by vector RAG over ingredient data, Open Food Facts hydration,
and an OSM radius search for rescuing stock that is about to expire.

**Zikfash** — bespoke fashion commerce with a WhatsApp operations agent
Supabase-backed PWA plus a Baileys agent that talks to tailors in human-paced bursts, reads
handwritten measurement cards with OCR, and runs scheduled briefings with exactly-once state
so a shop never gets the same message twice.

**Also shipped:** StreakKit (deterministic streak engine: IANA logical days, SHA-256 hash-chained
event verification, offline outbox, SDKs in TS/Kotlin/Flutter/RN) · Alify
([`ujify`](https://github.com/intisor/ujify), Spotify PKCE observer over an immutable SQLite
lyric ledger) · Digitance (WebAuthn passkeys, geofenced selfie attendance) · AMSA Nigeria
(.NET API for a national org hierarchy, plus a Blazor reporting system).

---

## Open source

Eight small tools, extracted from the work above, each with tests, CI and an `llms.txt` for
coding agents.

| Repo | What it solves | Get it |
| :--- | :--- | :--- |
| [`wireframe`](https://github.com/intisor/wireframe) | 48-byte telemetry frames, CRC16, ring buffer, Modbus decoders, device simulator | `pip install git+https://github.com/intisor/wireframe` |
| [`clip-to-file`](https://github.com/intisor/clip-to-file) | Large clipboard copies become a real file, so AI chats attach them instead of pasting them | `dotnet publish src` |
| [`wa-format`](https://github.com/intisor/wa-format) | Markdown → WhatsApp dialect. Fixes the `**bold**` and `# heading` that render literally | `npm i github:intisor/wa-format` |
| [`logical-day`](https://github.com/intisor/logical-day) | "Which day is it for this user?" — grace windows, DST, exempt weekdays | `npm i github:intisor/logical-day` |
| [`politeness`](https://github.com/intisor/politeness) | Pacing policy for scripted actions: caps, working hours, rest windows, dedupe | `npm i github:intisor/politeness` |
| [`qr-label-sheet`](https://github.com/intisor/qr-label-sheet) | Print-exact QR labels: mm-true SVG and A4 PDF written byte by byte | `npm i github:intisor/qr-label-sheet` |
| [`polyhaven-fetch`](https://github.com/intisor/polyhaven-fetch) | CC0 glTF and PBR textures into `public/assets` in one command | `npx github:intisor/polyhaven-fetch` |
| [`woo-price-index`](https://github.com/intisor/woo-price-index) | Price benchmarks from public WooCommerce stores, with FX fallback | `npx github:intisor/woo-price-index` |

<sub>Also public: [`MustaCreates`](https://github.com/intisor/MustaCreates) — an offline-first
story and animation studio that runs entirely in the browser, for one user's Android phone.</sub>

---

## Stack

**Backend** — C# / .NET 9–10 · ASP.NET Core · FastEndpoints · SignalR · EF Core · Dapper · NestJS · Express 5 · FastAPI

**Frontend** — TypeScript · React 19 · Vite · Tailwind v4 · Blazor · React Native

**Mobile & desktop** — Flutter / Dart · Kotlin + Compose · Windows C#

**Data** — SQL Server · PostgreSQL (Neon, TimescaleDB) · Supabase · SQLite WAL · MongoDB · Redis

**Embedded** — ESP32-S3 · FreeRTOS · Modbus RTU / RS485 · BLE 5.0 · ESP-IDF / PlatformIO

**AI** — Gemini · OpenRouter · Groq · Ollama (BYOK) · embeddings and RAG · on-device vision

**Infra** — Azure · Docker Compose · GitHub Actions · Fly.io

---

<sub>**[intitech.dev](https://intitech.dev)** — built in Nigeria. Every repository carries the
same credit in its README, package metadata and `llms.txt`.</sub>
