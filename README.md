# Komatsu Fleet Health Monitor

Predictive maintenance dashboard for a 30-asset Komatsu mining fleet (haul trucks, excavators, dozers). Built as a single self-contained HTML file — no build step, no server, no dependencies to install.

**Current version: v1.3.0**

---

## What it does

- **Fleet overview** — all 30 assets in a filterable table (by type or risk level). Click any row to open that machine's full sensor detail view.
- **Sensor trend charts** — 4 live charts per machine: engine oil pressure, hydraulic system pressure, coolant temperature, and transmission vibration RMS. Each chart includes a forecast line, a predicted failure date, and anomaly tags.
- **Fleet comparison** — overlay any two machines on the same chart to spot outliers.
- **Threshold configuration** — set OEM hard limits, statistical baselines, and early warning bands per sensor. Changes update all charts immediately.
- **Maintenance schedule** — urgent machines grouped by time window (this week / next week / within 30 days).
- **Analytics** — fleet-level charts: risk distribution, average RUL by machine type, average component health by system.
- **PDF export** — print-ready maintenance report for any machine, opened in a new tab.

---

## Fleet composition

| Type | Count | Models |
|---|---|---|
| Haul trucks | 12 | 930E-5, 830E-5 |
| Excavators | 8 | PC8000-11, PC5500-11 |
| Dozers | 10 | D375A-8, D475A-8 |

---

## Threshold system

Each of the 4 monitored sensors has three configurable limits, editable in the **⚙ Thresholds** tab:

| Layer | Purpose | Default source |
|---|---|---|
| OEM hard limit | Absolute floor/ceiling — breach risks immediate damage | Komatsu service manual |
| Statistical baseline | Fleet-derived mean ± 2–3σ — drives the chart threshold line | 18–24 months Jackpine operating data |
| Early warning | Advisory buffer — triggers alert before the statistical limit | Typically 10–15% inside OEM limit |

Hit **Apply & save** to push changes to all open sensor charts live.

---

## Deployment

### Open locally
Download `komatsu-fleet-pdm.html` and double-click it. Works in any modern browser with no internet connection required (Chart.js loads from CDN — an internet connection is needed for charts to render).

### Netlify Drop (fastest — 2 minutes)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag `komatsu-fleet-pdm.html` onto the page
3. You get a live public URL immediately
4. To update: drag the new file onto the same Netlify site dashboard

### Netlify + GitHub (recommended — auto-deploys on every push)
1. Fork or clone this repo
2. Log into [netlify.com](https://netlify.com) → **Add new site** → **Import from Git**
3. Connect to GitHub, select `chebzy/Komatsu-fleet-pdm`
4. Set publish directory to `/` and the file to `komatsu-fleet-pdm.html`
5. Every `git push` to `main` automatically redeploys the live URL

### GitHub Pages
1. Go to repo **Settings → Pages**
2. Source: Deploy from branch → `main` → `/ (root)`
3. Rename `komatsu-fleet-pdm.html` to `index.html` first
4. Live at `https://chebzy.github.io/Komatsu-fleet-pdm/`

---

## Dependencies

| Library | Version | How loaded |
|---|---|---|
| [Chart.js](https://www.chartjs.org/) | 4.4.1 | CDN (no install) |

Everything else is vanilla HTML, CSS, and JavaScript.

---

## Changelog

### v1.3.0 — 2026-06-14
- **Added** Threshold configuration panel (⚙ Thresholds tab)
  - Three-layer system: OEM hard limit / Statistical baseline / Early warning band
  - Number inputs + range sliders per sensor, synced live
  - Visual band preview showing all three markers on a colour-coded scale
  - Apply & Save pushes active threshold to all chart lines immediately
  - Reset to defaults restores original annotated reference values
  - Source citations on each default value (Komatsu manual / ISO 10816-3)

### v1.2.0 — 2026-06-14
- **Added** Standalone deployable HTML file (dark industrial UI, Komatsu yellow accent)
- **Added** Fleet overview table — 30 assets, filterable by type and risk
- **Added** Machine drill-down — click any row to open sensor trends inline
- **Added** 4 sensor charts per machine with forecast lines and predicted failure dates
- **Added** Fleet comparison overlay — any two machines on the same chart
- **Added** PDF export — print-ready maintenance report per machine
- **Added** Maintenance schedule tab grouped by urgency window
- **Added** Analytics tab — risk distribution, avg RUL by type, component health
- **Added** 7d / 14d / 30d time window toggle
- **Added** Component health bars and recommended actions per machine

### v1.1.0 — 2026-06-14
- **Added** Sensor view wired into fleet dashboard (click row → opens trends inline)
- **Added** Back navigation preserves active filter state

### v1.0.0 — 2026-06-14
- **Added** Initial fleet dashboard: 30 Komatsu assets (trucks, excavators, dozers)
- **Added** KPI strip, risk pills, RUL bars
- **Added** Fleet overview, Maintenance schedule, Analytics tabs

---

## Roadmap / ideas

- [ ] Real VHMS data import (CSV or API)
- [ ] Alarm notification system (email / SMS on threshold breach)
- [ ] Shift and operator tracking per machine
- [ ] Work order generation and export
- [ ] User authentication (per-site access control)
- [ ] Multi-site support (multiple mine sites in one dashboard)

---

## Contributing / updating

This project is maintained with the assistance of Claude (Anthropic). To request changes:
1. Open an issue describing the feature or fix
2. Or update the HTML file directly and open a pull request

Built for Jackpine Mine · Komatsu 930E-5 / 830E-5 / PC8000-11 / PC5500-11 / D375A-8 / D475A-8
