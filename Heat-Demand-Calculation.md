# Heat Demand Calculation

This page traces a stored heat-demand value back to the code and data that produced it. Each step of the calculation of a GIS building appears once below, with:
- the code member that performs it;
- the data it reads;
- what it assumes rather than measures;
- the field that records it on the stored result.

The detailed pages are linked from each step.

It belongs to the **Heat Demand Method Identity** feature, tracked in [DiGi.GIS.Analytical#19](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/issues/19). The calculation itself is the Monthly Heat Demand feature, tracked in [DiGi.Analytical#10](https://github.com/DiGi-Organization/DiGi.Analytical/issues/10).

> [!IMPORTANT]
> The result is an **estimate for a typical building of its type, period and use**, not an audit of the real building. Windows, doors, constructions and usage are **generated from rules and statistics**, not measured. See [Assumed, not measured](#assumed-not-measured).

## Identity: method, method version, input variant

A stored result is identified by three values. Results that differ in any one of them are stored side by side and compared, never mixed.

| Axis | Member | Meaning | Values |
|---|---|---|---|
| Method | `DiGi.Analytical.Building.Energy.Classes.HeatDemandResult.HeatDemandMethod` (`DiGi.Analytical.Building.Energy.Enums.HeatDemandMethod`) | The engine and equations that computed the numbers | `Monthly = 1` |
| Method version | `HeatDemandResult.MethodVersion` | The revision *within* that method: its defaults, rules and equations | Monthly: `DiGi.Analytical.Building.Energy.Constants.Default.HeatDemandMethodVersion` = 1 |
| Input variant | `DiGi.GIS.Analytical.Energy.Classes.BuildingHeatDemandResult.HeatDemandInputVariant` (`DiGi.GIS.Analytical.Energy.Enums.HeatDemandInputVariant`) | How the building model and its inputs were assembled before the calculation | `Generated = 1` |

- **The integers never change.** They are what is stored and sent. A new engine (the hourly method of PN-EN ISO 52016-1, EnergyPlus, a calibrated method) or a new input set (surveyed openings, a retrofit state, metered calibration) is a new member.
- **Comparing** (per building: `GET /gis/buildingheatdemand/byreferences?countyid=…&references=…`; per county: `summariesbycountyids` with `method` and `inputvariant`):
  - two methods on the same inputs: fix the input variant;
  - two input sets: fix the method and the method version.
- **Old JSON:** a result serialized before these members existed reads as `Monthly` and `Generated`, the only values there were.
- **Storage:** the method and the input variant are part of the `building_heat_demand` key ([DiGi.GIS.PostgreSQL#152](https://github.com/DiGi-Organization/DiGi.GIS.PostgreSQL/issues/152)). Every read except the comparison read `GetAllItemsByReferencesAsync` takes one method and one input variant, `Monthly` and `Generated` by default. Over the API ([DiGi.GIS.WebAPI#104](https://github.com/DiGi-Organization/DiGi.GIS.WebAPI/issues/104)), `summariesbycountyids` takes `method` and `inputvariant` (integers, default 1 and 1), and `byreferences` is the comparison route.

### Registered methods

| Method | Engine | What it assumes | Detail |
|---|---|---|---|
| `Monthly` (1) | `DiGi.Analytical.Building.Energy.Create.HeatDemandResult` | The PN-EN ISO 52016-1 monthly quasi-steady balance, with equations as reproduced in ISO/FDIS 13790:2007. It assumes one continuously heated zone at the thermostat lower limit, monthly means only (no schedules and no intermittent heating), and adiabatic party walls. | [Heat Demand: Methods](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Heat-Demand#methods) |

### Registered input variants

| Input variant | Assembled by | What it assumes |
|---|---|---|
| `Generated` (1) | `DiGi.GIS.Analytical.Energy.Create.HeatDemandPreparationResult` | Openings and envelope constructions follow the Polish rules and construction sets of the year built. Usage is the standard-use profile of the building's function, scaled to the occupancy estimate. Nothing is surveyed. |

## Entry points

| Code | What it does |
|---|---|
| `DiGi.GIS.Analytical.Energy.Create.HeatDemandPreparationResult` | Steps 1 to 9 on a copy of the stored model. It returns what the engine runs on, and is what the EnergyPlus cross-check exports. |
| `DiGi.GIS.Analytical.Energy.Create.BuildingHeatDemandResult` | The preparation plus the engine (step 10), with the provenance of every input. |
| `DiGi.GIS.PostgreSQL.Energy.Classes.PostgreSQLBuildingHeatDemandSolveTask` | The county batch. It reads the inputs of every building of a county part, calculates them in parallel and writes steps 11 and 12. Run from the tray as "Solve building heat demand". |

## Pipeline

In the table below, "Recorded in" names the provenance on the stored result. `B.` is `BuildingHeatDemandResult`, and `H.` is its nested `HeatDemandResult`.

| # | Step | Code | Data read | Assumed or defaulted | Recorded in | Detail |
|---|---|---|---|---|---|---|
| 1 | Footprint, function, storeys | `DiGi.GIS.Classes.Building2D` | `building_2d`, from BDOT10k | Function and storey count as mapped in BDOT10k | `B.Reference`, `B.CountyId` | - |
| 2 | 3D building model | `DiGi.GIS.Analytical.Create.BuildingModel` (from the national 3D building model) | `building_model` | Geometry as published; the model is unsplit and has no openings | `B.BuildingModelId` | - |
| 3 | Year built | `DiGi.GIS.Analytical.Query.CalculationYearBuilt` | `building_data`: user year, YOLO prediction, census year | A prediction that only bounds the year (2008) takes the **census year built of the building's area** (`DiGi.GIS.Query.CensusYearBuilt`: the median construction period of occupied dwellings in the gmina or Warsaw district, NSP 2021). Without one it falls back to **1976**. | `B.YearBuilt`, `B.YearBuiltSource` (`Census` = 4) | [DiGi.GIS.Analytical#17](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/issues/17) |
| 4 | Party walls | `DiGi.Analytical.Building.Query.PartyWalls`, `DiGi.Analytical.Building.Modify.SplitPartyWalls` | Neighbouring `building_model` rows within the solve task's neighbour radius | Shared pieces are **adiabatic** | (in the model) | [Party Walls](Party-Walls) |
| 5 | Climate zone | `DiGi.GIS.Analytical.Query.ClimateZone` | Climate-zone map | The input's zone when it names one, else the zone of the footprint | `HeatDemandPreparationResult.ClimateZone` | [Climate Zones](Climate-Zones) |
| 6 | Regime, building type, opening sizes | `DiGi.Analytical.Building.Regulation.Query.BuildingRegulation`, `DiGi.GIS.Analytical.Query.BuildingType`, `DiGi.Analytical.Building.Regulation.Create.OpeningSizeLibrary_PL` | Year built (step 3), function, party walls | The regulations in force at the year built, with a design lag. A non-residential building takes the multi-family sets. | `B.BuildingType` | [Opening Sizes](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Opening-Sizes) |
| 7 | **Windows and doors** | `DiGi.GIS.Analytical.Modify.GenerateOpenings`, per storey band `DiGi.GIS.Analytical.Query.StoreyBands` | Address point, roads, neighbours | **Generated, not surveyed.** Glazed area = daylight ratio × habitable floor fraction × footprint, per storey. The sizes come from the opening-size set of the period. Windows are spread over the walls that § 271 (fire separation) and § 13 (obstruction) allow. One entrance door on the wall nearest the address point. | `OpeningGenerationResult` in the preparation | [Opening Generation](Opening-Generation) |
| 8 | **Envelope constructions and U-values** | `DiGi.GIS.Analytical.Modify.GenerateOpenings` (phase D), roles `DiGi.Analytical.Building.Regulation.Query.ConstructionRoles`, library `DiGi.Analytical.Building.Regulation.Query.EmbeddedConstructionLibrary_PL` | Construction library | **As built in the year built:** the TypicalAsBuilt set, or the Regulation set when the run's flavour says so. No retrofit, no added insulation, no replaced windows. | `B.ConstructionFlavour`, `B.ConstructionLibraryVersion`, `B.ConstructionSetSource` | [Construction Library](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Construction-Library) |
| 9a | TABULA typology data | `DiGi.Analytical.Building.Regulation.Classes.TypologyData` of the TypicalAsBuilt set of the year built | Construction library | F_w, ΔU_tb, F_f, floor boundary, R_add and b. Where TABULA gives none, the `HeatDemandOptions` fallbacks apply (F_w 0.90, ΔU_tb 0.10, F_f 0.30). | `H.Sources` | [Heat Demand: Defaults](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Heat-Demand#defaults-heatdemandoptions-constantsdefault) |
| 9b | **Usage and occupancy** | `DiGi.GIS.Analytical.Modify.AssignInternalConditions`, usage type `DiGi.GIS.Analytical.Query.UsageType`, condition `DiGi.Analytical.Building.HVAC.Create.InternalCondition` | `occupancy_data_building_2d` (persons and the floor area they share) | **The standard-use profile** of the BDOT10k function. Without a usage type, the fallback is multi-family or office, marked `fallback`. It sets the heating set-point (PL-WT § 134 ust. 2), internal gains (PL-376 Table 26), outdoor airflow and infiltration by year built (PL-376 eq. 70), scaled to the occupancy. **Heating is continuous** at the lower limit; there are no hourly schedules. | `B.UsageSource` | [Usage Profile Assignment](Usage-Profile-Assignment), [Usage Profiles](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Usage-Profiles) |
| 9c | Monthly climate | `DiGi.GIS.Analytical.Energy.Create.MonthlyClimate`; temperatures `DiGi.Weather.Query.MonthlyMeanDryBulbTemperatures`; irradiation `DiGi.GIS.Analytical.Solar.Query.MonthlyIrradiations` | The EPW of the solar result (`epw_file`), the stored solar result (`building_solar_radiation`) | The design and mean annual temperatures of the climate zone. A surface with no stored solar surface takes the open-sky irradiation of its orientation, and is counted. | `B.WeatherSourceType`, `B.WeatherSourceId`, `B.SolarSource`, `B.SolarSolverVersion`, `B.SolarRadius`, `B.MatchedSurfaceCount`, `B.UnshadedSurfaceCount` | [Heat Demand Assembly: Monthly climate](Heat-Demand-Assembly#monthly-climate) |
| 10 | **Calculation** | `DiGi.Analytical.Building.Energy.Create.HeatDemandResult` (method `Monthly`) | The prepared model, the monthly climate, the TABULA data, `HeatDemandOptions` | The defaults marked `DEFAULT` in `Constants.Default` are uncalibrated, for example the opaque solar absorptance of 0.6. A component with an unknown U is **excluded, never counted as 0**. | `H.HeatDemandMethod`, `H.MethodVersion`, `H.Method`, `H.Sources`, `H.ExcludedComponents`, `H.GlazingFallbackCount`, `H.MissingIrradiationCount`; `B.HeatDemandInputVariant` | [Heat Demand](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Heat-Demand) |
| 11 | Storage | `DiGi.GIS.PostgreSQL.Energy.Classes.BuildingHeatDemandPostgreSQLConverter.UpdateAsync` (`building_heat_demand`); `DiGi.GIS.PostgreSQL.Energy.Modify.Update_HeatDemand` (`building_data`, the primary result) | - | `building_data` holds one primary result per building, with its method and input variant; `building_heat_demand` holds every method, method version and input variant | `B.CreatedAt` (stamped by the writer) | [Heat Demand (storage)](https://github.com/DiGi-Organization/DiGi.GIS.PostgreSQL/wiki/Heat-Demand) |
| 12 | API | `DiGi.GIS.WebAPI.Classes.BuildingHeatDemandController`: `GET /gis/buildingheatdemand/summariesbycountyids` (one method and input variant: `method`, `inputvariant`, default 1 and 1) and `GET /gis/buildingheatdemand/byreferences` (the comparison route: every stored result of the given buildings, each labelled) | `building_heat_demand`, through `DiGi.GIS.PostgreSQL.Query.BuildingHeatDemandCountyResultsAsync` and `BuildingHeatDemandObjectsAsync` (no energy engine in the host) | County summaries by building type and year-built band; per-building results for comparison | The labels of `byreferences` are the key columns written into each object | `/swagger/gis/swagger.json` |

## Assumed, not measured

These are inputs no data source gives per building. They are generated, so they are the first place to look when a result looks wrong, and the place where a future input variant would replace generated values with surveyed ones.

| Input | How it is obtained now | What it misses |
|---|---|---|
| Windows and doors | Generated from the regulations and opening-size sets of the period (step 7) | Real glazing ratio, real window positions, later enlargements |
| Window and door U-values and g | The construction set of the year built (step 8) | Replaced windows |
| Walls, roofs and floors | As built in the year built (step 8) | Thermal retrofits, added insulation |
| Thermal bridges, frame fraction, F_w | TABULA, else defaults (step 9a) | Building-specific detailing |
| Occupancy | Estimate in `occupancy_data_building_2d` | Actual occupants, vacancy |
| Usage, set-point, internal gains | Standard-use profile of the function (step 9b) | Actual behaviour; night setback; intermittent heating (the monthly method uses continuous heating) |
| Infiltration and ventilation | By year built and the profile (step 9b) | Measured airtightness, mechanical ventilation |
| Year built | User, YOLO prediction, census year of the area, or 1976 (step 3) | Exact year for a predicted or census-derived building |
| Opaque solar absorptance 0.6, wall thickness 0.30 m, ΔU_tb 0.10 | `DEFAULT` members of `Constants.Default` | Calibration against measured consumption |

**Not needed by this method:** hourly occupancy schedules. The monthly method uses the monthly mean of each profile, so a schedule would not change its result. A schedule becomes an input only for an hourly method, which would be a new `HeatDemandMethod`.

## Related

- [Heat Demand Assembly](Heat-Demand-Assembly): steps 1 to 10 in detail, the preparation result, the monthly climate, the provenance.
- [Opening Generation](Opening-Generation), [Party Walls](Party-Walls), [Usage Profile Assignment](Usage-Profile-Assignment), [Climate Zones](Climate-Zones).
- DiGi.Analytical: [Heat Demand](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Heat-Demand) (the method, its methods table, defaults, decisions, gaps), [Usage Profiles](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Usage-Profiles), [Required Standards](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Required-Standards).
- DiGi.GIS.PostgreSQL: [Heat Demand](https://github.com/DiGi-Organization/DiGi.GIS.PostgreSQL/wiki/Heat-Demand) (the table, the batch run, the county summary).
