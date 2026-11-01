# Opening Generation

`Modify.GenerateOpenings` (DiGi.GIS.Analytical) places windows and doors on a `BuildingModel` from the BDOT10k data of its building. It follows the Polish rules of the building's period (DiGi-Organization/DiGi.GIS.Analytical#2).

- **Inputs:**
  - the model, which should already have its party walls split;
  - the `Building2D`;
  - an `OpeningGenerationInput`: year built and its source, address point, climate zone, panel system and options;
  - optionally, the construction library and the opening-size library.
- **Outputs:**
  - windows and doors hosted on the model's walls, each with its own construction;
  - an `OpeningGenerationResult` that reports what was placed and what could not be.

This page is the reference for what the tool does, what it relies on and where it stops. Each phase updates its rows when it lands. It was written on 2026-11-01, before any of the code.

| Phase | Issue | Scope | Status |
|---|---|---|---|
| A | #2 A (sub-issue) | core generator: regime, sizes, room mix, daylight ratio, sill / strip / corner rules, A0max, party walls skipped, doors, constructions, traceability, result | planned |
| B | #2 B | neighbour rules: § 271 fire separation, § 13 daylight obstruction | planned |
| C | #2 C | road context: § 12 ust. 10 road frontage, corner buildings, frontage lines | planned |
| D | #2 D | envelope constructions from the same library set | planned |

## Rules

Status legend:
- ✅ means the rule was read in the Dz.U. text (ISAP / ELI);
- ⚠️ means it comes from a secondary source quoting the text, not yet read in ISAP;
- `DEFAULT` means a decided value with no source, to be calibrated.

Phase A reads every ⚠️ rule it codes in ISAP and re-marks it here. The regimes are those of `Query.BuildingRegulation(year, designLag)` (`DiGi.Analytical.Building.Regulation`), selected by **year built − 2 years** (the design lag).

### Phase A

| Rule | Source | Value by regime | Status | Option |
|---|---|---|---|---|
| Daylight ratio: glazed area (in the clear of frames) to floor area of rooms for people | § 57 ust. 2 WT 2002; 1928 regulation (Dz.U. 1928 nr 23 poz. 202) | before 1928 and 1928: 1:10; 1961 and 1980: 1:8 (assumed); 1994: 1:8; WT 2002 onwards: 1:8, and 1:12 for other rooms needing daylight | 1928 ⚠️, 1961 / 1980 `DEFAULT`, 1994 ⚠️, WT 2002+ ⚠️ | `DaylightRatio` |
| Maximum glazed area for energy: A0max = 0.15 · Az + 0.03 · Aw. Az is the floor area within 5 m of the external walls, Aw the rest. | annex 2 pt 2.1 WT 2002, from the 2008 amendment | WT 2009 onwards; whether the 2014 / 2017 / 2021 stages keep it is to verify. Not applied before 2009. | ⚠️ | `MaximumGlazedArea` (on / off) |
| Window sill: inner sill above the floor | WT 2002, Dział VII (the paragraph is to verify) | ≥ 0.85 m, or ≥ 1.1 m more than 25 m above ground; the ground storey and loggias are exempt. The same values are assumed before 2002. | WT 2002+ ⚠️, earlier `DEFAULT` | `SillHeight`, `HighSillHeight`, `HighSillElevation` |
| Interstorey strip between openings on consecutive storeys | § 223, § 224 WT 2002 | ≥ 0.8 m, or a projection whose depth + height ≥ 0.8 m; ≥ 1.2 m for PM with Q > 1000 MJ/m². The same 0.8 m is assumed before 2002. | WT 2002+ ⚠️, earlier `DEFAULT` | `InterstoreyStrip` |
| Entrance door, clear size | § 62 WT 2002 | ≥ 0.9 × 2.0 m; the main leaf of a double door ≥ 0.9 m. Reported, not enforced, for sets before 2003. | ⚠️ | `DoorMinimumWidth`, `DoorMinimumHeight` |
| Window and door sizes, pane layouts, storey height, façade module | `Create.OpeningSizeLibrary_PL` (DiGi.GIS.Analytical#6, [Opening Sizes](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Opening-Sizes)) | per date range × building type × panel system | as the library tags them | the library |
| Window and door thermal values (U, g, τv) | `Query.EmbeddedConstructionLibrary_PL` (DiGi.Analytical#15, #17, [Construction Library](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Construction-Library)) | `TypicalAsBuilt` by year built (the default), or `Regulation` by design date. A missing role falls back to `TypicalAsBuilt`. | as the library tags them | `ConstructionFlavour`, `DesignLag` |

### Phase B

| Rule | Source | Value | Status | Option |
|---|---|---|---|---|
| Fire separation between buildings | § 271 WT 2002 | ZL / IN / PM with Q ≤ 1000: 8 m; PM 1000–4000: 15 m; PM > 4000: 20 m. +50 % / +100 % when one / both walls or roofs spread fire; −25 % when the facing walls have no openings. Walls at 60–120° take half the strip; at ≥ 120° the rule does not apply. A wall that fails gets no openings. | ⚠️ (the § 213 scope and the single-family exceptions are to verify) | fire distance table |
| Daylight obstruction | § 13 WT 2002 | A 60° horizontal sector from the inner wall face on the window axis. No obstruction closer than its height above the lowest sill (capped at 35 m), or 35 m when taller. Masts and chimneys ≤ 3 m wide: ≥ 10 m. Inner-city development halves the distances. A wall that fails gets no windows of rooms for people. | ⚠️ | § 13 angle, cap, inner-city factor |

### Phase C

| Rule | Source | Value | Status |
|---|---|---|---|
| Plot-boundary distance does not apply on road frontage | § 12 ust. 10 WT 2002 | A wall whose facing 4 m strip reaches a road polyline is reported as road frontage. | ⚠️ |

### Not checked

| Rule | Why |
|---|---|
| § 12 plot-boundary distances (4 m with openings, 3 m blank, 5 m for multi-family above 4 storeys; § 12 ust. 1a, ust. 4) | There is no parcel data in the workspace. It needs EGiB / ULDK parcels, a separate follow-up. |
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
| `StreetFacadeWeight`: the weight of the front wall when windows are distributed | 1.5 for multi-family buildings before 1945 (frontage blocks); 1.3 for single-family buildings from 1990; 1.0 otherwise, including 1960–1990 panel blocks | the share of windows on the front from imagery |
| Head clearance: the smallest distance from a window head to the storey top | 0.30 m | the #6 storey heights and window heights |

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
  - A window whose head would not clear the band top − 0.30 m falls back to the next lower size of the same room use. If none fits, it is not placed, and it counts in the band's shortfall.
  - Every band uses the same positions along a wall, so windows stack.
- **Year built.** A user year wins over a predicted one, and the source is stored on every opening. A missing year gives regime `Undefined` and today's `TypicalAsBuilt` set; the result says so.
- **Climate zone.** `Undefined`, which takes the zone I–III window limits, until DiGi.GIS.Analytical#7 assigns zones.
- **Panel system.** W-70 for every 1967–1985 apartment block, until a per-estate choice exists.
- **Non-residential buildings** take the multi-family sets of their period, as `Query.BuildingType` returns `Undefined` for them.
- **Address point.** It is optional. Without one, the front is the longest unrestricted ground-storey wall.

## Limits: what the tool does not do

| Limit | Effect |
|---|---|
| No rooms: one space per storey | The room mix places window sizes in a fixed pattern, not per real room. Bathrooms and kitchens are not where the plan has them. |
| No plot boundaries | § 12 is not checked: a window may sit closer than 4 m to a boundary. |
| No balcony doors in the mix | Multi-family façades from 1946 have no balcony doors yet. The glazing is all windows. |
| No roof windows | Attics lit through the roof get nothing. The top storey of a pitched-roof house may be under-glazed. |
| No basements or attics as storeys | A cellar or an attic in a CityGML model is not a band of its own. |
| Gable walls above the top band get no windows | A gable lighting an attic room is blank. |
| A window failing `Query.IsValidHost` is dropped | On a non-rectangular wall some positions are lost. The count is reported. |
| Door placement is uncertain outside cities | Against 102 labelled entrances (DiGi.Test#7), the address-point edge gives 72 % same-side accuracy for city multi-family buildings, 52 % for city single-family buildings and about 35 % suburban and rural. Treat door orientation as uncertain there. |
| Window U is declared, not size-dependent | Until DiGi.Analytical#19 adds Ug, Uf and Ψg, every window of a set has the library's Uw, whatever its size. |
| No calibration against façade imagery | The defaults above and the #6 `DEFAULT` sizes are unchecked. |
| No § 60 sunlight check | A flat may get no direct sun. Check it with DiGi.Solar. |

## What the result reports

`OpeningGenerationResult` holds:
- **Keys:** the regime, the year-built source, the construction flavour, and the source texts of the opening-size set and the construction set used.
- **Per storey band:**
  - the target and achieved glazed area (pane area, in the clear of frames);
  - the window count;
  - the **shortfall**;
  - `StoreySource`, and `StoreyHeightMismatch` where it applies.

  A shortfall is a finding, not an error: in a dense historic block the rules can make 1:8 impossible.
- **Per wall:** the restriction (`None`, `PartyWall`, `TooShort`, `NotExternal`; phases B and C add `FireSeparation`, `Obstruction` and `RoadFrontage`).
- **Doors:** the front wall and the rule that chose it (`AddressPoint` or `LongestEdge`), each door below the § 62 minimum, and windows dropped by `IsValidHost`.

Every generated opening carries `OpeningParameter` values: `BuildingRegulation`, `YearBuiltSource`, `ConstructionFlavour`, `OpeningKind`, `RoomUse` and `GeneratedBy`. So a run can be traced and redone when a user year arrives.

## Related

* [Party Walls](Party-Walls): the shared walls the tool skips.
* [Opening Sizes](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Opening-Sizes): the sizes and pane layouts it places.
* [Construction Library](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Construction-Library): the thermal values its constructions copy.
* [Required Standards](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Required-Standards): the norms behind the libraries.
