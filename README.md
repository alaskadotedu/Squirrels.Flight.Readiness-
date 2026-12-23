# Squirrels.Flight.Readiness-
| Date       | Location             | Number of Squirrels | |------------|------------------__*—*__ | 07/15/2022 | Mt. Washington       | 15                  | | 07/20/2022 | Mt. Washington       | 20                  | 
# NISAR Orbit Ephemeris & InSAR Spatiotemporal OLS Platform

[![Compliance](https://img.shields.io/badge/NASA_ESDIS-423--SPEC--001-0284c7.svg)](#5-daac-regulatory-governance--infrastructure-cabinets)
[![Security](https://img.shields.io/badge/NIST_SP_800--53-AU--9_Immutable-166534.svg)](#5-daac-regulatory-governance--infrastructure-cabinets)
[![PostGIS](https://img.shields.io/badge/PostgreSQL_16-PostGIS_3.4-336791.svg)](#3-system-architecture--repository-layout)
[![Release](https://img.shields.io/badge/Release-v2.5.0_Production-0f172a.svg)](#7-cryptographic-release-gate--verification)

**Authoritative Concept ID:** `C2727908375-ASF` (`NISAR_OE` v1)  
**Primary Study Area:** Phoenix Basin, AZ (`PHX-BASIN-01`, `33.4484° N, 112.0740° W`)  
**Secondary Readiness Benchmark:** Mt. Washington, NH (`MT-WASHINGTON-SFR-01`, `44.2706° N, 71.3033° W`)

---

## 1. Executive Overview

The **NISAR Orbit Ephemeris & InSAR Spatiotemporal OLS Platform** is a production-ready geospatial ingestion, governance, statistical modeling, and hardware-accelerated 3D visualization system. Designed for NASA's **NISAR Orbit Ephemeris (`NISAR_OE`)** products distributed by the Alaska Satellite Facility Distributed Active Archive Center (**ASF DAAC**) and Interferometric Synthetic Aperture Radar (**InSAR**) Line-of-Sight (**LOS**) time-series analysis, the platform enforces deterministic reproducibility from raw XML/GeoTIFF ingestion through interactive WebGL2/WebXR terrain rendering.

### Core Capabilities
* **Transactional & Idempotent Catalog Ingestion:** Validates `NISAR_ANC_J_PR_{POE,MOE,NOE,FOE}` granule identifiers, temporal validity windows (`validity_end > validity_start`), and SHA-256 bit-integrity digests before committing to PostgreSQL 16 / PostGIS 3.4 via `ON CONFLICT DO UPDATE`.
* **Hybrid Earthdata EDL S3 & HTTPS Bearer Retrieval:** Exchanges a NASA Earthdata Login (`EARTHDATA_TOKEN`) Bearer token at `https://nisar.asf.earthdatacloud.nasa.gov/s3credentials` for temporary AWS STS credentials in `us-west-2` (`ASF_S3_EDL_LIVE`), automatically failing over to authenticated HTTPS endpoints (`ASF_HTTPS_EDL_FALLBACK`) when operating off-cloud.
* **SRTM / Copernicus GeoTIFF DEM Reprojection (`rasterio`):** Resamples single-band elevation rasters onto an `EPSG:4326` `48×48` mesh using bilinear interpolation, void-fills `NoData` cells, and generates a calibrated Phoenix Basin fallback GeoTIFF if no external tile is mounted.
* **Multi-Pixel Spatiotemporal OLS Engine:** Vectorizes pixel-wise Ordinary Least Squares across `(T, H, W)` displacement stacks to compute daily slope (`cm/day`), annual velocity (`cm/yr`), intercept (`cm`), coefficient of determination ($R^2$), root-mean-square residual error ($\text{RMSE}$), and 30-day forward displacement projections.
* **WebGL2 / WebXR 3D Terrain & Subsidence Viewport:** Renders the 2,304-vertex `EPSG:4326` terrain mesh displaced by predicted 30-day LOS deformation and shaded with a diverging stability-to-subsidence color ramp.

---

## 2. Quickstart Deployment

### Prerequisites
* **Docker Engine** `24.0+` & **Docker Compose** `v2.20+`
* **Bash** `4.0+`, **Python** `3.10+`, and **Git** `2.35+`
* *(Optional)* A **NASA Earthdata Login (EDL) Bearer Token** (`EARTHDATA_TOKEN`) for live Cumulus S3 / Datapool state-vector synchronization

### Single-Sequence Provisioning & Launch
```bash
# 1. Verify cryptographic release bundle integrity (if unpacked from tar.gz)
sha256sum -c SHA256SUMS.txt && python3 verify_binary_release.py

# 2. Provision base 9-file repository, apply v2 extensions, and record readiness commit
bash scripts/bootstrap_nisar_daac_stack.sh
bash scripts/patch_nisar_daac_stack_v2.sh nisar-ephemeris-platform
bash scripts/commit_squirrel_flight_readiness.sh nisar-ephemeris-platform

# 3. Configure optional Earthdata EDL Bearer token and launch the 4-container stack
cd nisar-ephemeris-platform
export EARTHDATA_TOKEN="your_nasa_earthdata_edl_bearer_token"
docker compose up --build
```

### Active Service Endpoints
| Service | URL | Purpose |
| :--- | :--- | :--- |
| **WebGL2 / WebXR Viewer** | `http://localhost:8080` | Interactive 3D DEM + 30-day LOS subsidence viewport & telemetry HUD |
| **FastAPI Swagger Docs** | `http://localhost:8000/docs` | Interactive OpenAPI schema and endpoint execution console |
| **API Health Check** | `http://localhost:8000/health` | PostGIS 3.4 connection and DAAC compliance readiness probe |

---

## 3. System Architecture & Repository Layout

```text
nisar-ephemeris-platform/
├── docker-compose.yml                  # 4-service orchestration (db, api, ingest-verifier, frontend)
├── .gitignore                          # Multi-platform Flutter/Python/Docker/Secret exclusions
├── README.md                           # Authoritative architectural & operational specification
├── db/
│   └── init.sql                        # PostgreSQL 16 + PostGIS 3.4 DDL, cabinet tiers, audit trigger
├── backend/
│   ├── Dockerfile                      # Python 3.12-slim API & scientific worker image
│   ├── requirements.txt                # FastAPI, SQLAlchemy, asyncpg, boto3, rasterio, scikit-learn
│   ├── main.py                         # Transactional catalog ingestion, granule queries & OLS forecast
│   ├── edl_s3_client.py                # Earthdata EDL -> AWS STS S3 client with HTTPS Bearer fallback
│   ├── dem_loader.py                   # rasterio EPSG:4326 GeoTIFF reprojector & void-filler
│   ├── spatiotemporal_ols_solver.py    # Vectorized (T, H, W) OLS velocity, R², RMSE & projection engine
│   ├── extended_routes.py              # /edl/sync-s3-vectors, /dem/upload & /spatiotemporal/solve
│   └── verify_ols.py                   # Automated startup integration & regression test suite
├── frontend/
│   ├── Dockerfile                      # Nginx 1.27-alpine static server
│   └── index.html                      # Single-file WebGL2 / WebXR terrain & LOS visualization client
└── data/
    ├── seed_catalog.json               # Canonical NISAR_OE (POE, MOE, NOE, FOE) + PHX-BASIN-01 epochs
    └── squirrel_flight_readiness.json  # Verified MT-WASHINGTON-SFR-01 2-epoch readiness telemetry
```

---

## 4. Verified Ephemeris Catalog & OLS Benchmarks

### A. Cataloged `NISAR_OE` Ephemeris Granules (`C2727908375-ASF`)
| Product Type | Granule Identifier | Latency | Sampling | Size (Bytes) | Storage Cabinet |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **POE** (Precise) | `NISAR_ANC_J_PR_POE_20261115T213000_20261031T205942_20261102T025942` | Weeks | `10 s` | `1,482,910` | `CAB-ASF-DB-01` |
| **MOE** (Medium) | `NISAR_ANC_J_PR_MOE_20261103T141500_20261031T205942_20261102T025942` | Days | `10 s` | `1,481,024` | `CAB-ASF-DB-01` |
| **NOE** (Near-Real-Time) | `NISAR_ANC_J_PR_NOE_20261101T040512_20261031T210000_20261102T030000` | Hours | `10 s` | `1,479,840` | `CAB-ASF-OBJ-02` |
| **FOE** (Forecast) | `NISAR_ANC_J_PR_FOE_20261031T180000_20261031T180000_20261107T180000` | Forecast | `30 s` | `2,764,800` | `CAB-ASF-OBJ-02` |

### B. Phoenix Basin InSAR LOS Subsidence (`PHX-BASIN-01`, Center Pixel `[23, 23]`)
* **Input Epochs (`t` days):** `[0.0, 12.0, 24.0, 36.0]`
* **Input LOS (`cm`):** `[0.000, -0.062, -0.118, -0.185]`
* **Daily Slope ($\beta_1$):** `-0.005092 cm/day`
* **Annual Velocity ($V_{\text{annual}}$):** `-1.8597 cm/yr`
* **Intercept ($\beta_0$):** `+0.000400 cm`
* **Goodness of Fit ($R^2$):** `0.998892`
* **Root-Mean-Square Error ($\text{RMSE}$):** `0.002275 cm`
* **30-Day Forward Projection ($t = 66.0\text{ d}$):** `-0.335650 cm`

### C. `Squirrels.Flight.Readiness` (`MT-WASHINGTON-SFR-01`)
| Date | Location | Number of Squirrels | Days Elapsed |
| :--- | :--- | :--- | :--- |
| `07/15/2022` | Mt. Washington | `15` | `0.0` |
| `07/20/2022` | Mt. Washington | `20` | `5.0` |

* **Daily Growth Rate:** `+1.000000 squirrels/day` | **Intercept:** `15.000000` | **$R^2$:** `1.000000` | **RMSE:** `0.000000` | **30-Day Projection ($t = 35.0\text{ d}$):** `50.000000`

---

## 5. DAAC Regulatory Governance & Infrastructure Cabinets

All ingested metadata, ephemeris state vectors, and audit records adhere to **NASA-ESDIS-423-SPEC-001** and **NIST SP 800-53 AU-9** controls:

| Cabinet ID | Facility Zone | Rack Span | Hardware / Storage Profile | Tier Classification |
| :--- | :--- | :--- | :--- | :--- |
| `CAB-ASF-DB-01` | `US-WEST-2-AZ1-ENCLAVE` | `U01–U16` | `2x EPYC 9554 / 512GB ECC / 15.36TB NVMe RAID10` | `NVME_HOT_DB` |
| `CAB-ASF-OBJ-02` | `US-WEST-2-AZ2-CUMULUS` | `U17–U32` | `AWS S3 Cumulus Object Store + KMS FIPS 140-3` | `S3_CUMULUS_STANDARD` |
| `CAB-ASF-ARC-03` | `US-WEST-2-AZ3-VAULT` | `U33–U42` | `Immutable WORM Object Lock Vault (7-Yr Retention)` | `GLACIER_DEEP_ARCHIVE` |

* **Append-Only Audit Ledger (`daac_remediation_ledger`):** Protected at the database engine layer by trigger `trg_immutable_ledger` (`BEFORE UPDATE OR DELETE`), raising an immediate exception on any attempt to alter or purge historical ingestion, checksum audit, or state-vector synchronization records.

---

## 6. REST API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Verifies PostgreSQL 16 / PostGIS 3.4 connectivity and compliance state |
| `POST` | `/api/v1/catalog/ingest` | Transactionally upserts collection, granules, URL artifacts, epochs & OLS model |
| `GET` | `/api/v1/granules` | Lists cataloged `NISAR_OE` granules with resolved `HTTPS_XML` & `S3_XML` URLs |
| `GET` | `/api/v1/forecast/{region_id}` | Returns OLS model parameters, historical epochs & `48×48` DEM + LOS mesh |
| `POST` | `/api/v1/edl/sync-s3-vectors` | Syncs live `CARTESIAN_ITRF2014` state vectors via EDL S3 with HTTPS fallback |
| `GET` | `/api/v1/dem/grid` | Returns active `EPSG:4326` elevation grid and metric statistics (`m ASL`) |
| `POST` | `/api/v1/dem/upload` | Ingests, validates & bilinearly reprojects an uploaded `.tif`/`.tiff` GeoTIFF DEM |
| `POST` | `/api/v1/spatiotemporal/solve` | Computes per-pixel velocity, $R^2$, RMSE & 30-day projection on `(T, H, W)` stacks |

---

## 7. Cryptographic Release Gate & Verification

Every binary release bundle is authenticated by a **32-byte big-endian authorization wire frame** (`nisar_auth_wire_frame.bin`, struct format `>4sHHQI8sI`):

* **Bytes `0..3` (`4s`):** Magic header `0x4E534152` (`"NSAR"`)
* **Bytes `4..5` (`H`):** Protocol version `0x0201`
* **Bytes `6..7` (`H`):** Required capability bitmask `0x001F`
* **Bytes `8..15` (`Q`):** 64-bit UTC release epoch timestamp
* **Bytes `16..19` (`I`):** 32-bit monotonic sequence nonce
* **Bytes `20..27` (`8s`):** Upper 64 bits of `release_manifest.json` SHA-256 digest
* **Bytes `28..31` (`I`):** IEEE 802.3 CRC-32 checksum over bytes `0..27`

Run `python3 verify_binary_release.py` prior to deployment to confirm wire-frame integrity, `release_manifest.json` digest alignment, and `README.md` SHA-256 consistency.
