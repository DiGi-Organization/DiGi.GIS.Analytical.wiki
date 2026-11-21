# Opening Generation

> **End-to-end map:** [Heat Demand Calculation](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Heat-Demand-Calculation) traces every heat-demand value through each step to its code, data source, assumptions and provenance, and defines the identity of a result (method, method version, input variant).

`Modify.GenerateOpenings` (DiGi.GIS.Analytical) places windows and doors on a `BuildingModel` from the BDOT10k data of its building. It follows the Polish rules of the building's period (DiGi-Organization/DiGi.GIS.Analytical#2, tracking).

- **Inputs:**
  - the model, which should already have its party walls split;
  - the `Building2D`;
  - an `OpeningGenerationInput`: year built and its source, address point, climate zone, panel system, options and roads (optional);
  - optionally, the neighbouring building models, measured against under § 271 and § 13;
  - optionally, the construction library and the opening-size library.
- **Outputs:**
  - windows and doors hosted on the model's walls, each with its own construction;
  - the envelope components — walls, roofs and floors — with the constructions of the same construction set, unless `AssignEnvelopeConstructions` is off;
  - an `OpeningGenerationResult` that reports what was placed and what could not be.

This page is the reference for what the tool does, what it relies on and where it stops. Each phase updates its rows when it lands. It was written on 2026-11-01 before the code, and updated the same day when phase A was implemented and its rules were read in ISAP.

| Phase | Issue | Scope | Status |
|---|---|---|---|
| A | [#8](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/issues/8) | core generator: regime, sizes, room mix, daylight ratio, sill / strip / corner rules, A0max, party walls skipped, doors, constructions, traceability, result | implemented (DiGi.GIS.Analytical 0.8.8) |
| B | [#9](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/issues/9) | neighbour rules: § 271 fire separation, § 13 daylight obstruction | implemented (DiGi.GIS.Analytical 0.8.8) |
| C | [#10](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/issues/10) | road context: § 12 ust. 10 road frontage, corner buildings, frontage lines | implemented (DiGi.GIS.Analytical 0.8.8) |
| D | [#11](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/issues/11) | envelope constructions from the same library set | implemented (DiGi.GIS.Analytical 0.8.8) |

## Rules

Status legend:
- ✅ means the rule was read in the Dz.U. text (ISAP / ELI);
- ⚠️ means it comes from a secondary source quoting the text, not yet read in ISAP;
- `DEFAULT` means a decided value with no source, to be calibrated.

Phase A read every rule it codes in the Dz.U. texts of ISAP on 2026-11-01. The acts read were:

- Dz.U. 2022 poz. 1225, the consolidated technical conditions of 2002;
- Dz.U. 2002 nr 75 poz. 690, the original conditions;
- the amendments Dz.U. 2008 nr 201 poz. 1238, Dz.U. 2013 poz. 926 and Dz.U. 2017 poz. 2285;
- Dz.U. 1995 nr 10 poz. 46, the conditions of 1994;
- Dz.U. 1980 nr 17 poz. 62, the conditions of 1980;
- Dz.U. 1928 nr 23 poz. 202, the 1928 regulation. The regimes are those of `Query.BuildingRegulation(year, designLag)` (`DiGi.Analytical.Building.Regulation`), selected by **year built − 2 years** (the design lag).

Phase B read § 209 ust. 1 (the ZL / IN / PM kinds), § 213 (the exemptions from the fire-resistance classes), § 271 and § 13 in full, all of the same consolidated text, in ISAP on 2026-11-01.

Phase C read § 12 ust. 10 on 2026-11-01 in the Dziennik Ustaw text: the wording in force is the one added by the amendment of 27 October 2023 (Dz.U. 2023 poz. 2442), which extended the exemption to a publicly accessible square. ISAP's web interface presents a human-verification step and its own banner directs machine access to `api.sejm.gov.pl` / `eli.gov.pl`, from where the consolidated text (Dz.U. 2022 poz. 1225) and the amendment were read.

### Phase A

| Rule | Source | Value by regime | Status | Option |
|---|---|---|---|---|
| Daylight ratio: glazed area (in the clear of frames) to floor area of rooms for people | § 57 ust. 2 WT 2002 and WT 1994; 1928 regulation ("at least one tenth of the floor area of the dwelling") | before 1928 and 1928: 1:10; 1961 and 1980: 1:8 (assumed); 1994 onwards: 1:8, and 1:12 for other rooms needing daylight (not used, as there are no rooms) | 1928 ✅, 1961 / 1980 `DEFAULT` (the 1980 text gives no ratio), 1994 ✅, WT 2002+ ✅ | `DaylightRatio` |
| Maximum glazed area for energy: A0max = 0.15 · Az + 0.03 · Aw, by modular (frame outline) dimensions. Az is the horizontal projection of all above-ground storeys within 5 m of the external walls, Aw the rest. | annex 2 pt 2.1.1 | Applies only to windows whose U is at least a threshold, and only to some buildings. **WT 2002 (from 2002-12-16):** single-family buildings, windows of U ≥ 2.0. **WT 2009:** residential and collective-residence buildings, U ≥ 1.5. **WT 2014:** residential, U ≥ 0.9. **From 2018-01-01:** none; the annex was replaced (Dz.U. 2017 poz. 2285) without it, so the 2017 stage is taken as having none. Not applied before 2002. The TABULA windows of 2003 onwards (U 1.1–1.5) fall below the thresholds, so the limit bites only with the `Regulation` flavour. | ✅ | `MaximumGlazedAreaThermalTransmittance`, `MaximumGlazedAreaSingleFamilyOnly` |
| Window sill: inner sill above the floor | § 301 WT 2002; the same rule in WT 1994; § 63–64 WT 1980 | ≥ 0.85 m, or ≥ 1.1 m more than 25 m above ground. The ground storey (*przyziemie*) and loggias are exempt, so the ground storey takes the size's own sill. WT 1980: 0.85 m, and above 25 m a guard to 1.1 m. Assumed before 1980. | 1980 / 1994 / 2002 ✅, earlier `DEFAULT` | `SillHeight`, `HighSillHeight`, `HighSillElevation` |
| Interstorey strip between openings on consecutive storeys | § 223, § 224 WT 2002 | ≥ 0.8 m in a multi-storey building, or a projection of ≥ 0.5 m, or projection + height ≥ 0.8 m. ≥ 1.2 m above a PM zone with Q > 1000 MJ/m² (not modelled, as the buildings are residential). The same 0.8 m is assumed before 2002. | WT 2002+ ✅, earlier `DEFAULT` | `InterstoreyStrip` |
| Entrance door, clear size (in the clear of the frame) | § 62 ust. 1 WT 2002; WT 1994 § 62 sets the 0.9 m width | ≥ 0.9 × 2.0 m; the main leaf of a double door ≥ 0.9 m. Reported, not resized. | ✅ | `DoorMinimumWidth`, `DoorMinimumHeight` |
| Window and door sizes, pane layouts, storey height, façade module | `Create.OpeningSizeLibrary_PL` (DiGi.GIS.Analytical#6, [Opening Sizes](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Opening-Sizes)) | per date range × building type × panel system | as the library tags them | the library |
| Window and door thermal values (U, g, τv) | `Query.EmbeddedConstructionLibrary_PL` (DiGi.Analytical#15, #17, [Construction Library](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Construction-Library)) | `TypicalAsBuilt` by year built (the default), or `Regulation` by design date. A missing role falls back to `TypicalAsBuilt`. | as the library tags them | `ConstructionFlavour`, `DesignLag` |
| Year built of a building predicted as 2008, the predictor's first year ([#16](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/issues/16)) | decided: 2008 only bounds the year | 1976 (TABULA period 1967–1985), source `Fallback` | `DEFAULT` | `FallbackYearBuilt` |

### Phase B

| Rule | Source | Value | Status | Option |
|---|---|---|---|---|
| Fire separation between buildings | § 271 WT 2002 (ust. 1 table, ust. 2 spread, ust. 9 no openings, ust. 11–12 angle) | The required distance is the **larger** of the two buildings' table values: ZL, IN and PM at Q ≤ 1000 MJ/m²: 8 m; PM at 1000 < Q ≤ 4000: 15 m; PM at Q > 4000: 20 m. The kind comes from `Query.FireClass(BuildingGeneralFunction?)` per § 209 ust. 1 - residential, office, commercial, education, healthcare, transport and other non-residential are ZL; agricultural production, industrial, tanks/silos/storage are PM - and PM takes its row from `FireSeparationHeatRelease` (null keeps it at Q ≤ 1000; a building of unknown kind follows a stated Q too). × 1.5 / × 2.0 when one / both buildings spread fire, marked by `BuildingModelParameter.FireSpreading` - the stock data carries no fire-resistance or construction data, so the E-class precondition of ust. 1, ust. 3 explosion rooms, ust. 4–5 E-class coverage and ust. 6–7 sprinklers are not modelled. × 0.75 when the facing walls carry no openings and neither building spreads fire (ust. 9; § 213 membership and explosion rooms not modelled, the walls read as given, before the subject's own openings are placed). Angle between the wall planes read on the side of the gap from the outward normals: parallel facing walls take the full strip, 60–120° halves it, ≥ 120° does not apply - applied to the distance, since ust. 10's strip cannot be evaluated without fire-resistance data. A wall that fails gets no openings, doors included (`FireSeparation`). | ✅ | `FireSeparationDistances`, `FireSeparationDistancePMMid`, `FireSeparationDistancePMHigh`, `FireSeparationHeatRelease`, `FireSeparationSpreadFactor_OneSide`, `FireSeparationSpreadFactor_BothSides`, `FireSeparationNoOpeningsFactor`, `FireSeparationHalfStripAngle`, `FireSeparationNoApplyAngle`, `BuildingModelParameter.FireSpreading` |
| Daylight obstruction | § 13 WT 2002 (ust. 1 sector, ust. 2 height of shading, ust. 3 slender, ust. 4 inner city) | A 60° horizontal sector from the wall line on each window axis - both usable ends, the midpoint and the axis nearest each neighbour. No obstructing part of the same building or other object closer than its height of shading: the obstructing top above the assumed lowest window sill (`SillHeight`), capped at 35 m; a mast, chimney or other object of obstructing width ≤ 3 m measured parallel to the wall answers to 10 m when that is the smaller requirement (ust. 3, without limit on its height). In inner-city development (`ObstructionInnerCityFactor` = 0.5, per the § 3 pkt 1 definition, decided by the caller from the local plan) the distances halve. Distances are measured from the wall plane, the stricter side of a wall with thickness. A wall that fails gets no windows of rooms for people (`Obstruction`); its entrance door and staircase window stay allowed. | ✅ | `ObstructionSectorAngle`, `ObstructionMaxDistance`, `ObstructionSlenderWidth`, `ObstructionSlenderDistance`, `ObstructionInnerCityFactor` |

### Phase C

| Rule | Source | Value | Status | Option |
|---|---|---|---|---|
| Plot-boundary distance does not apply on road frontage | § 12 ust. 10 WT 2002, in the wording added by Dz.U. 2023 poz. 2442: the distances of ust. 1–9 are not required when the neighbouring plot is a road plot or a publicly accessible square | A wall whose facing strip up to 4 m (the § 12 ust. 1 pkt 1 distance for a wall turned towards the boundary with windows) reaches a road polyline on the outward side and between its ends is reported as `RoadFrontage`, when nothing else restricts it. The polyline stands in for the neighbouring plot: no parcel data reaches the generator, and a publicly accessible square has no data source, so only roads are probed. | ✅ | `RoadFrontageDistance` |
| Street-façade weight on every road frontage | decided (roads never choose the entrance - DiGi.Test#7 found road proximity no better than chance) | A corner building with two road-frontage walls gets `StreetFacadeWeights` on both; the entrance stays on the address-point wall. With no roads the run is identical to a run without the input. | decision, weight `DEFAULT` | `StreetFacadeWeights` |
| Frontage line (*pierzeja*) | decided (reported only, changes no placement) | A road-frontage wall whose line also carries the walls of other buildings along the same road, with setbacks within the tolerance, is reported as a frontage line on the subject's walls under a key derived from the geometry alone; a line qualifies from `FrontageLineMinimumFronts` distinct fronts. | decision, tolerances `DEFAULT` | `FrontageLineSetbackTolerance`, `FrontageLineMinimumFronts` |

### Phase D

Phase D reads no new rule text: it hands the envelope the constructions of the library the openings already take theirs from (DiGi-Organization/DiGi.Analytical#15, #17).

| Rule | Source | Value | Status | Option |
|---|---|---|---|---|
| Envelope constructions come from the openings' construction set | `Query.EmbeddedConstructionLibrary_PL`, the same set as the openings: by year built (`TypicalAsBuilt`) or design date (`Regulation`), a role the chosen flavour lacks falling back to `TypicalAsBuilt` | Per component role: a wall carrying `ComponentParameter.PartyWall` takes `PartyWall`, a wall of the external shell `ExternalWall`, any other wall `InternalWall`; the lowest floor takes `GroundFloor`, or `FloorOverUnheated` when the run's floor boundary is `Cellar` (read from `ConstructionSet.TypologyData` — a `Regulation` set describes no typology, so the `TypicalAsBuilt` set of the same run supplies it); every other floor `IntermediateFloor`. Each distinct construction is imported once with `BuildingModel.Update(ConstructionRelationCluster, IConstruction)` — its layers and materials with it — before it is assigned. | as the library tags them | `AssignEnvelopeConstructions` |
| Roof by tilt: `FlatRoof` below 5°, `Roof` at or above it | decision, the tilt threshold of `DiGi.GIS.PostgreSQL.Modify.Update_ExternalComponentsArea` | Tilt = angle between the roof's outward shell face normal and the world up axis; a roof the external shell does not carry has no outward normal and is left alone. | decision (5° reused from the area columns) | — |
| A role the library has no construction for | a role missing from both sets of the run | Since library 1.3.0 (DiGi-Organization/DiGi.Analytical#18) every TypicalAsBuilt set has `PartyWall`, `InternalWall` and `IntermediateFloor` (layered DEFAULT assemblies, no declared U), and a Regulation run falls back to them. A role missing from both sets of the run, a construction of another kind, or a failed import or assignment leaves the component untouched and is reported in `MissingConstructionRoles`. | reported | — |

### Not checked

| Rule | Why |
|---|---|
| § 12 plot-boundary distances (4 m with openings, 3 m blank, 5 m for multi-family above 4 storeys; § 12 ust. 1a, ust. 4) | There is no parcel data in the workspace. It needs EGiB / ULDK parcels, a separate follow-up. Phase C reports where § 12 does **not** apply (road frontage under ust. 10), but it never enforces a distance. |
| § 60 sunlight (3 h on the equinoxes) | It is a check through DiGi.Solar, not a generation rule. |

## Defaults, decided not cited

These values have no source. They are set in `Create.OpeningGenerationOptions` and are the first to calibrate.

| Default | Value | How to calibrate |
|---|---|---|
| Room mix: shares of a storey's glazing target by room use | single-family and terraced: living 60 %, kitchen 25 %, bathroom 15 %; multi-family and apartment block: living 65 %, kitchen 25 %, bathroom 10 %. A use the set lists as windowless (panel-block bathrooms) gives its share to the living room. | floor plans per period, or counts per window size from façade imagery (DiGi.GIS.YOLO) |
| Habitable floor fraction: the share of floor area in rooms that need daylight | single-family 0.60, multi-family 0.65, non-residential 0.50 | GUS usable-area statistics, floor plans |
| Corner margin: the smallest distance from a wall end to a window | 0.5 m | façade imagery |
| Minimum pier: the smallest wall between two windows | 0.5 m | façade imagery |
| Staircase spacing: the façade length per staircase of a multi-family building | 15 m | estate plans, staircase door counts from imagery |
| `StreetFacadeWeight`: the weight of the front wall and of every road-frontage wall when windows are distributed | 1.5 for multi-family buildings before 1945 (frontage blocks); 1.3 for single-family buildings from 1990; 1.0 otherwise, including 1960–1990 panel blocks | the share of windows on the front from imagery |
| `FrontageLineSetbackTolerance`: the setback difference two aligned fronts still share | 1.0 m | frontage rows measured off BDOT10k streets |
| `FrontageLineMinimumFronts`: the distinct fronts an alignment needs to be reported as a frontage line | 3 | historic frontage rows in the stock |
| Head clearance: the smallest distance from a window head to the storey top | 0.30 m | the #6 storey heights and window heights |
| Storey band check: the range outside which a band is reported as a mismatch | below 2.2 m, or above 1.5 × the set's storey height | building surveys |

## Constraints: what the input must be

- **Party walls are split on the model before the call.** The tool skips every wall carrying `ComponentParameter.PartyWall`, set by `DiGi.Analytical.Building.Modify.SplitPartyWalls` from `Query.PartyWalls` (DiGi.GIS.Analytical#4, [Party Walls](Party-Walls)). A shared wall that was not split gets windows.
- **Storeys.** The tool never assumes that one space is one storey. It derives storey bands from the first source that gives one, and reports that source as `StoreySource`:

  | `StoreySource` | When | Bands |
  |---|---|---|
  | `Spaces` | the model has two or more storey spaces | the spaces' own floor-to-floor extents |
  | `Building2D` | one space, and `Building2D.Storeys` > 0 | the space's height divided into that many equal bands |
  | `Estimated` | one space, and `Storeys` = 0 or no `Building2D` | n = max(1, round(H / the set's storey height)), equal bands |
  | `Single` | no height can be read | one band, the whole wall |

  Why: the CityGML path returns a model **unsplit** (one space, full-height walls) when its derived storey height is below `StoreyHeight.Min`, and it may recut a residential model to a different count than `Building2D.Storeys`. The extruded path raises `Storeys = 0` to one storey.
  - A band lower than 2.2 m, or higher than 1.5 × the set's storey height, is reported as `StoreyHeightMismatch` and still used.
  - A window whose head would not clear the band top − 0.30 m falls back to the tallest narrower window size of the set that fits, centred in the same slot. If none fits, it is not placed, and it counts in the band's shortfall.
  - Every band uses the same positions along a wall, so windows stack.
- **Year built.** The caller passes the year and its source (`DiGi.GIS.Enums.YearBuiltSource`: `User`, `Prediction`, `Other`, `Fallback`). A user year should win over a predicted one. The source is stored on every opening, or `None` when no year is known. A missing year gives regime `Undefined` and the latest sets (TABULA's period from 2009).
- **A prediction of 2008 is not a year built** ([#16](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/issues/16)).
  - The predictor answers the first year it sees a building, and its imagery starts in 2008 (`GIS.Constants.YearBuiltPrediction.FirstYear`). So a building already standing in 2008 is predicted as 2008, which means "built in 2008 or earlier".
  - `Query.CalculationYearBuilt` replaces such a prediction with `FallbackYearBuilt` (1976, in TABULA's 1967–1985 period) and source `Fallback`, before the year selects the regime or any set. The result and every opening report the year and source calculated with.
  - A user year of 2008, a prediction of 2009 or later, and an earlier predicted year (an estimate of the retired regressor) are kept.
  - The production solve task of DiGi.GIS.PostgreSQL.Energy applies the same query.
  - 1976 is a decided default. The census period of the building's area is the intended replacement.
- **Successor regulation.** On 2026-11-01, ISAP lists the consolidated technical conditions (Dz.U. 2022 poz. 1225) as deemed repealed, changed 2026-09-21. Art. 102a–102c of Prawo budowlane allow the old rules for 18 months from 2026-09-20. `BuildingRegulation` has no value for the successor yet, so a building designed under it is treated as `PL_WT2021`. Follow-up: add the successor regime once its text is read.
- **Climate zone.** The input's zone when one is given. When it is `Undefined`, the zone of the footprint on the embedded PN-82/B-02403 map ([Climate Zones](Climate-Zones), DiGi.GIS.Analytical#7). A footprint outside the map, such as one in local coordinates, keeps `Undefined`, which takes the zone I–III limits. A batch caller sets the zone on the input from a map read once.
- **Panel system.** W-70 for every 1967–1985 apartment block, until a per-estate choice exists.
- **Non-residential buildings** take the multi-family sets of their period, as `Query.BuildingType` returns `Undefined` for them.
- **Address point.** It is optional. Without one, the front is the longest unrestricted ground-storey wall.

## Limits: what the tool does not do

| Limit | Effect |
|---|---|
| No rooms: one space per storey | The room mix places window sizes in a fixed pattern, not per real room. Bathrooms and kitchens are not where the plan has them. |
| No plot boundaries | § 12 distances are not enforced: a window may sit closer than 4 m to a boundary. Road frontage (§ 12 ust. 10) is reported, but only where the caller passes roads. |
| No balcony doors in the mix | Multi-family façades from 1946 have no balcony doors yet. The glazing is all windows. |
| No roof windows | Attics lit through the roof get nothing. The top storey of a pitched-roof house may be under-glazed. |
| No basements or attics as storeys | A cellar or an attic in a CityGML model is not a band of its own. |
| Gable walls above the top band get no windows | A gable lighting an attic room is blank. |
| A window failing `Query.IsValidHost` is dropped | On a non-rectangular wall some positions are lost. The count is reported. |
| Door placement is uncertain outside cities | Against 102 labelled entrances (DiGi.Test#7), the address-point edge gives 72 % same-side accuracy for city multi-family buildings, 52 % for city single-family buildings and about 35 % suburban and rural. Treat door orientation as uncertain there. |
| Window U is declared, not size-dependent | Until DiGi.Analytical#19 adds Ug, Uf and Ψg, every window of a set has the library's Uw, whatever its size. |
| No calibration against façade imagery | The defaults above and the #6 `DEFAULT` sizes are unchecked. |
| No § 60 sunlight check | A flat may get no direct sun. Check it with DiGi.Solar. |

## How the target and placement are computed (phase A)

1. **Target per storey band** = daylight ratio × habitable floor fraction × **footprint area** (`DiGi.Analytical.Building.Query.Footprints`), as glazed area in the clear of the frames (the pane faces of `Query.Panes`). Every band gets the same target.
2. **Room mix.**
   - The target is split over living room, kitchen and bathroom by the shares.
   - Each share becomes ⌈share × target / pane area of its size⌉ windows.
   - The windows are interleaved by largest remainder (for example L K L B L K …).
3. **A0max.** Where it applies, the window sequence is cut from the end until the frame area of all storeys fits.
4. **Distribution.**
   - The allowed walls get the windows in proportion to their free length × weight, by largest remainder; the weight is the street-façade weight of the front wall and of every road-frontage wall (phase C).
   - The free length is the wall less 2 × corner margin, less the door slots on the front wall.
   - A wall that cannot take its share passes the rest to the heaviest walls with room.
5. **Spacing.**
   - Windows are spaced evenly in each free interval, at least the minimum pier apart.
   - In a large-panel set, each window snaps to the nearest grid line of the façade module (the left edge at k × module + 17.5 mm), or the next one, where it stays clear.
6. **Vertical placement.**
   - **Ground storey:** the size's own sill.
   - **Upper storeys:** at least the option sill, or the high sill more than 25 m above the ground storey, and at least the head of the storey below plus the interstorey strip.
7. **Doors.**
   - **Single-family and terraced buildings:** one entrance door centred on the front wall.
   - **Other buildings:** ⌈front length / staircase spacing⌉ staircase entrance doors at equal spacing, with a staircase window above each on every upper storey. These do not count towards the daylight target.
   - The door slots (± the minimum pier) stay free of room windows on every storey of the front wall.
8. **Constructions.** One per distinct size, named `<kind> <w>x<h>` (`Regulation.Query.ConstructionName`), carrying the library construction's U, g and τv. Identifiers derive from stable keys, so the same model and input give the same openings.

## What the result reports

`OpeningGenerationResult` holds:
- **Keys:** the regime, the year-built source, the construction flavour, and the source texts of the opening-size set and the construction set used.
- **Per storey band:**
  - the target and achieved glazed area (pane area, in the clear of frames);
  - the window count;
  - the **shortfall**;
  - `StoreySource`, and `StoreyHeightMismatch` where it applies.

  A shortfall is a finding, not an error: in a dense historic block the rules can make 1:8 impossible.
- **Per wall:** the restriction (`None`, `PartyWall`, `TooShort`, `NotExternal`, `FireSeparation`, `Obstruction`, `RoadFrontage`).
- **Envelope:** the components whose role had no construction in the set (`MissingConstructionRoles`), keyed by the component's identifier with the role. Since library 1.3.0 (DiGi-Organization/DiGi.Analytical#18) the envelope roles are all filled, so it is normally empty. A listed component keeps whatever construction it had; the dictionary is empty when every role was filled and null when `AssignEnvelopeConstructions` was off.
- **Frontage lines:** the frontage-line key of each wall of an aligned row along a road (`FrontageLines`), or null when none qualifies. Reported only, it changes no placement.
- **Doors:** the front wall and the rule that chose it (`AddressPoint` or `LongestEdge`), each door below the § 62 minimum, and windows dropped by `IsValidHost`.

Every generated opening carries `OpeningParameter` values: `BuildingRegulation`, `YearBuiltSource`, `ConstructionFlavour`, `OpeningKind`, `RoomUse` and `GeneratedBy`. So a run can be traced and redone when a user year arrives.

## Related

* [Party Walls](Party-Walls): the shared walls the tool skips.
* [Opening Sizes](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Opening-Sizes): the sizes and pane layouts it places.
* [Construction Library](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Construction-Library): the thermal values its constructions copy.
* [Required Standards](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Required-Standards): the norms behind the libraries.
