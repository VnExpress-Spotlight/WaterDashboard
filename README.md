# WaterDashboard — Mực nước, hồ chứa & cảnh báo sạt lở

Interactive dashboard tracking river water levels, reservoir storage, and flash flood/landslide warnings across Central Vietnam river basins.

---

## What it monitors

| Layer | Source | Coverage |
|---|---|---|
| River water levels | VNDMS (vndms.dmptc.gov.vn) | 16 stations across 6 basins |
| Lake/reservoir levels | Thuy Loi Vietnam | 22 reservoirs |
| Flash flood & landslide warnings | NCHMF | Commune-level, Central Vietnam |

**Basins covered:** Sê San · Hương–Bồ · Vu Gia–Thu Bồn · Trà Khúc · Kôn–Hà Thanh · Ba · Cái

---

## How data updates

A GitHub Actions workflow (`main.yml`) runs every hour:

1. `water_export_cli.py` — fetches water level + lake data from VNDMS and Thuy Loi Vietnam, appends new rows to `data/water_data_full_combined.csv`
2. `landslide_export_cli.py` — fetches NCHMF landslide/flood warnings, appends to `data/landslide.csv`
3. If new data is found, a Pull Request is automatically created and an email is sent to the team
4. Team reviews and merges the PR to publish new data

To trigger manually: go to **Actions → Water Data Export → Run workflow**.

---

## Running locally

```bash
pip install -r requirements.txt

# Fetch water + lake data
python water_export_cli.py

# Fetch landslide warnings
python landslide_export_cli.py
```

On first run, fetches the last 7 days. Subsequent runs fetch incrementally from the last recorded timestamp.

---

## Adding or changing stations/lakes

Edit `config_stations.json`:
- **`stations`**: keyed by VNDMS station ID (numeric string) — add `"name"` and `"basin_recode"`
- **`lakes`**: keyed by Thuy Loi Vietnam GUID — add `"name"`, `"basin_recode"`, `"province_recode"`

Station and lake IDs can be found by inspecting network requests on the respective source websites.

---

## Known limitations

- **CSV grows unboundedly** — there is no data retention policy. `water_data_full_combined.csv` and `landslide.csv` will keep growing with every hourly run. Over a full typhoon season this can reach tens of thousands of rows and slow down the dashboard.
- **Selected stations only** — the 16 river stations and 22 lakes in `config_stations.json` are a manually curated subset, not the full national network. Stations outside this list are not monitored.
- **VNDMS endpoint is fragile** — requires spoofed `Referer`/`Origin` headers. If the source site changes its authentication or structure, the crawler will break silently.
- **Non-atomic CSV writes** — if the script crashes mid-write, the CSV can be left in a corrupt state. The next run will attempt recovery, but there is no guarantee.
- **No historical query** — the dashboard only shows data that has been collected since the repo was set up. There is no way to query further back in time.
- **NCHMF landslide warnings are snapshots** — each hourly fetch is a full replacement of the current warning state. Past warnings are preserved in the CSV but the source does not provide history beyond the current active warnings.

---

## Potential upgrade

A more robust backend — with a PostGIS database, full station network coverage, REST API, and proper time-series storage — has been built as a separate system. If the team wants to migrate, contact Tue (lqtue) for API access. The frontend would continue to work as-is, only swapping the data source from local CSVs to API calls.
