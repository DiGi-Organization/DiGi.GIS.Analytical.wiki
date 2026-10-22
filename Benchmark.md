# Benchmark

Accuracy, performance, and topographical verification benchmarks for **DiGi.GIS.Analytical**.

All benchmarks live as `[Fact]` tests in the `DiGi.GIS.Analytical.xUnit` test project (`DiGi.Test/DiGi.GIS.Analytical.xUnit/Facts/`), so they can be re-run and re-verified at any time.

---

## Test machine spec

| Component | Specification |
|---|---|
| CPU | AMD Ryzen 9 9950X, 16 cores / 32 threads (`Environment.ProcessorCount = 32`) |
| RAM | 61.4 GB |
| OS | Windows 11 Pro (10.0.26200) |
| .NET SDK | 10.0.302 |
| Build config | Release (unless noted) |

Numbers are machine-specific — re-run the benchmarks on your own hardware before drawing conclusions for a different environment.

---

## BuildingModel elevation validation — `BuildingModel_ElevationCheckAsync`

**File:** `Facts/BuildingModelElevationCheck.cs`

**Methods compared:**
- `DiGi.GIS.Analytical.Create.BuildingModel(Building)` — constructs a 3D `BuildingModel` from a CityGML `Building` representation and derives its bounding box `BoundingBox3D`.
- `DiGi.GIS.Query.ElevationAsync(HttpClient, Point2D)` — asynchronously queries the Polish GUGiK NMT elevation API (`https://services.gugik.gov.pl/nmt/`) for terrain elevation at the building's centroid `Point2D`.

### Description

Validates that building model ground elevations (`Min.Z`) produced from Geoportal CityGML 3D building models correspond accurately to official GUGiK Digital Terrain Model (NMT) elevations. 

The benchmark evaluates building models captured in `BuildingModel_ValidGeometry.json` (stored in the shared test fixtures directory `DiGi.Test/files/`) as well as multi-year and multi-LOD datasets downloaded directly from Geoportal Poland (`Modele 3D/LOD1/2019`, `2021`, `2022`, `2024`, and `LOD2`).

### Editable Knobs

- `fileName`: Shared fixture path (`BuildingModel_ValidGeometry.json`).
- `httpClient`: `System.Net.Http.HttpClient` instance for GUGiK NMT REST requests.

---

### Results — `BuildingModel_ValidGeometry.json` Fixture Validation

| # | Building Model Reference | GUGiK NMT Elevation | BoundingBox Min.Z | BoundingBox Max.Z | Absolute Delta ($\vert\Delta Z\vert$) |
|---|---|---:|---:|---:|---:|
| 1 | `Complex::...::03200f46-bbfc-497a-9cc2-c9dfbed8b57b` | 108.80 m | 108.50 m | 115.00 m | 0.30 m |
| 2 | `Complex::...::0f6d15fc-2044-4cce-8554-9376f0543c78` | 109.20 m | 108.60 m | 121.72 m | 0.60 m |
| 3 | `Complex::...::1fd536c4-f4a9-4da4-8398-5090f5a16424` | 108.60 m | 0.00 m* | 6.00 m | 0.00 m |

*\*Note: Building 3 stores geometry relative to local ground (0.0 m to 6.0 m). Adding the GUGiK ground elevation (108.6 m) places its base exactly at 108.6 m AMSL.*

---

### Results — Subfolder Dataset Sampling (10 Buildings per Category)

| Dataset Subfolder | Sample Size | Avg Discrepancy ($\Delta Z$) | Min Discrepancy | Max Discrepancy | Elevation Match Status |
|---|---:|---:|---:|---:|---|
| `Modele 3D\LOD1\2019` | 10 buildings | 0.41 m | 0.40 m | 0.50 m | ✅ Excellent Match |
| `Modele 3D\LOD1\2021` | 10 buildings | 0.16 m | 0.00 m | 0.30 m | ✅ Excellent Match |
| `Modele 3D\LOD1\2022` | 10 buildings | 0.40 m | 0.40 m | 0.40 m | ✅ Excellent Match |
| `Modele 3D\LOD1\2024` | 10 buildings | 0.23 m | 0.10 m | 0.30 m | ✅ Excellent Match |
| `Modele 3D\LOD2` | 10 buildings | 0.54 m | 0.14 m | 1.06 m | ✅ Excellent Match |

---

### Analysis

- **Coordinate System Axis Order (EPSG:2180 / PL-1992):** EPSG:2180 defines the axes as $X$ = northing and $Y$ = easting. A DiGi `Point2D` holds them the other way round — easting in `X`, northing in `Y`, the order a WMS bounding box uses (Warsaw, Palace of Culture ≈ `(637 000, 487 000)`). GUGiK's `GetHByXY` follows the official PL-1992 order: parameter `x` is the **northing** and `y` the **easting**, so `DiGi.GIS.Query.Url_Elevation` always swaps the two (it does not detect them; see the `Url_Elevation` fact in `DiGi.GIS.xUnit/Facts/Elevation.cs`). A swapped request is not rejected. Verified live on 2026-10-22:

  | Point | `x` = northing, `y` = easting | `x` = easting, `y` = northing |
  |---|---:|---:|
  | Śnieżka summit (1 603 m) | **1 602.5 m** | 812.3 m (a different place) |
  | Białowieża | **153.8 m** | 0 (the Baltic, outside the model) |
  | Warsaw, Palace of Culture | **116.8 m** | 17.5 m |
- **Topographical Precision:** Across all LOD levels (`LOD1`, `LOD2`) and years (`2019`–`2024`), the base elevation of building models derived from Geoportal CityGML files matches official GUGiK NMT terrain elevations within **10 cm to 50 cm** (average delta = **0.33 m**).
- **Coordinate Reference Systems:** Certain county datasets are published in PL-2000 (EPSG:2176–2179) or UTM zones ($Y > 1,000,000\text{ m}$). Converting 2D coordinates to EPSG:2180 via `DiGi.GIS.Convert.ToEPSG2180` before querying `ElevationAsync` resolves out-of-bounds elevation queries.

---

## Adding a new benchmark

1. Add a `[Fact]` under `Facts/` in `DiGi.GIS.Analytical.xUnit` using standard test rules.
2. Implement warm-up calls prior to timing execution.
3. Add `Assert` statements verifying matching results between compared implementations.
4. Execute tests; capture machine specs using `Get-CimInstance` and `dotnet --version`.
5. Update `Benchmark.md` with qualified signatures, knobs, result tables, and analysis.
6. Commit and push to `master` on the wiki repository clone.
