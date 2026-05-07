# [PROJECT NAME]

> A privacy-first, open-source community platform for home and hobby gardeners.

---

## What This Is

[PROJECT NAME] is a mobile-first application (Android/iOS, secondary web) that helps home gardeners plan, manage, and improve their growing spaces — whether that means a single windowsill pot, a balcony container setup, raised beds, or a full backyard plot.

It is not a social network. It is a practical tool with a community knowledge layer: hyper-local conditions reporting, a user-contributed directory of local suppliers, and a shared plant knowledge base — all without exploiting the data of people sharing information about their homes.

---

## Core Values

These are non-negotiable constraints that shape every feature and architecture decision:

- **Privacy by design.** The app works fully offline. An account is never required for core features. Precise location is never stored or transmitted — by anyone, including the backend. Community contributions are anonymized and aggregated before leaving the device.
- **Local-first.** Garden data belongs to the user and lives on their device. The server is optional infrastructure for sync and community features, not a requirement.
- **Non-exploitative monetization.** No dark patterns, no subscription traps, no artificial feature crippling. The free tier is genuinely useful. Paid tiers expand capacity. A lifetime purchase option is available.
- **Open source.** The full codebase — client and backend — is publicly available. The backend is self-hostable. We will never sell the project.
- **Community over commerce.** Affiliate and referral features surface local independent suppliers first. National chains are not prioritized. Community-contributed listings appear alongside or above paid placements.

---

## Full Feature Vision

### Garden Planning
- Support for multiple growing space types: containers/pots, raised beds/plots, in-ground patches, indoor spaces
- Container-appropriate plant selection (size, root depth, companion planting)
- Visual layout planning per space
- Indoor vs. outdoor environment distinction with different care logic

### Plant Management
- Curated database of ~400–600 common garden plants seeded from OpenFarm (CC-BY-SA)
- Structured data per plant: scientific/common names, growing requirements (sun, water, soil, temperature), companions, known pests and diseases
- User plant library with per-instance tracking (this specific tomato, in this specific pot)

### Scheduling & Alerts
- Seeding, transplanting, and harvesting schedules generated from plant data + local conditions
- Succession planting planner
- Watering schedules per container/space
- Frost, heat, wind, and precipitation alerts calibrated to the user's microclimate
- USDA hardiness zone integration

### Weather & Environment
- Weather data via Open-Meteo (free, open-source, self-hostable, no API key required)
- Location stored only as a ~5km grid cell — sufficient for weather, insufficient to identify a home
- Indoor growing spaces use manually entered conditions, not GPS
- Historical weather context for planning (last frost dates, seasonal averages)

### Community Layer (Phase 3+)
- Hyper-local conditions reporting: first/last frost observations, pest pressure, heat events
- Personal weather station integration (Ecowitt, Davis, Ambient Weather, Weather Underground PWS network)
- Soil sensor and irrigator integration (open protocols preferred)
- Community-contributed plant growing guides, variety notes, and local adaptations
- Pest and disease geotagged reports with configurable resolution (never exact)
- Preservation, produce, and DIY tips contributed and tagged to growing context
- All community data aggregated to a grid cell with minimum contributor thresholds before display (privacy protection for sparse areas)

### Plant Identification (Phase 3+)
- On-device TensorFlow Lite classifier for ~300 most common garden plants (no API, fully offline)
- Disease detection via CropNet (Google, open, TFLite-compatible) for major crops
- PlantNet API fallback only for low-confidence or unknown plants (free tier: 500 req/day)
- Community photo contributions to improve on-device model accuracy over time
- Cloud API queries are a last resort, not the default

### Local Supplier Directory
- Base layer: OpenStreetMap `shop=garden_centre` and `landuse=plant_nursery` data via Overpass API (free, self-hostable)
- Community-contributed listings: local nurseries, seed libraries, seed swaps, farmers markets, community gardens
- Affiliate/referral integration where suppliers have programs — local-first, no national chain preference bias
- Gap coverage by users, not by paid placement

---

## Architecture

### Recommendation Engine

The app uses a layered approach to recommendations:

1. **Primary — rule/database-driven**: All schedules, companion analysis, alerts, and plant advice are generated from the curated plant database and deterministic algorithms. Works fully offline, no cost, no latency.
2. **Fallback — LLM-assisted**: When the rule engine cannot answer a user's question adequately, the user can escalate to an LLM query. The app sends relevant garden context (zone, space type, plant list, the question) — never precise location or identity. LLM queries are quota-gated on the free tier (the cost is real); Garden+ tier has unlimited queries.
3. **Feedback loop**: LLM fallback queries (anonymized) signal gaps in the database. High-frequency fallback topics drive database improvements and reduce future LLM dependency.

LLM fallback is a Phase 2+ feature. Phase 1 is rule-driven only.

See [docs/infrastructure.md](./docs/infrastructure.md) for the full server setup, network topology, environment mapping, and CI/CD pipeline.

### Guiding Principles
- **Local-first:** SQLite on device (SQLDelight, KMP-compatible) is the source of truth. Server sync is opt-in.
- **Privacy by architecture:** The server never receives precise GPS coordinates. Location is grid-snapped on-device before any network call.
- **Self-hosted backend:** Runs on hardware owned and controlled by the maintainer. No cloud vendor dependency for core operation.
- **Open protocols:** Where hardware integrations exist (weather stations, sensors), open protocols and community-supported APIs are preferred over proprietary vendor SDKs.

### Tech Stack

| Layer | Technology | Rationale |
|---|---|---|
| Android | Kotlin + Compose Multiplatform | Native, KMP-shared UI |
| iOS | Kotlin + Compose Multiplatform (stable, v1.8+) | Single codebase with Android |
| Web | Compose Multiplatform (Beta, WebAssembly) | Secondary priority, same codebase |
| Backend | Ktor (Kotlin, JVM) | Shares business logic modules with clients via KMP |
| Shared logic | Kotlin Multiplatform | Models, scheduling, validation, sync logic |
| Local storage | SQLDelight | KMP-native, type-safe SQL |
| Weather | Open-Meteo | Free, open-source, self-hostable, no key required |
| Plant database | OpenFarm (seeded) + community | Open data, CC-BY-SA |
| Plant ID (phase 3) | TFLite on-device + PlantNet fallback | Offline-first, API as last resort |
| Maps / suppliers | OpenStreetMap + Overpass API | Free, self-hostable, no vendor lock-in |

### Privacy Data Flow

```
User's device
├── Garden data          → local SQLite only (never synced without opt-in)
├── Location             → grid-snapped on device to ~5km cell
│                          → used only for weather queries and zone lookup
│                          → never stored on server
├── Weather queries      → device → own backend → Open-Meteo
│                          (third party never sees user IP or identity)
└── Community contributions
    ├── Clipped to grid cell on device
    ├── User identifier stripped before transmission
    ├── Server stores: grid cell + observation + timestamp only
    └── Displayed only when cell has minimum N contributors
```

---

## Monetization

The project is open-source and self-hostable. The hosted application uses a capacity-based tier model.

| Tier | Growing Spaces | Plants Tracked | Schedules | Price |
|---|---|---|---|---|
| Free | 3 | 20 | Basic | $0 — always |
| Garden+ | Unlimited | Unlimited | Advanced + alerts | ~$3–4/month or ~$25/year |
| Lifetime | Unlimited | Unlimited | Everything | ~$50–70 one-time |

**Principles:**
- The free tier is genuinely useful, not a trial
- No features related to privacy, data export, or account deletion are ever paywalled
- Lifetime purchase is a permanent option — a signal against subscription lock-in
- Community contribution benefits: meaningful contributors receive tier discounts (exact mechanics TBD)
- Affiliate revenue is supplemental, never editorial — it does not influence what the app recommends

**Sustainability goal:** Cover operating costs first. Income replacement is a longer-term aim dependent on user base growth, explored via open-core hosted tier and contextual affiliate revenue before any other mechanism.

---

## Market Context

- Home gardening market: ~$14.9B globally (2024), projected $26.47B by 2034
- Plant care apps segment: ~$210M (2024), growing at 17.5% CAGR to ~$760M by 2033
- Vegetable garden planner software: ~$153M (2025)
- No dominant open-source, privacy-first, community-first player exists in this space
- Closest commercial competitors (GrowVeg, Planta, PictureThis) are closed, cloud-dependent, and subscription-gated — GrowVeg was acquired by Epic Gardening in Oct 2025, signaling commercial validation of the space
- Key differentiators: open-source, local-first, privacy-by-design, hyper-local community layer, non-exploitative model

---

## Roadmap

### Phase 1 — Core Planning (MVP)
*Android only. No community. No plant ID. No account required.*

Flexible onboarding (three entry points depending on user's starting point) → rule/database-driven planting plan, schedule generation, companion/clash analysis, Open-Meteo weather integration, frost and heat alerts, local notifications.

See [PHASE1.md](./PHASE1.md) for full specification.

### Phase 2 — Cross-Platform + Plant Database
*iOS via KMP. Structured plant database. Alerts. Optional account + sync.*

TBD.

### Phase 3 — Community + Plant ID
*Community contributions. Weather station integration. On-device plant ID. Local supplier directory. Web (beta).*

TBD.

---

## Contributing

*Contributing guidelines TBD once Phase 1 scope is defined.*

The project is built in public from day one. Community input on plant data, local knowledge, and UX is welcome before code contributions are formalized.

---

## License

TBD. Intended to be a copyleft license (AGPL-3.0 or similar) to ensure that hosted forks remain open. The exact license will be confirmed before the first public release.

---

## Project Status

Pre-development. Phase 1 scope in progress.
