> **This project is archived and no longer maintained.** The final release is [v0.4.0](https://github.com/fpMiguel/watchwyrd/releases/tag/v0.4.0); the Docker image `ghcr.io/fpmiguel/watchwyrd:0.4.0` remains available for self-hosting.

<div align="center">

# 🔮 Watchwyrd

**AI-powered Stremio addon for movie & TV recommendations**

[![Build](https://github.com/fpMiguel/watchwyrd/actions/workflows/ci.yml/badge.svg)](https://github.com/fpMiguel/watchwyrd/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-22.19+-green.svg)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0+-blue.svg)](https://www.typescriptlang.org/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED.svg?logo=docker&logoColor=white)](https://docs.docker.com/)
[![Stremio](https://img.shields.io/badge/Stremio-addon-8A5DC8.svg?logo=stremio&logoColor=white)](https://www.stremio.com/)

[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](CODE_OF_CONDUCT.md)
[![Security Policy](https://img.shields.io/badge/Security-policy-blue.svg)](SECURITY.md)
[![Maintained](https://img.shields.io/badge/Maintained-no-red.svg)](https://github.com/fpMiguel/watchwyrd)

[![BYOK](https://img.shields.io/badge/BYOK-Bring%20Your%20Own%20Key-orange.svg)](#-privacy--security)
[![Gemini](https://img.shields.io/badge/Gemini-supported-4285F4.svg?logo=google&logoColor=white)](https://ai.google.dev/)
[![OpenAI](https://img.shields.io/badge/OpenAI-supported-412991.svg?logo=openai&logoColor=white)](https://openai.com/)
[![Perplexity](https://img.shields.io/badge/Perplexity-supported-1FB8CD.svg)](https://www.perplexity.ai/)

<img src="docs/assets/logo.png" alt="Watchwyrd Logo" width="180">

[Features](#-features) • [Quick Start](#-quick-start) • [Self-Hosting](#-self-hosting) • [Privacy](#-privacy--security) • [Contributing](#-contributing)

</div>

---

## Project status

This repository was archived on 2026-12-13. It is no longer maintained: issues, pull requests and security reports will not be handled. The final release v0.4.0 and its Docker image remain available, and the self-hosting instructions below still apply.

## ✨ Features

| Feature                        | Description                                                    |
| ------------------------------ | -------------------------------------------------------------- |
| 🧠 **AI-Powered**              | Choose from Google Gemini, Perplexity AI, or OpenAI GPT models |
| 🔍 **Natural Language Search** | Ask for anything: "90s sci-fi like Blade Runner"               |
| 🕐 **Context-Aware**           | Adapts to time of day, day of week, and weather                |
| 🎬 **Smart Catalogs**          | "For Now" (contextual) and "Discover" (diverse mix)            |
| 🔒 **Privacy-First**           | Your API key, encrypted config, no tracking                    |
| ⚡ **Fast**                    | 1-hour cache, connection pooling, parallel requests            |

All catalogs available for **Movies** and **TV Series**, with genre filtering in Stremio's Discover screen.

---

## 🚀 Quick Start

### 1. Get an API Key

| Provider          | Link                                                                 | Notes                     |
| ----------------- | -------------------------------------------------------------------- | ------------------------- |
| **Google Gemini** | [aistudio.google.com/apikey](https://aistudio.google.com/apikey)     | Free tier available       |
| **Perplexity AI** | [perplexity.ai/settings/api](https://www.perplexity.ai/settings/api) | Paid, includes web search |
| **OpenAI**        | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) | Paid, GPT-4o models       |

### 2. Configure & Install

1. Visit your Watchwyrd instance's `/configure` page
2. Enter your API key and preferences
3. Click **"Install in Stremio"**

---

## 🖥️ Self-Hosting

### Docker (Recommended)

```bash
git clone https://github.com/fpMiguel/watchwyrd.git
cd watchwyrd
docker-compose up -d
# Open http://localhost:7000/configure
```

### Node.js

```bash
git clone https://github.com/fpMiguel/watchwyrd.git
cd watchwyrd
npm install
npm run build
npm start
```

### Environment Variables

| Variable          | Default                 | Description                                                                             |
| ----------------- | ----------------------- | --------------------------------------------------------------------------------------- |
| `PORT`            | `7000`                  | Server port                                                                             |
| `BASE_URL`        | `http://localhost:7000` | Public URL (required for production)                                                    |
| `SECRET_KEY`      | _none (required)_       | Encryption key for config URLs (**required**; use a strong, 32+ character key)          |
| `ENCRYPTION_SALT` | _none (required)_       | Salt for key derivation (**required**; changing it invalidates existing encrypted URLs) |
| `LOG_LEVEL`       | `info`                  | `debug` / `info` / `warn` / `error`                                                     |

> ⚠️ **Required**: Both `SECRET_KEY` and `ENCRYPTION_SALT` must be set in all environments. The server will refuse to start without them. Changing `ENCRYPTION_SALT` will invalidate any previously generated encrypted config URLs.

> See [`.env.example`](.env.example) for the full list of optional variables (`HOST`, `CACHE_TTL`, `CACHE_MAX_SIZE`, `RATE_LIMIT_*`, provider keys, etc.).

---

## 🔒 Privacy & Security

**Trust Model:** Bring Your Own Key (BYOK) — your API keys are encrypted (AES-256-GCM) and stored only in your Stremio config URL. The server is fully stateless.

| Principle            | Implementation                       |
| -------------------- | ------------------------------------ |
| **Your API Key**     | Encrypted in addon URL, never stored |
| **No Tracking**      | No accounts, no analytics            |
| **Encrypted Config** | AES-256-GCM encryption               |
| **Stateless Server** | Nothing stored about users           |

### Third-Party Services

| Service                                                         | Data Sent                         | Purpose                                 |
| --------------------------------------------------------------- | --------------------------------- | --------------------------------------- |
| AI Providers (Gemini/OpenAI/Perplexity)                         | Preferences, time/weather context | Recommendations                         |
| [Cinemeta](https://v3-cinemeta.strem.io/)                       | Titles, years                     | IMDb ID resolution                      |
| [Open-Meteo](https://open-meteo.com/)                           | City coordinates                  | Weather context (optional)              |
| [OpenStreetMap Nominatim](https://nominatim.openstreetmap.org/) | Coordinates                       | Reverse geocoding (optional, on-demand) |
| [RatingPosterDB](https://ratingposterdb.com/)                   | IMDb IDs                          | Enhanced posters (optional)             |

**Not sent to AI**: IP address, watch history, personal info.

### Container Scanning

The production image is scanned with Trivy on every CI run (HIGH/CRITICAL gate). Run the exact same scan locally with `npm run scan:trivy` (requires Docker; policy in `.trivy.yaml`, scanner pinned in `scripts/trivy-scan.mjs`).

---

## FAQ

**Q: How do I install in Stremio?**

**A:** Open your Watchwyrd instance's `/configure` page, enter your preferences, then click **Install in Stremio**. Stremio opens with the addon URL (your encrypted config included) ready to add.

**Q: Do I need API keys?**

**A:** Yes — Watchwyrd follows a bring-your-own-key (BYOK) model. Add your own Gemini, Perplexity, or OpenAI key on the configure page; it stays encrypted in your addon URL and is never stored server-side.

**Q: Is it free / can I self-host?**

**A:** Yes. The addon itself is free and open source (MIT). Bring your own provider key (Gemini offers a free tier), then self-host with `docker-compose up -d` or `npm install && npm run build && npm start`.

**Q: How does it compare to Cinemeta?**

**A:** It complements Cinemeta rather than replacing it — Cinemeta resolves IMDb metadata while Watchwyrd generates AI recommendations on top, so it works as an alternative to static catalog browsing.

---

## 🛠️ Development

```bash
npm install          # Install dependencies
npm run dev          # Dev server with hot reload
npm test             # Run tests
npm run lint         # Lint code
npm run format       # Format code
npm run check        # Full check (typecheck + lint + format + tests)
npm run check:ci     # Full CI gate (check + audit) — also runs on pre-push
npm run audit        # Security audit (HIGH) — same gate CI runs
npm run scan:trivy   # Trivy image scan (requires Docker)
npm run build        # Production build
```

### Observability

| Endpoint           | Purpose                             |
| ------------------ | ----------------------------------- |
| `/health`          | Basic health, uptime, version       |
| `/health/live`     | Liveness probe                      |
| `/health/ready`    | Readiness probe (503 when degraded) |
| `/health/detailed` | Detailed metrics snapshot           |
| `/metrics`         | Metrics snapshot                    |

### Project Structure

```
src/
├── addon/       # Stremio manifest
├── cache/       # LRU cache with in-flight deduplication
├── catalog/     # Catalog generation
├── config/      # Zod schemas and environment validation
├── handlers/    # HTTP route handlers
├── middleware/  # Express middleware (rate limiting, security, etc.)
├── prompts/     # AI prompt builders
├── providers/   # AI providers (gemini, perplexity, openai)
├── schemas/     # AI response Zod schemas
├── services/    # External service clients (cinemeta, weather, rpdb)
├── signals/     # Request context (AbortSignal)
├── types/       # TypeScript types
├── utils/       # Utilities (crypto, http, logger)
└── web/         # Static assets (configure wizard CSS/JS)
```

---

## 🤝 Contributing

See [Contributing Guide](CONTRIBUTING.md) for bug reports, feature requests, development setup, and the PR process.

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md).

For security vulnerabilities, see the [Security Policy](SECURITY.md).

---

## 📝 License

[MIT License](LICENSE)

---

## 🙏 Acknowledgments

- [Stremio](https://www.stremio.com/) for the platform and [Cinemeta](https://v3-cinemeta.strem.io/) for metadata
- [Google Gemini](https://ai.google.dev/), [OpenAI](https://openai.com/), & [Perplexity](https://www.perplexity.ai/) for AI
- [Open-Meteo](https://open-meteo.com/) for free weather data
- [OpenStreetMap](https://www.openstreetmap.org/) for free geolocation services
- [RatingPosterDB](https://ratingposterdb.com/) for enhanced poster artwork
- Community addons [stremio-ai-search](https://github.com/PoLaKoSz/stremio-ai-search) & [stremio-ai-companion](https://github.com/PoLaKoSz/stremio-ai-companion) for inspiration

---

## ⚠️ Disclaimer

> **EXPERIMENTAL SOFTWARE — NO WARRANTY**
>
> This project is provided "AS IS" without warranty of any kind. By using this software:
>
> - You accept **all responsibility** for any API costs, issues, or damages
> - You acknowledge this is an **experiment**, not a production product
> - The authors accept **no liability** for any use or misuse of this software
> - This addon **only recommends content** — it does not provide, host, or stream any media
> - **You are solely responsible** for how you use recommendations and for complying with all applicable laws
> - This addon aggregates metadata from third-party sources — **data accuracy and availability are not guaranteed**
>
> This project does not promote, encourage, or facilitate any illegal activity.
