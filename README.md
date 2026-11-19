# Powder Day Finder (MIS 325 project)

A free, phone-friendly web app that ranks 92 ski resorts in Idaho, Montana, Colorado,
Oregon, Washington, Utah and Wyoming by forecast new snow, with drive times from your home.
No login and no backend. Plain HTML, CSS and JavaScript in one file.

## Files

| File | What it is |
|---|---|
| `index.html` | **The app.** Upload this to GitHub Pages. |
| `powder-day-finder.html` | Same app without the page wrapper. This is the copy published as the claude.ai link (demo data only there). |
| `Stage 1 - Idea and Development Plan.md` | Stage 1 assignment, talking points and references. |
| `Stage 2 - Build and Reflection.md` | Stage 2 assignment, checklist, reflection notes and demo video outline. |
| `.claude/serve.ps1` | Small PowerShell web server for testing the app on this computer at http://localhost:8765/ |
| `.claude/launch.json` | Tells Claude's browser pane how to start that test server. |

If you change `powder-day-finder.html`, `index.html` must be regenerated from it (or edit `index.html` directly).

## Links

- claude.ai link (demo data): https://claude.ai/artifact/9FUFgZ2mwd1oCvNuPcXBMj
- GitHub Pages (live data): `https://YOUR-USERNAME.github.io/powder-day-finder/` once set up

## Putting it on GitHub Pages

1. github.com: **+** → **New repository** → name `powder-day-finder`, **Public** → Create.
2. Click **uploading an existing file** → drag in `index.html` → **Commit changes**.
3. **Settings** → **Pages** → Source **Deploy from a branch**, Branch **main**, **/ (root)** → Save.
4. Wait 1–2 minutes; the Pages settings show your link.
5. On your phone, open the link → Share (iPhone) or ⋮ (Android) → **Add to Home Screen**.

To update later, upload the new `index.html` to the same repository.

## How it works

- **Tiers** (larger of the two snow windows, averaged across both forecasts):
  1 Chop (under ½″) · 2 Decent (½–3″) · 3 Worth the drive (3–6″) · 4 Call in sick (6–12″) · 5 Drop everything (over 12″)
- **Snow windows** per ski day, in each resort's local time:
  - Overnight + day: 6 pm the night before → 4 pm
  - 24 h before first chair: 9 am the day before → 9 am
- **Two forecasts:** NWS and Open-Meteo. Main number = average; Low/High = the two forecasts;
  agreement = (low + 1) ÷ (high + 1): High ≥ 70%, Medium 40–69%, Low < 40%.
- **Drive times:** OSRM routing (one request for all resorts). If it fails, a straight-line
  estimate is used (distance × 1.35 ÷ 85 km/h) and labeled "about".
- **Saved on the phone only** (localStorage): home location, settings, forecasts cached 30 minutes.
- **Fallbacks:** one forecast down → uses the other; both down → labeled demo data.

## Data sources (cite these)

- National Weather Service API: https://www.weather.gov/documentation/services-web-api
- Open-Meteo forecast API: https://open-meteo.com/en/docs
- Open-Meteo geocoding API: https://open-meteo.com/en/docs/geocoding-api
- OSRM: https://project-osrm.org/ (map data © OpenStreetMap contributors, https://www.openstreetmap.org/copyright)

## Known limitations / ideas for later

- Numbers are forecasts, not measured snowfall (SNOTEL could add a forecast "report card").
- Resort snow report links are a web search for now; official links still to be added.
- Straight-line drive estimate is rough (too short on mountain roads, too long on interstates).
- NWS needs one request per resort, so the first load takes ~15 seconds.
