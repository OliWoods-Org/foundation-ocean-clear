<p align="center">
  <h1 align="center">foundation-ocean-clear</h1>
  <h3 align="center"><em>Satellite debris detection. Drift prediction. Ocean plastic tracking at planetary scale.</em></h3>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL-3.0-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/cost-Free_Forever-green" alt="Free">
  <img src="https://img.shields.io/badge/status-Active-brightgreen" alt="Active">
  <a href="https://mama.oliwoods.ai"><img src="https://img.shields.io/badge/Built_with-MAMA-8b5cf6" alt="Built with MAMA"></a>
  <a href="https://mama.oliwoods.ai/foundation"><img src="https://img.shields.io/badge/OliWoods-Foundation-10b981" alt="OliWoods Foundation"></a>
</p>

---

> *"An estimated 14 million tonnes of plastic sink to the ocean floor every year. A further 8 million tonnes enter the ocean annually from land — and less than 1% is ever recovered."*
> — IUCN Ocean Plastic Report, 2021 / CSIRO Marine Research, 2020

---

## Why This Exists

Ocean plastic is one of the most tractable environmental problems we face — and one of the worst-coordinated. Cleanup organizations, research vessels, and coastal volunteers operate in isolation, without shared real-time data on where debris concentrates.

- **The scale is staggering.** There are now 5 ocean garbage patches. The Great Pacific Garbage Patch alone covers 1.6 million km² — twice the size of Texas — with 80,000 tonnes of plastic (The Ocean Cleanup, 2018).
- **Microplastics have entered the food chain.** Microplastics are now found in human blood, breast milk, and placentas. The average person ingests approximately 5 grams of plastic per week — the equivalent of a credit card (WWF/University of Newcastle, 2019).
- **Drift is predictable but unshared.** Ocean current models (HYCOM, Copernicus) can predict where debris will be in 7–30 days. Almost no cleanup operation uses this data in real time.
- **Fishing communities bear the highest cost.** Ghost gear — lost or abandoned fishing equipment — accounts for 46% of the Great Pacific Garbage Patch and kills over 100,000 marine mammals annually (FAO, 2016).

Foundation Ocean Clear fuses ESA Copernicus satellite imagery, NOAA ocean current models, and crowdsourced sighting data to build the first open, real-time ocean plastic tracking and drift prediction platform.

---

## System Architecture

```mermaid
flowchart TD
    A[Data Ingestion Layer] --> B[ESA Copernicus\nSentinel-2 SAR imagery]
    A --> C[NOAA HYCOM\nocean current model]
    A --> D[Crowdsource Reports\ncoastal volunteers + vessels]
    A --> E[AIS Ship Tracking\nfishing vessel ghost gear]
    B --> F[Debris Detection Model\nCV — marine litter classification]
    C --> G[Drift Prediction Engine\n7/14/30-day trajectory]
    D --> F
    E --> F
    F --> H[Unified Debris Map\nlat/lon + density + type]
    G --> H
    H --> I[Hotspot Ranker\nprioritizes cleanup ROI]
    I --> J[Cleanup Dispatch API\nalerts NGOs + coast guard]
    J --> K[Recovery Tracker\nverified tonnes removed]
    K --> L[(Supabase\nopen data export)]
    H --> M[Public Dashboard\nreal-time world map]
```

---

## Features & Modules

| Module | What It Does |
|---|---|
| **Satellite Debris Detection** | ESA Sentinel-2 SAR imagery processed with CV model to detect and classify marine plastic accumulation zones |
| **Drift Prediction Engine** | NOAA HYCOM + Copernicus Marine Service: 7/14/30-day plastic drift trajectory forecasts |
| **Great Pacific Garbage Patch Tracker** | Real-time density mapping of all 5 major ocean garbage patches |
| **Ghost Gear Monitor** | AIS-based tracking of high-risk fishing areas; correlates vessel loss reports with debris sightings |
| **Crowdsource Sighting Network** | Mobile-friendly reporting tool for coastal volunteers, dive teams, and research vessels |
| **Microplastic Hotspot Map** | Aggregates water sample data from partner research institutions into a searchable global map |
| **Cleanup ROI Ranker** | Prioritizes debris concentration zones by accessibility, density, and recovery cost-per-tonne |
| **NGO Dispatch API** | REST API allowing cleanup organizations to receive real-time hotspot alerts and claim recovery zones |
| **Open Data Export** | All aggregated debris data exported as GeoJSON for academic and policy use |

---

## Quick Start

```bash
git clone https://github.com/OliWoods-Org/foundation-ocean-clear.git
cd foundation-ocean-clear
npm install
cp .env.example .env
npm run dev
```

Environment variables needed:
- `ESA_COPERNICUS_CLIENT_ID` + `ESA_COPERNICUS_SECRET` — [Copernicus Data Space](https://dataspace.copernicus.eu/)
- `NOAA_HYCOM_API_KEY` — [HYCOM.org](https://www.hycom.org/)
- `SUPABASE_URL` + `SUPABASE_ANON_KEY`
- `ANTHROPIC_API_KEY` — for AI debris classification assist

---

## Tech Stack

- **Runtime:** Node.js + TypeScript
- **Validation:** Zod schemas
- **Database:** Supabase (PostgreSQL + PostGIS) — geospatial debris records
- **AI:** Computer vision model (debris detection) + Claude API (classification assist)
- **Data Sources:** ESA Copernicus, NOAA HYCOM, Copernicus Marine Service, AIS Global
- **Mapping:** Mapbox GL JS + GeoJSON export

---

## Research Citations

1. **The Ocean Cleanup (2018).** "Evidence that the Great Pacific Garbage Patch is rapidly accumulating plastic." *Scientific Reports,* 8, 4666. DOI: 10.1038/s41598-018-22939-w
2. **Lebreton, L. et al. (2017).** "River plastic emissions to the world's oceans." *Nature Communications,* 8, 15611. DOI: 10.1038/ncomms15611
3. **IUCN (2021).** *Marine Plastic Pollution.* Issues Brief: sources, impacts, and policy options. [iucn.org/resources/issues-brief/marine-plastic-pollution](https://www.iucn.org/resources/issues-brief/marine-plastic-pollution)
4. **WWF / University of Newcastle (2019).** *No Plastic in Nature: Assessing Plastic Ingestion from Nature to People.* 5g/week human ingestion estimate.
5. **FAO (2016).** *Ghost Gear: The Abandoned, Lost or Otherwise Discarded Fishing Gear.* 46% garbage patch composition.

---

## Contributing

Marine biologists, oceanographers, computer vision engineers, and coastal community organizers are all welcome.

1. Fork the repo
2. Create a feature branch (`git checkout -b feat/amazing-feature`)
3. Commit your changes
4. Push and open a PR

Priority areas: improving SAR debris classification in choppy water conditions, expanding to Indian Ocean patch monitoring, and adding Portuguese/Indonesian language support for coastal communities.

---

## License

AGPL-3.0 — Free to use, modify, and distribute. Improvements must remain open source.

---

<p align="center">
  <strong>Built by the <a href="https://oliwoods.ai">OliWoods Foundation</a></strong><br>
  <em>Free forever. Open source. Because the ocean doesn't have a lobby.</em>
</p>
