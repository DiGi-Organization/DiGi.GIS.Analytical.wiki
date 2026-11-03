# Benchmark

Accuracy, performance, and topographical verification benchmarks for **DiGi.GIS.Analytical**.

All benchmarks live as `[Fact]` tests in the `DiGi.GIS.Analytical.xUnit` test project (`DiGi.Test/DiGi.GIS.Analytical.xUnit/Facts/`), so they can be re-run and re-verified at any time. Every number on this page is produced by a committed `[Fact]`; figures from outside the repository are labelled as such with their source.

---

## Test machine spec

| Component | Specification |
|---|---|
| CPU | AMD Ryzen 9 9950X, 16 cores / 32 threads (`Environment.ProcessorCount = 32`) |
| RAM | 61.4 GB |
| OS | Windows 11 Pro (10.0.26300) |
| .NET SDK | 10.0.403 |
| Build config | Release (unless noted) |

Numbers are machine-specific — re-run the benchmarks on your own hardware before drawing conclusions for a different environment.

---

## BuildingModel elevation validation — `BuildingModel_ElevationBenchmarkAsync`

**File:** `Facts/BuildingModelElevationBenchmark.cs`

**Methods Compared:**
- `DiGi.GIS.Analytical.Create.BuildingModel(DiGi.CityGML.Classes.Building)` — constructs a 3D `BuildingModel` from a CityGML `Building`; its bounding box `Min.Z` is the base elevation under test.
- `DiGi.GIS.Query.ElevationsAsync(System.Net.Http.HttpClient, System.Collections.Generic.IReadOnlyList<DiGi.Geometry.Planar.Classes.Point2D>, int, int, System.TimeSpan, System.Threading.CancellationToken)` — queries the Polish GUGiK NMT elevation API (`https://services.gugik.gov.pl/nmt/`, `GetHByXY`) for terrain elevation at each building's bounding-box centroid, with concurrency, retries and answers kept in step with the points asked for.
- `DiGi.GIS.Query.Url_Elevation(DiGi.Geometry.Planar.Classes.Point2D)` — builds the `GetHByXY` URL with the documented axis swap (parameter `x` is the PL-1992 northing, `y` the easting).

### Description

The sample is a stratified draw of **1,000 buildings**: 8 counties (`1217`, `1211`, `1801`, `2802`, `1465`, `1261`, `0464`, `2661`) × 25 buildings × 5 datasets (`Modele 3D/LOD1/2019`, `2021`, `2022`, `2024`, `LOD2`) — 200 per dataset, county-matched across datasets so cross-dataset differences are not confounded with geography. Sampling unit is county → map sheet → building, with at most 5 buildings per sheet from at least 5 sheets per county.

The workflow is four facts in `Facts/BuildingModelElevationBenchmark.cs`: `BuildingModel_ElevationSample_Draw` draws the sample (seed 3, deterministic shuffle) and writes it to `user files/reports/ElevationBenchmarkSample.json`; the reviewed sample is committed to `DiGi.Test/files/ElevationBenchmarkSample.json`; `BuildingModel_ElevationSample_Integrity` guards its structure in every default test pass; `BuildingModel_ElevationSample_Verify` re-parses the named Geoportal archives and asserts the stored values reproduce. `BuildingModel_ElevationBenchmarkAsync` then measures `Min.Z − NMT` per record and writes `ElevationBenchmark_Rows.csv` and `ElevationBenchmark_Summary.md` to `DiGi.Test/user files/reports/`.

Each record is classified `CrsSuspect` (centroid outside the PL-1992 range), `Unresolved` (NMT not retrievable — the documented zero-sentinel handling of `Query.ElevationAsync`), `GroundRelative` (`Min.Z ≤ 5 m` and `NMT ≥ 30 m`) or `Ok`; only `Ok` records enter the statistics, the rest are counted and listed. All 1,000 records resolved and classified `Ok` in the run below.

### Editable Knobs

- `elevationBenchmark_Seed = 3` — the sample seed (the issue number; changing it draws a different sample).
- `elevationBenchmark_BuildingsPerCounty = 25` — quota per county per dataset (overridable via `BuildingsPerCounty` in `user files/DiGi.GIS.Analytical_ElevationBenchmark.conf`).
- `elevationBenchmark_SheetsPerCounty = 5`, `elevationBenchmark_MaxSheetsParsed = 20` — spatial spread and runtime cap per county archive.
- `elevationBenchmark_Counties` — the county panel (overridable via `Counties`).
- `elevationBenchmark_BinEdges = [0.1, 0.25, 0.5, 1.0, 2.0]` — absolute-ΔZ distribution bin edges in metres.
- NMT query: `elevationBenchmark_MaxConcurrentRequests = 8`, `elevationBenchmark_RetryCount = 3`, retry delay 1 s (doubled per attempt, staggered per point).
- `elevationBenchmark_GroundRelativeModelZ = 5.0` / `elevationBenchmark_GroundRelativeNmt = 30.0` — ground-relative classification.
- `elevationBenchmark_OffsetFlagAbsMean = 0.10` — systematic-offset flag threshold (below the ~0.165 m datum step, so a datum-driven bias is detectable).
- `elevationBenchmark_CrsMin = 100000.0` / `elevationBenchmark_CrsMax = 900000.0` — PL-1992 coordinate guard range.

### Results — `BuildingModel_ValidGeometry.json` Fixture Validation

Produced by `BuildingModel_ElevationReportAsync` in the same file.

| # | Building Model Reference | GUGiK NMT Elevation | BoundingBox Min.Z | BoundingBox Max.Z | Absolute Delta ($\vert\Delta Z\vert$) |
|---|---|---:|---:|---:|---:|
| 1 | `Complex::...::03200f46-bbfc-497a-9cc2-c9dfbed8b57b` | 108.80 m | 108.50 m | 115.00 m | 0.30 m |
| 2 | `Complex::...::0f6d15fc-2044-4cce-8554-9376f0543c78` | 109.20 m | 108.60 m | 121.72 m | 0.60 m |
| 3 | `Complex::...::1fd536c4-f4a9-4da4-8398-5090f5a16424` | 108.60 m | 0.00 m* | 6.00 m | 0.00 m |

*\*Note: Building 3 stores geometry relative to local ground (0.0 m to 6.0 m). Adding the GUGiK ground elevation (108.6 m) places its base exactly at 108.6 m AMSL.*

---

### Results — LoD base elevation vs NMT (1,000 buildings, 200 per dataset)

Run of 2026-11-03, Release, `BuildingModel_ElevationBenchmarkAsync`, `nmt_source=GetHByXY`, seed 3, fixture SHA-256 `a04b0985f69483965611ca9da9c0f5ddd0f7c9d42c2a0b6e93b1459360a3b1e4`. `dZ = Min.Z − NMT`; statistics over `Ok` records. p95 is nearest-rank; the 95% CI is mean ± 1.96·s/√n; LE95 = 1.96·RMSE (NSSDA). A stratum is flagged when |mean signed ΔZ| ≥ 0.10 m and the CI excludes 0.

**Per dataset**

| Dataset | n | Unresolved | GroundRelative | CrsSuspect | mean abs ΔZ | median abs ΔZ | p95 abs ΔZ | max abs ΔZ | mean ΔZ signed | 95% CI | RMSE | LE95 | Vertical CRS | Flag |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|---|---|
| `LOD1/2019` | 200 | 0 | 0 | 0 | 0.660 | 0.510 | 1.540 | 3.200 | −0.660 | [−0.725, −0.596] | 0.809 | 1.585 | `PL-KRON86-NH` | ⚠ flagged |
| `LOD1/2021` | 200 | 0 | 0 | 0 | 0.534 | 0.365 | 1.540 | 2.406 | −0.529 | [−0.595, −0.463] | 0.711 | 1.394 | `PL-EVRF2007-NH` | ⚠ flagged |
| `LOD1/2022` | 200 | 0 | 0 | 0 | 0.459 | 0.306 | 1.369 | 4.223 | −0.456 | [−0.525, −0.387] | 0.675 | 1.323 | `PL-EVRF2007-NH` | ⚠ flagged |
| `LOD1/2024` | 200 | 0 | 0 | 0 | 0.333 | 0.265 | 0.920 | 1.530 | −0.330 | [−0.370, −0.289] | 0.439 | 0.861 | `EPSG:9651` | ⚠ flagged |
| `LOD2` | 200 | 0 | 0 | 0 | 0.649 | 0.510 | 1.520 | 3.950 | −0.646 | [−0.711, −0.582] | 0.795 | 1.558 | `PL-KRON86-NH` | ⚠ flagged |

**Per county (pooled over datasets, n = 125)**

| County | n | mean abs ΔZ | median abs ΔZ | p95 abs ΔZ | max abs ΔZ | mean ΔZ signed | 95% CI | Flag |
|---|---:|---:|---:|---:|---:|---:|---|---|
| `0464` (Bydgoszcz) | 125 | 0.318 | 0.280 | 0.850 | 1.620 | −0.310 | [−0.360, −0.261] | ⚠ flagged |
| `1211` (highland) | 125 | 0.633 | 0.540 | 1.540 | 2.740 | −0.633 | [−0.713, −0.554] | ⚠ flagged |
| `1217` (mountain) | 125 | 0.830 | 0.660 | 1.890 | 4.223 | −0.830 | [−0.944, −0.716] | ⚠ flagged |
| `1261` (Kraków) | 125 | 0.441 | 0.310 | 1.280 | 2.470 | −0.440 | [−0.511, −0.369] | ⚠ flagged |
| `1465` (Warszawa) | 125 | 0.655 | 0.475 | 1.750 | 3.200 | −0.649 | [−0.750, −0.549] | ⚠ flagged |
| `1801` (upland) | 125 | 0.505 | 0.450 | 1.210 | 2.190 | −0.505 | [−0.565, −0.445] | ⚠ flagged |
| `2661` (Kielce) | 125 | 0.437 | 0.357 | 1.070 | 1.814 | −0.429 | [−0.488, −0.369] | ⚠ flagged |
| `2802` (lowland) | 125 | 0.397 | 0.320 | 1.180 | 1.490 | −0.397 | [−0.448, −0.346] | ⚠ flagged |

Per-dataset × county cells (n = 25, p95 coarse at this size) are in `ElevationBenchmark_Summary.md`; the per-record rows are in `ElevationBenchmark_Rows.csv` (`DiGi.Test/user files/reports/`).

**Absolute ΔZ distribution (Ok records, count and share of dataset)**

| Dataset | [0, 0.1) | [0.1, 0.25) | [0.25, 0.5) | [0.5, 1) | [1, 2) | [2, ∞) |
|---|---:|---:|---:|---:|---:|---:|
| `LOD1/2019` | 2 (1.0%) | 13 (6.5%) | 81 (40.5%) | 66 (33.0%) | 34 (17.0%) | 4 (2.0%) |
| `LOD1/2021` | 14 (7.0%) | 47 (23.5%) | 68 (34.0%) | 41 (20.5%) | 26 (13.0%) | 4 (2.0%) |
| `LOD1/2022` | 22 (11.0%) | 56 (28.0%) | 64 (32.0%) | 39 (19.5%) | 16 (8.0%) | 3 (1.5%) |
| `LOD1/2024` | 36 (18.0%) | 60 (30.0%) | 65 (32.5%) | 31 (15.5%) | 8 (4.0%) | 0 (0.0%) |
| `LOD2` | 0 (0.0%) | 14 (7.0%) | 84 (42.0%) | 66 (33.0%) | 34 (17.0%) | 2 (1.0%) |

**Resolution**

| Dataset | rows | resolved | fraction |
|---|---:|---:|---:|
| `LOD1/2019` | 200 | 200 | 1.000 |
| `LOD1/2021` | 200 | 200 | 1.000 |
| `LOD1/2022` | 200 | 200 | 1.000 |
| `LOD1/2024` | 200 | 200 | 1.000 |
| `LOD2` | 200 | 200 | 1.000 |

### Run protocol

- `dotnet test DiGi.Test/DiGi.GIS.Analytical.xUnit/DiGi.GIS.Analytical.xUnit.csproj -c Release --filter "FullyQualifiedName~BuildingModel_ElevationBenchmarkAsync"`, fact run **alone**, three repetitions on 2026-11-03 (19:06–19:07 UTC). **All table figures were identical across the three repetitions (range 0)**; only the query timestamps differ. Accuracy figures drift only when GUGiK revises the NMT service.
- The sample fixture is deterministic (seed 3, documented shuffles) and committed at `DiGi.Test/files/ElevationBenchmarkSample.json` (SHA-256 above); `BuildingModel_ElevationSample_Verify` re-derives it from the Geoportal archives.
- Machine spec captured with `Get-CimInstance` and `dotnet --version`.

### Analysis

- **Systematic offset — flagged in all five datasets.** The signed mean of `Min.Z − NMT` is negative everywhere: the model base sits below the queried terrain by 0.33–0.66 m on average, and every dataset and every county trips the flag (|mean| ≥ 0.10 m with the 95% CI excluding 0). The bias shrinks monotonically with vintage (2019 −0.66 m → 2024 −0.33 m).
- **Vertical datum (the leading hypothesis).** The declared vertical CRS groups the datasets: `PL-KRON86-NH` (2019, LoD2) at −0.66 / −0.65 m signed mean vs `PL-EVRF2007-NH` (2021, 2022) at −0.53 / −0.46 m and `EPSG:9651` (EVRF2007-PL height, 2024) at −0.33 m. The pooled KRON86-vs-EVRF2007 gap is 0.13–0.20 m, the same magnitude and sign as the KRON86 → EVRF2007 datum step (**+0.1649 m** mean over Poland, range 12.84–20.65 cm — *external literature value, GUGiK conversion rules via geoforum/PL-Wikipedia, consulted 2026-11-03; not produced by the fact*) applied to the model side, which is what the service returning PL-KRON86-NH (as GUGiK documents `GetHByXY`) predicts: EVRF-labelled heights read higher, so `Min.Z − NMT` becomes less negative. The per-county cells in `ElevationBenchmark_Summary.md` are the same-county multi-vintage comparison behind this reading. Because the five datasets draw different buildings (the sample is county-matched, not building-matched), the gap is a stratum-level indication rather than a building-level datum measurement; the remaining common negative bias (base below surrounding grade, terrain relief between the building and its centroid) cannot be separated from the datum effect by this benchmark.
- **Ground-relative geometry: 0 of 1,000.** Classification rule: `Min.Z ≤ 5 m` and `NMT ≥ 30 m`. Building-level ground-relative fixtures exist (`BuildingModel_ValidGeometry.json` row 3 above), but no sampled record met the rule; such records are counted and listed separately so a ~100 m ΔZ can never contaminate the statistics.
- **Coordinate Reference Systems — corrected 2026-11-03.** The previous claim that *"certain county datasets are published in PL-2000 (EPSG:2176–2179) or UTM zones"* is **not reproducible on current data**: a full sweep of the 291,759 Geoportal `Modele 3D` GML sheets found 0 files outside EPSG:2180 horizontally (plus 6 server-side spot checks of counties missing locally, 2026-11-02), and the Draw fact's CRS census confirms all 40 panel archives `All2180` (2026-11-03, `ElevationBenchmark_CRS_Census.txt`). The previous advice to convert *"via `DiGi.GIS.Convert.ToEPSG2180`"* was also wrong for such a case: `ToEPSG2180` (`DiGi.GIS.Convert.ToEPSG2180(DiGi.Geometry.Spatial.Classes.Point3D)`) converts **WGS84 geographic → EPSG:2180** only and cannot convert PL-2000/UTM *projected* coordinates. Should such a release ever appear, the Draw fact fails loudly and a projected-source overload is required (planned in DiGi.GIS.Analytical#3).
- **Coordinate System Axis Order (EPSG:2180 / PL-1992):** EPSG:2180 defines the axes as $X$ = northing and $Y$ = easting. A DiGi `Point2D` holds them the other way round — easting in `X`, northing in `Y`, the order a WMS bounding box uses (Warsaw, Palace of Culture ≈ `(637 000, 487 000)`). GUGiK's `GetHByXY` follows the official PL-1992 order: parameter `x` is the **northing** and `y` the **easting**, so `DiGi.GIS.Query.Url_Elevation` always swaps the two (it does not detect them; see the `Url_Elevation` fact in `DiGi.GIS.xUnit/Facts/Elevation.cs`). A swapped request is not rejected. Live probe of 2026-10-22 (external verification, not a fact-produced figure):

  | Point | `x` = northing, `y` = easting | `x` = easting, `y` = northing |
  |---|---:|---:|
  | Śnieżka summit (1 603 m) | **1 602.5 m** | 812.3 m (a different place) |
  | Białowieża | **153.8 m** | 0 (the Baltic, outside the model) |
  | Warsaw, Palace of Culture | **116.8 m** | 17.5 m |
- **`GetHByPointList`** exists as a batch endpoint (verified live 2026-11-02; would cut the 1,000 requests to ~10) but is **not used** here — the issue scope keeps the benchmark on `GetHByXY` via `Query.ElevationsAsync`. Tracked as a follow-up.

---

## Adding a new benchmark

1. Add a `[Fact]` under `Facts/` in `DiGi.GIS.Analytical.xUnit` using standard test rules.
2. Implement warm-up calls prior to timing execution.
3. Add `Assert` statements verifying matching results between compared implementations.
4. Execute tests; capture machine specs using `Get-CimInstance` and `dotnet --version`.
5. Update `Benchmark.md` with qualified signatures, knobs, result tables, and analysis.
6. Commit and push to `master` on the wiki repository clone.
