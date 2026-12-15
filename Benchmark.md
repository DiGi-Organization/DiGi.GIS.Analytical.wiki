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
| .NET SDK | 11.0.101 |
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

## LoD1 vs LoD2 on a common sample — `BuildingModel_LodComparisonBenchmark`

**File:** `Facts/BuildingModelLodComparisonBenchmark.cs`

**Methods Compared:**
- `DiGi.CityGML.Query.BoundingBox(DiGi.CityGML.Classes.Building)` — `MinZ`/`MaxZ` of each side; the LoD1 block height and both base elevations come from it.
- `DiGi.Geometry.Spatial.Classes.PolygonalFace3D.GetArea()` — summed over the LoD2 `RoofSurface` faces (roof area) and over the projected footprint faces.
- `DiGi.Geometry.Spatial.Query.ClosingTolerance(DiGi.Geometry.Spatial.Classes.Polyhedron, System.Collections.Generic.IEnumerable<double>)` with `DiGi.Geometry.Spatial.Classes.Mesh3D.GetVolume()` — LoD2 shell volume: the shell must close on the ladder `[1e-9, 1e-6, 1e-3, 1e-2, 5e-2]` m before its mesh volume is taken.
- `DiGi.Geometry.Planar.Query.Intersection(DiGi.Geometry.Planar.Classes.PolygonalFace2D, DiGi.Geometry.Planar.Classes.PolygonalFace2D)` — footprint overlap; IoU = |A∩B| / (|A| + |B| − |A∩B|), the union by the area identity.
- Private helpers of the fact file (`LodComparison_Scalars`, `LodComparison_Footprint`, `LodComparison_Volume`) — the per-side scalar extraction the draw, verify and benchmark facts share: the projected `GroundSurface` as footprint for typed (LoD2) models, otherwise the largest projected face (the untyped LoD1 block).

### Description

The sample is **200 references present in all five Budynki3D releases** (LoD1 2019/2021/2022/2024 and LoD2) of an 8-county panel (`1217`, `1211`, `1801`, `2802`, `1465`, 1261 Kraków, `0464`, `2661` — terrain bands, urban and rural), drawn from the local Geoportal Modele 3D mirror with seed 22: 8 counties × 25 references, each paired against all four LoD1 releases = **800 pairs**. Sampling unit is county → aligned map sheet → reference; a sheet key is the entry file name without its folder, lower-cased (the releases package the same sheet differently — `Modele_3D/` folder in LoD2, lower-case sheet letters in LoD1), only keys present in all five releases are walked, sorted ordinal and seeded-shuffled; candidates accumulate into a pool of 2× quota, and the final 19 residential + 6 non-residential per county are selected from the seeded pool against `building_2d.BuildingGeneralFunction`, read **read-only** through `gis/Building2D/itemsbyreferences` (the 3D comparison itself never touches the WebAPI).

Five facts in the same file: `BuildingModel_LodSample_Draw` (`[LongFact]`, needs `user files/DiGi.GIS.Analytical_LodComparisonBenchmark.conf` with `ModeleDirectory`, plus the WebAPI; without them it returns without asserting) writes `LoDComparisonSample.json`, the census and a diff against the committed fixture; the reviewed fixture is committed to `DiGi.Test/files/LoDComparisonSample.json` (SHA-256 above); `BuildingModel_LodSample_Integrity` guards its structure in every default Short/Medium pass; `BuildingModel_LodSample_Verify` (`[MediumFact]`, conf-guarded) re-parses every stored source and asserts the scalars reproduce; `BuildingModel_LodComparisonBenchmark` (fixture-only, ~190 ms) derives the measures, writes `LoDComparisonBenchmark.tsv` (the publications deliverable) and `LoDComparison_Summary.md`, and pins regression bounds; `BuildingModel_LodMeasures_FixturePair` checks every measure against hand-computed values on a committed fixture pair — one real LoD1 block and one real LoD2 gabled model of the same reference (county 2802, sheet `N-34-52-C-b-4-4`) — plus two synthetic rectangles whose IoU is arithmetic by hand.

Measures per pair, all heights above each model's own base: **block height** = LoD1 `MaxZ − MinZ`; **eaves/ridge** = min/max vertex Z of the LoD2 roof surfaces above the LoD2 base; **volume-equivalent mean height** = LoD2 volume / LoD2 footprint area; the three deltas are block minus each of those. **Roof area**: LoD1 flat roof = its footprint, vs the summed LoD2 roof surfaces (delta and ratio). **Footprint**: IoU and signed area difference from the stored rings. **Base elevation**: `MinZ(LoD1) − MinZ(LoD2)`. A row enters a measure only when the inputs that measure needs are unflagged (`CrsSuspect` excludes everything, `NoRoof` the roof-based measures, `OpenShell`/`ImplausibleVolume` the volume-equivalent height, `DegenerateFootprint` the overlap measures, `IoUFailed` the IoU; `ClassUnknown` is informational) — flagged counts are reported per stratum, never dropped. Statistics per stratum: n, mean, median, SD, min, p05, p95, max, signed mean (bias) with its 95% CI — descriptives only, no p-values.

### Editable Knobs

- `lodComparison_Seed = 22` — the sample seed (the issue number; changing it draws a different sample).
- `lodComparison_BuildingsPerCounty = 25` — quota per county (8 × 25 = 200 references), overridable via `BuildingsPerCounty` in `user files/DiGi.GIS.Analytical_LodComparisonBenchmark.conf`.
- `lodComparison_SheetsPerCounty = 5`, `lodComparison_MaxSheetsParsed = 20` — spatial spread and runtime cap per county.
- `lodComparison_CandidateMultiplier = 2`, `lodComparison_ResidentialShare = 0.75` — pool size and the residential/non-residential target split (19 + 6).
- `lodComparison_Counties` — the county panel (overridable via `Counties`).
- `lodComparison_ClosingLadder = [1e-9, 1e-6, 1e-3, 1e-2, 5e-2]` — the closure tolerances a shell may close at before its volume is taken.
- `lodComparison_IouBinEdges = [0.9, 0.95, 0.99]`, `lodComparison_RatioBinEdges = [1.0, 1.1, 1.3, 1.6, 2.0]` — distribution bin edges.
- `lodComparison_CrsMin/CrsMax = 100000/900000` — PL-1992 coordinate guard range.
- WebAPI: `WebApiUrl` conf key (default `https://api.digiproject.uk`), retries `3 × 1 s` doubled per attempt.

### Results — 800 pairs (200 references × 4 LoD1 releases), run of 2026-12-15

Release, fact run alone, three repetitions; all table figures byte-identical across the repetitions (only the embedded `generated_utc` differs); fixture SHA-256 `c0423a0bd0a12a0130146c90d24cae37dff526a280ff579006d8da24981f7745`. Δheights in m, roof areas in m².

**LOD1-2019 × LoD2 (n = 200 pairs)**

| Measure | n | mean | median | SD | min | p05 | p95 | max | bias | 95% CI |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Δ block − eaves | 200 | 2.36 | 2.14 | 1.957 | −0.108 | 0.251 | 4.671 | 20.86 | 2.36 | [2.089, 2.631] |
| Δ block − ridge | 200 | −1.643 | −1.635 | 0.926 | −5.01 | −3.178 | −0.24 | 0.959 | −1.643 | [−1.772, −1.515] |
| Δ block − volEq | 188 | 0.149 | 0.02 | 1.459 | −6.507 | −0.362 | 1.552 | 7.733 | 0.149 | [−0.059, 0.358] |
| Δ roof area | 200 | 28.06 | 21.178 | 30.404 | −22.685 | 0.231 | 82.355 | 206.775 | 28.06 | [23.846, 32.274] |
| roof ratio | 200 | 1.256 | 1.232 | 0.269 | 0.829 | 1.002 | 1.702 | 3.324 | 1.256 | [1.219, 1.294] |
| footprint IoU | 200 | 0.963 | 1 | 0.097 | 0.467 | 0.737 | 1 | 1 | 0.963 | [0.95, 0.977] |
| Δ footprint area | 200 | 0.946 | 0 | 10.242 | −59.373 | −1.866 | 2.593 | 62.107 | 0.946 | [−0.473, 2.365] |
| base Δz | 200 | 0.035 | 0.01 | 0.131 | −0.69 | −0.07 | 0.23 | 0.63 | 0.035 | [0.017, 0.053] |

**LOD1-2021 × LoD2 (n = 200 pairs)**

| Measure | n | mean | median | SD | min | p05 | p95 | max | bias | 95% CI |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Δ block − eaves | 200 | 2.353 | 2.149 | 1.962 | −0.108 | 0.173 | 4.671 | 20.86 | 2.353 | [2.081, 2.625] |
| Δ block − ridge | 200 | −1.65 | −1.662 | 0.928 | −5.01 | −3.141 | −0.24 | 0.949 | −1.65 | [−1.779, −1.521] |
| Δ block − volEq | 188 | 0.141 | 0.016 | 1.461 | −6.507 | −0.419 | 1.552 | 7.733 | 0.141 | [−0.067, 0.35] |
| Δ roof area | 200 | 26.06 | 20.385 | 35.344 | −134.71 | −0.076 | 84.696 | 206.775 | 26.06 | [21.162, 30.959] |
| roof ratio | 200 | 1.244 | 1.223 | 0.296 | 0.495 | 1 | 1.734 | 3.324 | 1.244 | [1.203, 1.285] |
| footprint IoU | 200 | 0.922 | 1 | 0.131 | 0.458 | 0.608 | 1 | 1 | 0.922 | [0.904, 0.94] |
| Δ footprint area | 200 | −1.054 | 0 | 18 | −138.798 | −24.362 | 11.012 | 62.746 | −1.054 | [−3.549, 1.441] |
| base Δz | 200 | 0.183 | 0.178 | 0.16 | −0.69 | −0.043 | 0.42 | 0.929 | 0.183 | [0.161, 0.205] |

**LOD1-2022 × LoD2 (n = 200 pairs)**

| Measure | n | mean | median | SD | min | p05 | p95 | max | bias | 95% CI |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Δ block − eaves | 200 | 2.334 | 2.144 | 1.966 | −0.981 | 0.26 | 4.641 | 20.86 | 2.334 | [2.062, 2.607] |
| Δ block − ridge | 200 | −1.669 | −1.666 | 0.926 | −5.01 | −3.178 | −0.258 | 0.949 | −1.669 | [−1.797, −1.541] |
| Δ block − volEq | 188 | 0.122 | −0.005 | 1.458 | −6.507 | −0.469 | 1.552 | 7.613 | 0.122 | [−0.086, 0.33] |
| Δ roof area | 200 | 26.04 | 20.385 | 35.355 | −134.715 | −0.076 | 84.696 | 206.775 | 26.04 | [21.14, 30.939] |
| roof ratio | 200 | 1.244 | 1.223 | 0.296 | 0.495 | 1 | 1.734 | 3.324 | 1.244 | [1.203, 1.285] |
| footprint IoU | 200 | 0.921 | 1 | 0.131 | 0.458 | 0.608 | 1 | 1 | 0.921 | [0.903, 0.939] |
| Δ footprint area | 200 | −1.075 | 0 | 18.002 | −138.803 | −24.362 | 11.012 | 62.746 | −1.075 | [−3.57, 1.42] |
| base Δz | 200 | 0.219 | 0.198 | 0.126 | −0.48 | 0.086 | 0.4 | 0.929 | 0.219 | [0.202, 0.237] |

**LOD1-2024 × LoD2 (n = 200 pairs)**

| Measure | n | mean | median | SD | min | p05 | p95 | max | bias | 95% CI |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Δ block − eaves | 200 | 2.299 | 2.124 | 2.006 | −0.921 | 0.142 | 4.64 | 20.87 | 2.299 | [2.021, 2.577] |
| Δ block − ridge | 200 | −1.704 | −1.629 | 0.944 | −5.19 | −3.219 | −0.248 | 0.989 | −1.704 | [−1.835, −1.573] |
| Δ block − volEq | 188 | 0.085 | −0.02 | 1.524 | −6.577 | −0.901 | 1.608 | 7.758 | 0.085 | [−0.133, 0.303] |
| Δ roof area | 200 | 25.693 | 18.941 | 35.677 | −134.715 | −4.408 | 84.696 | 206.775 | 25.693 | [20.748, 30.637] |
| roof ratio | 200 | 1.239 | 1.215 | 0.297 | 0.495 | 0.938 | 1.702 | 3.324 | 1.239 | [1.198, 1.28] |
| footprint IoU | 200 | 0.91 | 0.998 | 0.135 | 0.458 | 0.588 | 1 | 1 | 0.91 | [0.892, 0.929] |
| Δ footprint area | 200 | −1.422 | 0 | 18.742 | −138.803 | −28.868 | 17.39 | 62.746 | −1.422 | [−4.019, 1.176] |
| base Δz | 200 | 0.244 | 0.23 | 0.192 | −0.69 | −0.03 | 0.48 | 1.2 | 0.244 | [0.218, 0.271] |

**Flags per pair stratum** — every stratum: `CrsSuspect` 0, `NoRoof` 0, `OpenShell` 0, `DegenerateFootprint` 0, `IoUFailed` 0, `ClassUnknown` 0, `ImplausibleVolume` **12** (n = 188 in the volume-equivalent rows).

**Per county (pooled over releases)**

| County | n base Δz | mean base Δz | mean IoU | mean roof ratio | n volEq | mean Δ block − volEq |
|---|---:|---:|---:|---:|---:|---:|
| 0464 | 100 | 0.143 | 0.985 | 1.065 | 92 | 0.159 |
| 1211 | 100 | 0.197 | 0.875 | 1.383 | 96 | 0.135 |
| 1217 | 100 | 0.164 | 0.815 | 1.636 | 88 | 0.596 |
| 1261 | 100 | 0.187 | 0.998 | 1.146 | 92 | 0.032 |
| 1465 | 100 | 0.236 | 0.906 | 1.153 | 88 | 0.048 |
| 1801 | 100 | 0.154 | 0.912 | 1.218 | 96 | −0.199 |
| 2661 | 100 | 0.14 | 0.966 | 1.106 | 100 | 0.262 |
| 2802 | 100 | 0.141 | 0.976 | 1.26 | 100 | −0.009 |

**Per class (pooled over releases)**

| Class | n base Δz | mean base Δz | mean IoU | mean roof ratio | n volEq | mean Δ block − volEq |
|---|---:|---:|---:|---:|---:|---:|
| Residential | 608 | 0.174 | 0.925 | 1.264 | 568 | 0.228 |
| NonResidential | 192 | 0.159 | 0.943 | 1.187 | 184 | −0.197 |

**Footprint IoU distribution (pairs)**

| Release | [0, 0.9) | [0.9, 0.95) | [0.95, 0.99) | [0.99, 1) | =1 |
|---|---:|---:|---:|---:|---:|
| LOD1-2019 | 27 (13.5%) | 7 (3.5%) | 0 (0%) | 0 (0%) | 166 (83%) |
| LOD1-2021 | 59 (29.5%) | 13 (6.5%) | 3 (1.5%) | 15 (7.5%) | 110 (55%) |
| LOD1-2022 | 60 (30%) | 13 (6.5%) | 4 (2%) | 16 (8%) | 107 (53.5%) |
| LOD1-2024 | 66 (33%) | 17 (8.5%) | 7 (3.5%) | 30 (15%) | 80 (40%) |

**Roof-area ratio distribution (LoD2 / LoD1, pairs)**

| Release | <1 | [1, 1.1) | [1.1, 1.3) | [1.3, 1.6) | [1.6, 2) | ≥ 2 |
|---|---:|---:|---:|---:|---:|---:|
| LOD1-2019 | 1 (0.5%) | 55 (27.5%) | 79 (39.5%) | 52 (26%) | 9 (4.5%) | 4 (2%) |
| LOD1-2021 | 10 (5%) | 53 (26.5%) | 71 (35.5%) | 51 (25.5%) | 10 (5%) | 5 (2.5%) |
| LOD1-2022 | 10 (5%) | 54 (27%) | 70 (35%) | 51 (25.5%) | 10 (5%) | 5 (2.5%) |
| LOD1-2024 | 11 (5.5%) | 58 (29%) | 67 (33.5%) | 50 (25%) | 9 (4.5%) | 5 (2.5%) |

### Run protocol

- `dotnet test DiGi.Test/DiGi.GIS.Analytical.xUnit/DiGi.GIS.Analytical.xUnit.csproj -c Release --filter "FullyQualifiedName~BuildingModel_LodComparisonBenchmark"`, the fact **alone**, three repetitions on 2026-12-15. All table figures were byte-identical across the repetitions (SHA-256 of the summary without its `generated_utc` line: `0B8D9D02BA0D6CA3D8F27355F163DCDAF748F083EE2A4E4D52D240D884A60973`; the TSV is byte-identical including the header: `82254AB5A3EA73BF8009D9046D7D01FB3436A13DC5962C1CBC55B84A4FC6648A`).
- Draw and Verify need `DIGI_TEST_MAX_DURATION=Long` and the machine conf; the default pass runs only Integrity, FixturePair and the benchmark (20 s / 18 s / 0.19 s measured for Draw / Verify / benchmark).
- The sample fixture is deterministic (seed 22, documented shuffles) and committed at `DiGi.Test/files/LoDComparisonSample.json` (SHA-256 above); `BuildingModel_LodSample_Verify` re-derives every stored scalar from the Geoportal archives.
- Machine spec captured with `Get-CimInstance` and `dotnet --version`.

### Analysis

- **Base elevation follows the LoD1 release's vertical datum — the benchmark's own datum control.** Mean `base Δz` orders itself by the LoD1 vintage against the single KRON86-era LoD2: **+0.035 m (2019) → +0.183 (2021) → +0.219 (2022) → +0.244 (2024)**, every CI excluding zero except the 2019 one being tight around it. 2019 and LoD2 share `PL-KRON86-NH` and differ by ~0.03 m — the control row; the EVRF2007-labelled releases (2021/2022) and `EPSG:9651` (2024) read higher by the KRON86→EVRF2007 step (~0.165 m mean over Poland, the same reference value used in the elevation benchmark above), plus ~0.06–0.08 m of release-specific drift. The paper can cite this as an internal replication of the datum effect on a building-matched sample — unlike the elevation benchmark, nothing here is confounded with geography or sample draw.
- **The LoD1 block height tracks the volume-equivalent mean height of the LoD2 solid, not the eaves.** `Δ block − volEq` has mean +0.09…+0.15 m with medians within ±0.02 m of zero (2019 CI [−0.06, 0.36] includes zero), while `Δ block − eaves` is +2.30…+2.36 m and `Δ block − ridge` −1.64…−1.70 m: Budynki3D LoD1 heights sit mid-roof (≈ (eaves + ridge)/2 + 0.3 m on the fixture pair), i.e. they are closer to an average-height convention than to either roof edge.
- **Roof area: LoD2 pitched roofs average 1.24–1.26× the LoD1 flat footprint** (medians 1.215–1.232, p95 ≈ 1.70, max 3.32 — the steep mountain pairs in `1217`, county mean ratio 1.636). 0.5–5.5% of pairs fall below 1, where the LoD2 photogrammetric ground/roof is smaller than the BDOT-derived LoD1 footprint.
- **Footprints agree exactly in 40–83% of pairs and drift with the LoD1 vintage.** Median IoU ≈ 1.00 in every stratum; the share of *identical* rings falls 83% (2019) → 55% → 53.5% → 40% (2024) and the mean IoU drifts 0.963 → 0.910 — consistent with each LoD1 release being rebuilt from its own BDOT10k vintage while the LoD2 ground surface is fixed (2017 CAPAP). County means span 0.815 (mountain `1217`) to 0.998 (Kraków `1261`): the disagreement concentrates where footprints were revised.
- **Quality flags: clean except three broken LoD2 meshes.** Zero `CrsSuspect`, `NoRoof`, `OpenShell`, `DegenerateFootprint`, `IoUFailed` and `ClassUnknown` in all 800 pairs. `ImplausibleVolume` flags 12 rows per stratum (3 buildings × 4 releases) — shells that close on the closure ladder but carry inverted or overlapping faces, with absurd volume-equivalent heights (89 867 m and 17 332 m on the worst two); the bounding-box bound `(MaxZ − MinZ) × BBoxArea / footprint` catches them and excludes only the volume-equivalent measures.
- **Building use barely matters** — residential vs non-residential: mean IoU 0.925 vs 0.943, roof ratio 1.264 vs 1.187, base Δz 0.174 vs 0.159 m. The LoD1/LoD2 disagreement is a property of the geometry sources, not of the building class.

---

## Adding a new benchmark

1. Add a `[Fact]` under `Facts/` in `DiGi.GIS.Analytical.xUnit` using standard test rules.
2. Implement warm-up calls prior to timing execution.
3. Add `Assert` statements verifying matching results between compared implementations.
4. Execute tests; capture machine specs using `Get-CimInstance` and `dotnet --version`.
5. Update `Benchmark.md` with qualified signatures, knobs, result tables, and analysis.
6. Commit and push to `master` on the wiki repository clone.
