# nasa-maze — Planetary Explorer

**A "Waze for Mars":** a map-based tool that helps an astronaut plan a safe, science-driven Marswalk in Gale Crater, combining terrain, radiation, temperature and mineral targets from NASA missions.

Built for the **NASA International Space Apps Challenge 2026** — challenge [*Interplanetary Survival Guide: Martian Map*](https://www.spaceappschallenge.org/2026/challenges/interplanetary-survival-guide-martian-map/).

> 🔗 **Live demo:** [nasa-maze-sv.earth](https://nasa-maze-sv.earth/) · 🎬 [Demo video](docs/demo/planetary-explorer-demo.mp4) · 🖼️ [Deck](docs/demo/planetary-explorer-deck.pdf) · 📄 License: [Apache 2.0](LICENSE) · 📊 Data sources: [DATA_SOURCES.md](DATA_SOURCES.md)

---

![Route planned from Bradbury Landing in Gale Crater](docs/demo/route-map.png)

## The problem

NASA has decades of Mars data, but it is not layered together at the scale of a single surface excursion. An astronaut walking from the landing site to a mineral target needs to know, along the route: how steep and rough the ground is, where sand dunes slow them down, how much radiation they accumulate and how cold the surface gets.

## What it does

- Picks a **science target** (hematite, smectites, tridymite) and computes the **lowest-cost route** from Bradbury Landing (Curiosity's landing site).
- Route cost combines time, terrain uncertainty, night waits, soil changes, **radiation dose (RAD)**, **thermal stress (REMS)** and mineral interest.
- Returns the route as GeoJSON plus **segment-by-segment telemetry** (slope, predicted tilt, soil type, dose, ground temperature, local solar time).
- Avoids the **Bagnold Dunes**: the adaptive route is compared against a counterfactual global model.

| Target | Site | Distance | Dose (sol 1360, 09:00 LMST) |
|---|---|---:|---:|
| Hematite | Oudam | 7.73 km | 247.8 μGy |
| Smectites | Glen Etive | 10.3 km | 289.7 μGy |
| Tridymite | Buckskin | 6.71 km | 85.1 μGy |

## NASA data used

| Data | Mission / instrument | Use |
|---|---|---|
| HiRISE DEM (via Mars Trek) | Mars Reconnaissance Orbiter | Slope and roughness |
| Thermal inertia and albedo | Mars Global Surveyor — TES | Soil and surface layers |
| Radiation dose | Curiosity — RAD | Dose along the route |
| Ground temperature | Curiosity — REMS | Thermal stress |
| Mineralogy | Curiosity — CheMin | Science targets |
| Traverse and waypoints | Curiosity (MSL) | Historical layer and calibration |

Full citations and terms of use: **[DATA_SOURCES.md](DATA_SOURCES.md)**. All data is projected on the Mars sphere `IAU_2015:49900` (59 274.69 m per degree), never on Earth CRSs.

## Architecture

Monorepo of Python/FastAPI microservices (see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)):

```
Frontend (React + Leaflet) ──▶ Core ──▶ MS6 Routing Engine ──▶ science/optimizador_rutas.py
                                     ├────▶ MS5 Risk Assessment ──▶ RAD / REMS tables
                                     ├────▶ MS4 Terrain Analysis ──▶ MS3 Raster Service ──▶ rejilla_ruta_90m.tif
                                     └────▶ MS1 Location Service ──▶ Gale gazetteer
```

| Folder | What | Status |
|---|---|---|
| `science/` | Route optimizer (A*, mission cost function) and soil models | ✅ |
| `data/gale/` | Processed Gale Crater dataset (90 m grid, 6 bands; routes; RAD/REMS) | ✅ |
| `location-service/` | **MS1** — place search → planetocentric coordinates | ✅ |
| `raster-service/` | **MS3** — raster access API (bands, point/sample) | ✅ |
| `terrain-analysis/` | **MS4** — slope, profile and area analysis API | ✅ |
| `risk-assessment/` | **MS5** — normalized point/path/area risk (SPEC_MS5 + extensions) | ✅ |
| `routing-engine/` | **MS6** — wraps `science/optimizador_rutas.py` | ✅ |
| `nasa-maze-app/` | Frontend — Waze-like Mars route map (React + Leaflet), served on :3000 | ✅ |
| `core/` | Orchestration: one route request → MS6 + MS5 + MS4 + MS1 | ✅ |
| Data Management (MS2) | Dataset registry | ⏸️ Not built: the MVP reads the versioned `data/gale/` package directly |

**Tech:** Python 3.12 · FastAPI · rasterio/GDAL · numpy/pandas/scipy · R (soil models) · React + TypeScript + Leaflet · Docker Compose · GitHub Actions (CI/CD) · Google Cloud (Compute Engine VM + Nginx).

## Run it locally

Requirements: Docker (full stack) or Python 3.12+ (optimizer only).

```bash
git clone https://github.com/JhonnatanPenate/nasa-maze.git
cd nasa-maze
docker compose up --build
# App  → http://localhost:3000
# Core → http://localhost:8000/docs
```

The location service needs its seed catalog once; see the comment at the top of [`docker-compose.yml`](docker-compose.yml). Without it, Core still answers in degraded mode.

Optimizer or a single service:

```bash
# Compute a route with the scientific optimizer
pip install numpy pandas rasterio scipy openpyxl matplotlib
python science/optimizador_rutas.py --datos data/gale --material hematita --sol 1360 --hora 9 --salida /tmp/route

# MS4 Terrain Analysis API (Docker)
cd terrain-analysis
docker build -t ms4-terrain-analysis .
docker run --rm -p 8004:8004 -v "$(pwd)/../data:/data:ro" ms4-terrain-analysis
# → http://localhost:8004/docs
```

## Team

**Team Orden 66** · NASA Space Apps Challenge 2026.

| Member | Role |
|---|---|
| Javier Galdámez ([@JavyGG04](https://github.com/JavyGG04)) | Science & data: route optimizer, soil models, Gale dataset |
| Armando Salgado ([@Armando-J-Salgado](https://github.com/Armando-J-Salgado)) | MS4 Terrain Analysis, MS3 Raster Service, frontend |
| Alexander Alas ([@Alex-Alas](https://github.com/Alex-Alas)) | AI agents setup & docs |
| Jhonnatan Peñate ([@JhonnatanPenate](https://github.com/JhonnatanPenate)) | Repository, CI/CD, cloud deployment (GCP), MS6 Routing Engine |
| Nehemías Rivas ([@NehemiasRivas7](https://github.com/NehemiasRivas7)) | Core orchestrator (route aggregation, MS1/MS5 integration) |
| Eliézer Martínez ([@AlxMC2](https://github.com/AlxMC2)) | MS5 Risk Assessment, MS1 Location Service |

## Contributing

`feature/*`, `fix/*` or `docs/*` branch from `development` → PR to `development` (the `tests` check must pass) → release PR `development` → `main`. Conventional commits (`feat:`, `fix:`, `docs:`).

## Use of AI

AI coding assistants were used and are declared in [docs/ai/USO-DE-IA.md](docs/ai/USO-DE-IA.md).

## License and disclaimer

Code: [Apache License 2.0](LICENSE) — see also [NOTICE](NOTICE) and [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md). Data keeps its own terms ([DATA_SOURCES.md](DATA_SOURCES.md)).

**This project is not endorsed, sponsored or approved by NASA.** "NASA" refers only to the Space Apps Challenge; no NASA logos are used.
