# Typhoon Data: Sources, Processing & Tools

**Spotlight / VnExpress — Technical Handover Guide**

---

## 1. Overview

Typhoon coverage at Spotlight relies on three distinct types of data, each from a different source and serving a different editorial purpose:

| Type | What it answers | Source | Update frequency |
|---|---|---|---|
| Real-time track | Where is the storm right now, where is it going? | JTWC / JMA | Every 3–6 hours during active storm |
| Historical statistics | How often has Vietnam been hit? Which provinces? | IBTrACS (NOAA) | Once per season |
| Rainfall anomaly | Is this storm bringing unusual rain compared to normal? | NASA POWER | Once per event |

Each is covered in a section below.

---

## 2. Real-Time Track Data

### 2.1 Primary source: JTWC

The **Joint Typhoon Warning Center** (US Navy/Air Force) is the authoritative source for Western Pacific tropical cyclone warnings. It publishes data in two formats:

**A. RSS feed** — lists all currently active storms:
```
https://www.metoc.navy.mil/jtwc/rss/jtwc.rss
```
Parse this first to discover what storms are active. Each entry contains a storm number and basin code (e.g. `09W` = 9th storm of the year, Western Pacific).

**B. Text warning** — detailed position + 5-day forecast for each storm:
```
https://www.metoc.navy.mil/jtwc/products/wp{NN}{YYYY}.txt
```
Example: `wp092024.txt` for storm 09W in 2024.

The text warning contains:
- Current position (`POSITION: 15.2N 118.5E`)
- Maximum sustained winds in knots (`MAX SUSTAINED WINDS: 65 KT`)
- Minimum sea level pressure (`MIN SEA LEVEL PRESSURE: 970 MB`)
- Forecast positions at TAU 12, 24, 36, 48, 72, 96, 120 hours

**C. KMZ file** — a Google Earth file with the same data in visual format:
```
https://www.metoc.navy.mil/jtwc/products/wp{NN}{YYYY}.kmz
```
This includes forecast track points, wind radii polygons (34/50/64 kt circles), and best-track history.

**Which format to use:**
- For automated/scheduled updates → use the **text warning** (faster to parse, no unzip needed)
- For one-off event coverage → use the **KMZ** (richer data, includes wind radii)

### 2.2 Fallback source: JMA

When JTWC data is unavailable (weekend gaps, off-hours), the **Japan Meteorological Agency** RSMC Tokyo provides a fallback:
```
https://www.jma.go.jp/bosai/typhoon/data/targetTc.js
```
This file only exists when there are active storms. It is a JavaScript variable containing current position and wind speed for all active Western Pacific typhoons.

JMA provides current position only — no forecast track in this endpoint.

### 2.3 Automated fetching with `jtwc_fetch.py`

The script `scripts/jtwc_fetch.py` handles the full pipeline automatically:

```bash
pip install requests
python scripts/jtwc_fetch.py
```

**What it does:**
1. Fetches JTWC RSS → discovers active storm IDs
2. For each storm, downloads and parses the text warning
3. Converts positions to GeoJSON (Point for current position + LineStrings for forecast segments)
4. Falls back to JMA XML if JTWC text is unavailable
5. Writes `data/jtwc_active.geojson`

**Output schema:**
Each GeoJSON feature has these key properties:

| Property | Description |
|---|---|
| `SID` | Storm ID (e.g. `09W`) |
| `NAME` | Storm name |
| `USA_WIND` | Wind speed in knots |
| `USA_PRES` | Central pressure in millibars |
| `track_type` | `"current"` or `"forecast"` |
| `tau` | Forecast lead time in hours (0 = current position) |
| `category` | `tropical_depression` / `tropical_storm` / `severe_tropical_storm` / `typhoon` / `super_typhoon` |
| `fetched_at` | UTC timestamp of when data was fetched |

**GitHub Actions schedule:**
The workflow `jtwc_fetch.yml` runs every 6 hours. During an active storm you can trigger it manually from the Actions tab for faster updates.

### 2.4 Converting a KMZ manually

If you need the full KMZ data (wind radii, danger swath), use:

```bash
python scripts/kmz_to_geojson.py path/to/storm.kmz
# Output: data/storm.geojson
```

Download KMZ from: `https://www.metoc.navy.mil/jtwc/products/wp{NN}{YYYY}.kmz`

The output GeoJSON contains four feature types, distinguished by the `feature_type` property:

| `feature_type` | Geometry | What it is |
|---|---|---|
| `forecast_point` | Point | Forecast position at each TAU |
| `wind_radii` | Polygon | Area where winds exceed 34/50/64 kt |
| `best_track_point` | Point | Historical positions (past track) |
| `forecast_track` / `best_track` | LineString | Track lines for display |
| `danger_swath` | Polygon | Total area within 34 kt winds along forecast track |

All times are converted from UTC to GMT+7 and formatted as Vietnamese weekday strings (e.g. `T3, 17/3 19:00`).

### 2.5 Wind speed categories (Vietnamese)

| Knots | km/h | Category (VN) |
|---|---|---|
| < 34 | < 63 | Áp thấp nhiệt đới |
| 34–47 | 63–87 | Bão nhiệt đới |
| 48–63 | 88–117 | Bão nhiệt đới mạnh |
| 64–129 | 118–239 | Bão |
| ≥ 130 | ≥ 241 | Siêu bão |

---

## 3. Historical Track Data (IBTrACS)

### 3.1 Source

**IBTrACS** (International Best Track Archive for Climate Stewardship) is maintained by NOAA and is the global standard for historical tropical cyclone data. It covers storms from 1841 to the present.

Download the Western Pacific basin shapefile from:
```
https://www.ncei.noaa.gov/data/international-best-track-archive-for-climate-stewardship-ibtracs/v04r00/access/shapefile/
```

Download `IBTrACS.WP.list.v04r00.points.zip` (one row per 3-hour position, ~180,000 rows for WP basin).

Key columns used in our analysis:

| Column | Description |
|---|---|
| `SID` | Unique storm ID (e.g. `2024271N13136`) |
| `NAME` | Storm name |
| `ISO_TIME` | UTC timestamp |
| `USA_WIND` | Max sustained wind in knots (from JTWC best track) |
| `geometry` | Point position |

### 3.2 Identifying Vietnam landfalls with `process_landfall.py`

"Landfall" is defined as the moment a storm track crosses from ocean to the Vietnam mainland polygon (`data/VietnamMainland.geojson`).

```bash
pip install geopandas pandas shapely
python scripts/process_landfall.py
# Output: data/typhoon_landfalls.csv
```

The script:
1. Loads IBTrACS WP points, filtered to storms listed in `data/LandfallTyphoon.csv`
2. Reconstructs each storm track as a LineString
3. Finds the intersection of each track with the mainland polygon
4. Records the landfall time, coordinates, wind speed, and province (via spatial join with `data/ProvincialMainland.geojson`)
5. Outputs one row per landfall event

**When to re-run:** After each typhoon season ends (November–December), download the updated IBTrACS shapefile and re-run this script to include the new season's storms.

### 3.3 Pre-computed outputs

The repository includes pre-computed files so you do not need to re-run the pipeline unless updating for a new season:

| File | Description |
|---|---|
| `data/historical_tracks.geojson` | All historical Western Pacific tracks (for map display) |
| `data/typhoon_landfalls.csv` | Vietnam landfall events with province and wind speed |
| `data/province_metrics.json` | Per-province statistics: landfall count, average wind, strongest storm |
| `data/LandfallTyphoon.csv` | Curated list of SIDs confirmed to have made Vietnam landfall |

---

## 4. Rainfall Anomaly Data

### 4.1 Source: NASA POWER

**NASA POWER** (Prediction Of Worldwide Energy Resources) provides daily precipitation data derived from satellite and reanalysis models, globally, from 1981 to present. No registration is required.

Two endpoints are used:

| Endpoint | What it returns |
|---|---|
| `/api/temporal/daily/point` | Daily precipitation (mm) for a specific lat/lon and date range |
| `/api/temporal/climatology/point` | 30-year monthly climatological average for a specific lat/lon |

Parameter used: `PRECTOTCORR` (bias-corrected precipitation, mm/day).

### 4.2 How anomaly is computed

For each grid point over Vietnam (~0.5° resolution):
1. Fetch daily precipitation for the event period
2. Fetch the 30-year monthly average for the same month(s)
3. Anomaly = actual total − expected total (sum of daily normals for the same days)
4. Positive anomaly = more rain than normal; negative = less

The output is interpolated from 0.5° (~50 km) to 0.05° (~5 km) resolution using `scipy.interpolate.griddata` and clipped to the Vietnam boundary.

### 4.3 Running `fetch_rain.py`

Before running, place a Vietnam country boundary GeoJSON at the repo root as `CountryBoundary.geojson`. Then edit the date range at the top of the script:

```python
START_DATE = "20250901"  # Event start
END_DATE   = "20250930"  # Event end
```

```bash
pip install geopandas pandas numpy requests scipy matplotlib shapely
python scripts/fetch_rain.py
# Output: rain/RainAnomaly.geojson
```

**Note:** This script makes one API call per grid point (~300 points for Vietnam at 0.5° resolution). Expect it to take 5–10 minutes. Run it once per event, not on a schedule.

---

## 5. Putting It Together: Typical Workflow

### During an active storm

```
Every 6h (auto):   jtwc_fetch.py → data/jtwc_active.geojson
                                  ↓ pushed to GitHub by Actions
                                  ↓ dashboard auto-refreshes

Manual (if needed): download KMZ → kmz_to_geojson.py → use wind radii polygons
```

### After the storm (post-event story)

```
1. fetch_rain.py          → rain/RainAnomaly.geojson  (rainfall anomaly map)
2. Download updated IBTrACS shapefile (if new season)
3. process_landfall.py    → typhoon_landfalls.csv      (update historical stats)
4. compute_province_metrics.py → province_metrics.json (update per-province stats)
5. prepare_dashboard_data.py   → bundle for dashboard  (final output)
```

---

## 6. Known Limitations

- **JTWC text parsing is regex-based.** If the US Navy changes the warning format (which has happened before), the parser breaks. Monitor `data/jtwc_active.geojson` after each typhoon season starts to confirm data looks correct.
- **CSV storage in WaterDashboard/CentralVN.Landslide grows unboundedly.** After one full season of hourly updates, files can exceed tens of thousands of rows. Consider pruning data older than 30 days at the start of each new season.
- **No real-time water/flood data in this repo.** River levels, lake storage, and landslide warnings are handled separately in `WaterDashboard`. The typhoon dashboard does not currently pull that data — correlating typhoon position with flood warnings requires manual cross-referencing.
- **Only selected stations.** The 16 river stations and 22 lakes in `WaterDashboard/config_stations.json` are a curated subset of the full national network. Stations outside this list are not monitored.
- **NASA POWER resolution is coarse.** At 0.5° (~50 km), the rainfall anomaly misses sub-provincial variation. It works well for national/regional overviews but not for precise impact mapping.

---

## 7. A More Complete System

The tools above were built iteratively, one story at a time. They work, but each tool maintains its own data copy, there is no shared query interface, and the station coverage is limited.

A unified backend has been built that addresses these gaps:

- **Single database** (PostgreSQL + PostGIS) storing all data types: storm tracks, water levels, lake storage, landslide warnings, historical tracks
- **Full station network** — not just the 16 selected VNDMS stations but all available monitoring points
- **REST API** — query any data type by location, time range, or storm ID with a single HTTP call
- **Automated crawlers** for all sources (JTWC, JMA, VNDMS, Thuy Loi Vietnam, NCHMF, IBTrACS) running on GitHub Actions
- **Alert mode** — automatically increases crawl frequency when a storm enters the Vietnam watch zone

The existing frontends (WaterDashboard, this dashboard) can connect to this API with minimal changes — just swap the CSV file reads for API calls.

If the team wants to explore this, contact **Tue (lqtue@gmail.com)** for API access and documentation. No setup or registration is required on your end — just a URL and a read-only key.

---

*Last updated: March 2026 — Spotlight/VnExpress Data Team*
