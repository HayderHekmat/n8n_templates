# City-Wide Retail-Void & Anchor-Ratio Radar (n8n Template)

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Template-EA4B71?logo=n8n&logoColor=white)](https://n8n.io/)
[![Apify](https://img.shields.io/badge/Apify-Turbo%20Google%20Map%20Scraper-00C58E?logo=apify&logoColor=white)](https://apify.com/solutionssmart/turbo-google-map-scraper)
[![LLM Cost](https://img.shields.io/badge/LLM%20Tokens-%240-blue)](#how-the-void-score-works)

Find underserved neighborhoods and zip codes (**"retail voids"**) across any city using Google Maps POI data, deterministic spatial math (Haversine distance + Supply-to-Anchor Ratio), and zero LLM tokens.

Powered by the HTTP-first [**Turbo Google Map Scraper**](https://apify.com/solutionssmart/turbo-google-map-scraper) Apify actor (`solutionssmart/turbo-google-map-scraper`, ~$0.20 per 1,000 places with city-wide `gridSearch`).

---

## Why This Workflow?

Most Google Maps + n8n templates only do cold-email lead scraping. This template uses city-wide grid coverage to perform **site-selection and retail whitespace analysis**—a workflow that typically costs $2,500–$30,000+/yr in enterprise GIS tools (Esri, Placer.ai, Buxton)—for **~$0.04–$0.40 per metro scan**.

- **Target Business Category:** What you want to open, acquire, or analyze (e.g., `pediatric dentist`, `urgent care`, `specialty coffee`).
- **Demand Anchor Category:** Businesses that prove your target demographic already spends money in that neighborhood (e.g., `pilates studio`, `dog grooming`, `organic grocery`).

---

## Architecture

```mermaid
flowchart LR
    A[Form Trigger / Manual Trigger] --> B[Normalize Run Config]
    B --> C[Build Dual Query Runs]
    C --> D[Apify: Turbo Google Map Scraper]
    D --> E[Spatial Retail-Void Engine]
    E --> F{High-Void Opportunity Gate}
    F -->|Qualifies| G[Executive Markdown Report]
    F -->|Qualifies| H[Export retail-void-report.csv]
```

### Nodes Included
1. **Retail Void Intake Form** (`formTrigger`) & **Manual Test Trigger** (`manualTrigger`) — Self-serve form or 1-click test run.
2. **Normalize Run Config** (`set`) — Centralized defaults (`targetCategory`, `anchorCategory`, `locationQuery`, `maxPlacesPerSearch`, `minVoidScore`).
3. **Build Dual Query Runs** (`code`) — Emits 2 run payloads (`target` + `anchor`) for the same metro area.
4. **Run Apify Turbo Google Map Scraper** (`@apify/n8n-nodes-apify.apify`) — Runs [`solutionssmart/turbo-google-map-scraper`](https://apify.com/solutionssmart/turbo-google-map-scraper) with `gridSearch: true`, `enrichWebsites: false`, `outputMode: "placesOnly"`, and `skipClosedPlaces: true`.
5. **Spatial Retail-Void & Anchor-Ratio Engine** (`code`) — Pure JavaScript spatial scoring (zero LLM cost):
   - Deduplicates by `placeId` and skips permanently closed listings
   - Extracts international postal codes (`US`, `EU/DE`, `UK`) from addresses with a **1.6 km lat/lng grid tile** fallback
   - Computes **Anchor Count**, **Competitor Count**, **Supply-to-Anchor Ratio**, **Avg Competitor Rating**, **Digital Gap %**, and **Haversine nearest-competitor distance (km)**
   - Automatically falls back to `single_category_fallback` mode if only 1 query is returned
6. **High-Void Opportunity Gate** (`if`) — Filters zones where `qualifiesForAlert === true`.
7. **Build Executive Markdown Report** (`code`) & **Export Void Report CSV** (`convertToFile`) — Produces a ranked top-15 Markdown table and a downloadable `retail-void-report.csv`.

---

## How the Void Score Works (0–100)

In **Dual-Category Retail-Void Mode**, every postal code or 1.6 km grid tile with at least one demand anchor is scored deterministically:

| Component | Weight | Logic |
| :--- | :-: | :--- |
| **Anchor-to-Supply Gap** | 45 pts | `0` competitors per anchor = 45 pts; saturates to `0` at ratio ≥ `1.5` |
| **Competitor Weakness** | 25 pts | `0` competitors = 25 pts; otherwise scores higher when avg competitor rating drops below `4.6★` |
| **Demand Anchor Volume** | 20 pts | Scales with anchor density in the zone (saturates at 8+ anchors) |
| **Spatial Isolation** | 10 pts | Haversine distance (km) from zone centroid to nearest competitor (saturates at 5+ km) |

---

## Quick Start

### Prerequisites
- An **n8n** instance (self-hosted or n8n Cloud with Community Nodes enabled)
- Community node installed: `@apify/n8n-nodes-apify` (`Settings → Community Nodes → Install`)
- An **Apify** account and Personal API Token ([Apify Console → Settings → Integrations](https://console.apify.com/settings/integrations))

### Import & Run
1. Download [`retail-void-radar.n8n.json`](./retail-void-radar.n8n.json) from this repository.
2. In n8n, open **Workflows → Add workflow → ⋯ (Menu) → Import from File...** and select `retail-void-radar.n8n.json`.
3. Open **Run Apify Turbo Google Map Scraper** and select (or create) your **Apify API** credential.
4. Click **Test workflow** to run the pre-configured Austin, TX example (`pediatric dentist` vs. `pilates studio`, 100 places/category), or activate the workflow to use the **Retail Void Intake Form**.

---

## Sample Output

| Rank | Zone / Zip | Void Score | Anchors | Competitors | Ratio | Avg Comp Rating | Digital Gap % | Nearest Comp (km) | Sample Places |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| 1 | 78704 (Austin) | **86** | 7 | 0 | 0.00 | None | 0% | 3.42 | Core Pilates; Flow Studio; Zen Reformer |
| 2 | 78702 (Austin) | **74** | 5 | 1 | 0.20 | 4.1 | 100% | 0.85 | Eastside Pilates; Movement Lab |

---

## Cost Estimate

With `enrichWebsites: false` and `gridSearch: true` on [`solutionssmart/turbo-google-map-scraper`](https://apify.com/solutionssmart/turbo-google-map-scraper):

| Run Size (`maxPlacesPerSearch`) | Total Places Scraped | Estimated Apify Cost | LLM Cost |
| :--- | :---: | :---: | :---: |
| Test (`100`) | ~200 | **~$0.04** | $0 |
| Full Metro (`500`) | ~1,000 | **~$0.20** | $0 |
| Large Metro (`1,000`) | ~2,000 | **~$0.40** | $0 |

---

## Customization Ideas
- **Automated Alerts:** Connect **Slack**, **Gmail**, or **Discord** after **Build Executive Markdown Report**.
- **CRM / Sheet Sync:** Connect **Google Sheets**, **Airtable**, or **Notion** after **High-Void Opportunity Gate** to store ranked zones across multiple cities.
- **Scheduled Tracking:** Replace the Manual Trigger with a **Schedule Trigger** to track shifting competitor density quarterly.

---

## Links
- **Apify Actor:** [solutionssmart/turbo-google-map-scraper](https://apify.com/solutionssmart/turbo-google-map-scraper)
- **Creator Profile:** [Solutions Smart on Apify](https://apify.com/solutionssmart)
- **n8n Template:** *(Add your live `n8n.io/workflows/...` link once approved)*
