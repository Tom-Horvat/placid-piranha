# Phase 1 — Core Planning (MVP)

**Platform:** Android only  
**Account required:** No  
**Community features:** No  
**Plant identification:** No  
**LLM fallback:** No  
**Web:** No  

---

## Goal

A user can describe their growing situation at any level of detail and receive a concrete, actionable planting plan with generated schedules and weather-aware alerts. The app meets the user where they are — not where the app wants them to be.

---

## Entry Points

All three paths below feed the same data model. Onboarding determines how much context is collected upfront. Users can always add detail later.

### Path A — "I want to start a garden"
User has intent but no existing setup.
1. Location (grid-snapped, privacy-explained on this screen)
2. Available space type(s): containers / raised beds / in-ground / indoor
3. Interest area: food / herbs / flowers / mixed
4. Current date is used to determine season
5. → App suggests what is appropriate to plant now or plan for, filtered by zone and space type

### Path B — "I have seeds/containers, what do I do?"
User has resources but needs direction.
1. Location
2. What spaces do you have? (type, rough size, orientation)
3. What seeds or plants do you already have? (search/select from database)
4. → App plans around those resources: schedules, companions, clashes, what's missing

### Path C — "I have a garden I want to manage"
User has an established setup and wants tracking/scheduling.
1. Location
2. Add spaces with full detail (type, size, orientation, sun exposure)
3. Add existing plants with current stage (seeded/seedling/established/harvesting)
4. Optionally: sow date or transplant date if known
5. → App calculates where each plant should be now, generates remaining schedule from current stage

All paths land on the same **Dashboard** after onboarding. Incomplete data is fine — the app surfaces what it can determine and prompts for more detail progressively, never as a blocker.

---

## Data Model

### Location
```
gridLat:          Double        // rounded to 2dp (~1km cell)
gridLon:          Double        // rounded to 2dp
displayName:      String        // user-provided label, e.g. "Denver, CO"
hardinessZone:    String        // USDA zone, looked up from grid coordinates
lastFrostDate:    MonthDay      // average, from zone lookup
firstFrostDate:   MonthDay      // average, from zone lookup
```
> Exact coordinates are never stored or transmitted. Grid-snapped on device before any network call.

### GrowingSpace
```
id:               UUID
name:             String        // user-defined, e.g. "South balcony pots"
type:             Enum          // CONTAINER | RAISED_BED | IN_GROUND | INDOOR
orientation:      Enum          // N | NE | E | SE | S | SW | W | NW | UNKNOWN
sunExposure:      Enum          // FULL_SUN | PARTIAL_SUN | PARTIAL_SHADE | FULL_SHADE
notes:            String?
createdAt:        Instant
```

### PlantEntry
```
id:               UUID
spaceId:          UUID
plantDbId:        String        // reference to plant database record
customName:       String?       // override display name
stage:            Enum          // PLANNED | SEEDED | GERMINATED | TRANSPLANTED |
                                // ESTABLISHED | HARVESTING | DONE
sowDate:          LocalDate?
transplantDate:   LocalDate?
firstHarvestDate: LocalDate?
containerSizeL:   Int?          // litres, optional
soilMix:          String?       // free text, stored for reference
notes:            String?
```

### ScheduleEvent
```
id:               UUID
plantEntryId:     UUID
type:             Enum          // SOW | THIN | TRANSPLANT | FIRST_HARVEST |
                                // LAST_HARVEST | WATER | PROTECT_FROST
dueDate:          LocalDate
completed:        Boolean
completedAt:      Instant?
notes:            String?
```

### WeatherCache
```
gridLat:          Double
gridLon:          Double
fetchedAt:        Instant
currentTempC:     Float
forecastJson:     String        // raw 7-day forecast, stored locally
lastFrostSeen:    LocalDate?
```

### Alert
```
id:               UUID
spaceId:          UUID?         // null = applies to all spaces
type:             Enum          // FROST_RISK | HEAT_STRESS | WATERING_DUE | ACTION_DUE
message:          String
severity:         Enum          // INFO | WARNING | URGENT
triggeredAt:      Instant
dismissedAt:      Instant?
```

---

## Plant Database

Seeded from [OpenFarm](https://github.com/openfarmcc/OpenFarm) (CC-BY-SA), manually curated and validated for Phase 1.

**Phase 1 scope:** ~150 plants — common vegetables, herbs, and popular annuals. Quality over quantity: every included plant has complete, validated data across all required fields.

**Fields per plant:**
```
id:                   String        // slug, e.g. "solanum-lycopersicum"
commonNames:          List<String>
scientificName:       String
description:          String        // brief, practical
category:             Enum          // VEGETABLE | HERB | FRUIT | FLOWER | OTHER
sunRequirement:       Enum          // FULL_SUN | PARTIAL_SUN | PARTIAL_SHADE | FULL_SHADE
waterRequirement:     Enum          // LOW | MODERATE | HIGH
minTempC:             Int           // cold tolerance
maxTempC:             Int           // heat tolerance
frostTolerant:        Boolean
daysToGermination:    IntRange      // e.g. 7..14
daysToTransplant:     Int?          // null if direct-sow only
daysToHarvest:        IntRange      // from transplant (or from direct sow if applicable)
directSowOk:          Boolean
indoorStartWeeks:     Int?          // weeks before last frost to start indoors
containerSuitable:    Boolean
minContainerL:        Int?          // minimum container size in litres
companions:           List<String>  // plant IDs
antagonists:          List<String>  // plant IDs
commonPests:          List<String>  // e.g. ["aphids", "whitefly"]
commonDiseases:       List<String>  // e.g. ["powdery_mildew", "blight"]
hardinessZones:       List<String>  // suitable USDA zones
successionIntervalDays: Int?        // for succession planting, if applicable
```

The database ships as a bundled SQLite file. It is versioned and can be updated independently of app releases (Phase 2 mechanism: delta updates via backend).

---

## Schedule Generation

**Inputs:** PlantEntry + plant database record + location (frost dates) + current date  
**Output:** list of ScheduleEvent records

### Algorithm

```
1. Determine sow method:
   - If indoorStartWeeks set AND space is INDOOR or user has indoor space:
       sowDate = lastFrostDate - indoorStartWeeks weeks
   - If directSowOk:
       sowDate = lastFrostDate (for frost-sensitive) or lastFrostDate - 2 weeks (for frost-tolerant)

2. Calculate milestone dates:
   - germinationDate     = sowDate + daysToGermination.midpoint
   - transplantReadyDate = sowDate + daysToTransplant (if applicable)
   - outdoorDate         = max(transplantReadyDate, lastFrostDate) for frost-sensitive plants
   - firstHarvestDate    = outdoorDate (or directSowDate) + daysToHarvest.min
   - lastHarvestDate     = firstFrostDate (or firstHarvestDate + 30 days, whichever is earlier)

3. If user has already set a stage:
   - Infer dates backwards/forwards from that stage and any known dates
   - Generate only remaining events

4. Create ScheduleEvent records for each milestone

5. Flag conflicts:
   - Transplant date falls after first frost → warn
   - Harvest window < 2 weeks → warn (late start)
   - Container too small for plant → warn at add time, not schedule time
```

### Watering Events
Basic cadence from `waterRequirement` + space type:
- HIGH + CONTAINER → every 1–2 days in summer, every 2–3 days otherwise
- MODERATE + CONTAINER → every 2–3 days
- LOW + CONTAINER → every 4–7 days
- IN_GROUND / RAISED_BED → reduce by ~30% (better moisture retention)
- Adjusted contextually when weather cache shows recent rainfall (future: precipitation data)

Watering events are generated as a rolling 14-day window, regenerated on each weather refresh.

---

## Companion & Clash Analysis

Displayed in two places:
1. **Add Plant screen**: before the user confirms, show which existing plants in the target space are good/neutral/bad companions
2. **Space Detail screen**: passive indicator if any active antagonist pairs exist in the space

Visual treatment:
- Green chip: good companion (with brief reason if available in database)
- Yellow chip: neutral
- Red chip: antagonist (with brief reason — e.g. "tomatoes inhibit fennel growth")

No blocking — the user can plant antagonists if they choose. The app informs, it does not prevent.

---

## Weather Integration

**Provider:** [Open-Meteo](https://open-meteo.com/) — free, open-source, no API key  
**Privacy:** queries use grid-snapped coordinates; user IP is behind own backend proxy

### On Launch / Location Set
- Fetch current conditions + 7-day hourly forecast
- Calculate average frost dates from Open-Meteo's climate API (historical data available)
- Store in WeatherCache

### Refresh
- On app foreground: if cache is older than 6 hours
- Background: every 6 hours (Android WorkManager)
- Offline: app functions fully on cached data

### Alert Triggers
| Condition | Threshold | Severity |
|---|---|---|
| Forecast min temp < 2°C (35°F) | outdoor spaces only | WARNING or URGENT |
| Forecast min temp < 0°C (32°F) | outdoor spaces only | URGENT |
| Current temp > plant's maxTempC | per-plant check | WARNING |
| No watering event completed, soil type dry, no recent rain | CONTAINER spaces | INFO |

---

## Notifications

**Local only** — no push infrastructure, no server involvement, no account required.

| Notification | Trigger | Default time |
|---|---|---|
| Morning digest | Daily, if any events due today or tomorrow | 8:00 AM |
| Frost warning | Forecast min < 2°C within 24h | 7:00 PM (prior evening) |
| Overdue action | ScheduleEvent.dueDate is 2+ days past, not completed | 9:00 AM |

User can disable any category independently in Settings. No notification is sent without the user granting permission.

---

## Screens

### Onboarding (first launch only)
- Entry point selection (Path A / B / C) — presented without those labels, as plain questions
- Location setup with explicit privacy explanation before any permission request
- Minimum 2-step, maximum 5-step flow depending on path
- Skippable after location — user can complete setup later

### Dashboard
- Weather summary for user's location (current + frost risk if applicable)
- "Today" action list: ScheduleEvents due today or overdue
- "This week" preview: next 7 days of events
- Active alerts (dismissible)
- Quick-add button: "Add a plant" or "Add a space"

### My Spaces
- List of GrowingSpaces with thumbnail summary (plant count, next action)
- Tap → Space Detail

### Space Detail
- Plants in this space (card per PlantEntry)
- Per-plant: current stage, next scheduled event, companion/clash indicators
- Add plant to this space
- Edit space

### Add / Search Plant
- Search by common name or type (vegetable, herb, flower)
- Filter: zone-appropriate, container-suitable (if adding to a container space)
- Plant card: key facts (sun, water, container min size, days to harvest range)
- Companion preview: "Works well with X and Y already in this space"
- Clash preview: "Conflicts with Z already in this space" (if applicable)
- Confirm → stage selection → schedule generated

### Plant Detail
- Full plant info from database
- This plant's generated schedule in its space
- Stage tracker (user can update stage, which adjusts remaining schedule)
- Notes field
- Mark events as complete

### Schedule / Calendar
- Simple list view grouped by week
- All upcoming events across all spaces
- Tap event → jump to Plant Detail
- Filter by space

### Settings
- Location (edit, re-snap)
- Notification preferences (per type, time)
- App info, open-source notice, license
- Export data (JSON — user's own data, always available)

---

## Explicit Exclusions (Phase 1)

The following are confirmed out of scope for Phase 1. They are listed to prevent scope creep during development.

- Account creation or login
- Backend sync
- Community features of any kind
- Plant identification (camera)
- LLM fallback
- Supplier / nursery directory
- Sensor or weather station integration
- Succession planting automation (user can add manually)
- Soil amendment recommendations
- iOS
- Web
- Offline database updates (database ships bundled, updates require app update in Phase 1)
- Sharing / export beyond JSON data dump

---

## Resolved Decisions

### 1. Hardiness Zone Lookup
Ship a pre-computed raster grid derived from USDA Plant Hardiness Zone Map data. The full North America grid at 0.1° resolution (~10km) is approximately 550KB uncompressed / ~150–200KB compressed — stored as a flat binary lookup table in the app bundle. Zone lookup is O(1): `zone = grid[roundLat][roundLon]`. No network call required after install. The ~10km resolution is sufficient given coordinates are already privacy-snapped to ~1km.

### 2. Frost Date Sources
Fetch from both NOAA Climate Normals (public domain, ~7,000 interpolated US stations) and Open-Meteo historical climate API (ERA5 reanalysis, better coverage in rural/mountainous areas) on first location set. Logic:
- If sources agree within ±7 days: use average, no UI needed
- If sources diverge beyond 7 days: show both, default to the more conservative pair (later last-frost / earlier first-frost), let user override
- Label the source in the UI wherever frost dates are displayed

### 3. OpenFarm Data Pipeline
OpenFarm data is licensed CC0 or CC-BY 4.0 (verify current LICENSE before release — both permit mirroring). Mirror the database on the project backend. Attribute OpenFarm in the app's data sources screen regardless of which license applies. Initial 150-plant dataset: scripted extraction from OpenFarm API with a manual review pass for data completeness and accuracy on the most common garden plants.

### 4. Precipitation in Watering Logic
Included in Phase 1. Open-Meteo already returns `precipitation_sum` in the forecast response — no additional API call needed. If `precipitation_sum > 5mm` in the past 24h or forecast next 12h, suppress or defer watering reminders for that space. Threshold is configurable per-plant water requirement (HIGH-water plants use a higher suppression threshold).

### 5. Units
- **Storage and calculations**: metric throughout (litres, °C, mm, cm)
- **Display**: locale-determined at the formatting layer only
  - US locale: gallons, °F, inches
  - All other locales: metric
- Implemented as a shared KMP `UnitFormatter` utility using `expect/actual` for platform locale detection. Never stored or calculated in imperial units.

## Open Questions (to resolve before build starts)

1. **OpenFarm data pipeline execution**: Scripted extraction (hitting their API) vs. using their bulk data export if available. Prefer bulk export to avoid rate-limiting during initial import.
2. **NOAA Climate Normals access**: Confirm the current endpoint and data format for programmatic frost date lookup. NOAA has changed APIs before.

---

## Success Criteria for Phase 1

Phase 1 is complete when a user can:

1. Set their location (privacy-preserved) and see their hardiness zone and frost dates
2. Create at least one growing space of any type
3. Search for and add a plant to that space
4. See a generated schedule with concrete dates for that plant
5. Receive a frost alert when their forecast warrants it
6. Mark a schedule event as complete
7. View all upcoming events across their garden in one place

That is the bar. Nothing else ships until those seven things work correctly.
