# Heat Demand Assembly

> **End-to-end map:** [Heat Demand Calculation](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Heat-Demand-Calculation) traces every heat-demand value through each step to its code, data source, assumptions and provenance, and defines the identity of a result (method, method version, input variant).

`DiGi.GIS.Analytical.Energy` turns a stored GIS building into the inputs of the heat-demand engine and runs it (DiGi-Organization/DiGi.GIS.Analytical#14). It is part of the Monthly Heat Demand feature tracked by [DiGi.Analytical#10](https://github.com/DiGi-Organization/DiGi.Analytical/issues/10). The engine and its method are described on [Heat Demand](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Heat-Demand).

```csharp
BuildingHeatDemandResult? result = buildingModel.BuildingHeatDemandResult(
    building2D, buildingInformation, heatDemandInput, buildingModels_Neighbour,
    buildingSolarRadiationResult, weather, heatDemandContext);
```

The first five steps below are also available on their own (DiGi-Organization/DiGi.GIS.Analytical#15):

```csharp
HeatDemandPreparationResult? prepared = buildingModel.HeatDemandPreparationResult(
    building2D, buildingInformation, heatDemandInput, buildingModels_Neighbour,
    buildingSolarRadiationResult, weather, heatDemandContext);
```

`BuildingHeatDemandResult` is exactly that preparation plus the engine: it calls `Create.HeatDemandPreparationResult` and runs `DiGi.Analytical.Building.Energy.Create.HeatDemandResult` on what comes back. The EnergyPlus cross-check (DiGi-Organization/DiGi.EnergyPlus#1) exports the preparation rather than rebuilding the steps, so it cannot drift from the engine.

## Inputs

| Input | What it holds | Where it comes from |
|---|---|---|
| `BuildingModel` | the stored model, unsplit, with no openings or constructions | `building_model` |
| `Building2D` | function, storeys, footprint and reference | `building_2d` |
| `BuildingInformation` | coordinates and UTC offset, to position the sun | `Modify.UpdateBuildingInformation` |
| `HeatDemandInput` (per building) | `OpeningGenerationInput`: year built and its source, address point, climate zone, panel system, options (the construction flavour among them), roads.<br>`OccupancyData` and its source.<br>County id.<br>The weather source, used only without a solar result. | `building_data`, `occupancy_data_building_2d` |
| Neighbours | the models of the adjacent buildings | `building_model` |
| `BuildingSolarRadiationResult` | stored shading factors, normals and visibilities of each external wall and roof | `building_solar_radiation`, read with its factors |
| `Weather` | the EPW of the solar result: temperatures and irradiation describe the same year | `epw_file` |
| `HeatDemandContext` (per batch) | construction library, opening-size library, climate-zone map, `HeatDemandOptions` | read once per batch |

## Steps

`Create.HeatDemandPreparationResult` works on a copy of the stored model and returns steps 1 to 5 as a `HeatDemandPreparationResult` (DiGi-Organization/DiGi.GIS.Analytical#15); `Create.BuildingHeatDemandResult` then runs step 6, the engine, on what comes back.

1. **Copy.** The copy is made with the `BuildingModel` copy constructor. A model from `Core.Query.Clone` shares its relations with the original, so the split in step 2 would also split the stored model.
2. **Party walls.** `Query.PartyWalls` against the neighbours, then `Modify.SplitPartyWalls`. The shared pieces carry `ComponentParameter.PartyWall` and are adiabatic.
3. **Openings and constructions.** `Modify.GenerateOpenings` places the windows and doors and gives the envelope its constructions. The roles come from `Regulation.Query.ConstructionRoles`, the same rules the engine uses.
4. **Internal conditions.** `Modify.AssignInternalConditions`, scaled to the occupancy.
5. **Climate.** `Create.MonthlyClimate` (below).
6. **Engine.** `DiGi.Analytical.Building.Energy.Create.HeatDemandResult` runs with the `TypologyData` of the TypicalAsBuilt set of the year built. This is `OpeningGenerationResult.TypologyData`: exactly the set the openings and envelope were resolved with, and the TypicalAsBuilt set even when the constructions come from a Regulation set.

## Preparation result

`HeatDemandPreparationResult` carries what the engine ran on (DiGi-Organization/DiGi.GIS.Analytical#15):

| Member | Content |
|---|---|
| `BuildingModel` | the prepared copy: party walls split, openings and envelope constructions placed, internal conditions assigned |
| `OpeningGenerationResult` | what `GenerateOpenings` did: year built and its source, construction set and flavour, `TypologyData` |
| `MonthlyClimate` | as passed to the engine; null when the weather holds no record - the model, the openings and the internal conditions are still prepared |
| `ClimateZone` | the zone used: the input's when it names one, else the zone of the footprint |
| `ConstructionLibraryVersion` | the version of the construction library the constructions were taken from - the context's library, or the embedded one |
| `MatchedSurfaceCount`, `UnshadedSurfaceCount` | as counted by the monthly climate |
| `UsageSource` | the usage source of the first space that has one |
| `HeatDemandInputVariant` | how the inputs were assembled: `Generated` (DiGi-Organization/DiGi.GIS.Analytical#20) |

`Create.BuildingHeatDemandResult` takes its construction, climate and usage provenance from this preparation; identity, weather and solar provenance still come from its inputs. Every property hands out a copy, so a consumer that prepares its own export never mutates the result it holds.

## Monthly climate

**Temperatures.** The 12 monthly means of the weather's dry bulb temperature (`Weather.Query.MonthlyMeanDryBulbTemperatures`). The design and mean annual temperatures are those of the climate zone: the input's when it names one, else the zone of the footprint.

**Irradiation.** Every wall and roof of the external shell gets 12 monthly values in kWh/m², party walls excepted. They come from `Solar.Query.MonthlyIrradiations`, which uses the hourly math of the solar solve summed per month.

- **Months.** An hour's month is that of its mid-hour instant (`SolarReferenceDateTime`). The last hour of a month, which an EPW file stamps 00:00 of the next one, therefore stays in its month, as it does for the temperatures.
- **Source of each surface's values**, in this order:
  1. **Stored surface of the same component.** Matched by identifier only. The stored reference also names the component's type, and the split rebuilds a `CurveWall` as a `SurfaceWall` under the same identifier.
  2. **Split piece.** `SplitPartyWalls` keeps the wall's identifier on its first external piece. Every further external piece is new; it takes the stored surface of the wall it was split from: the coplanar wall of the stored model (normals within `Tolerance.Angle`) whose face contains the piece's internal point within `Tolerance.MacroDistance`. The piece gets that wall's mean irradiation per m². That mean includes the part the neighbour now covers, which is shaded, so the piece is slightly underestimated. Counted in `MatchedSurfaceCount`.
  3. **Unshaded.** With no stored surface, or no solar result, the irradiation of the surface's orientation and tilt under an open sky from the same weather (no shading, visibilities 1). Counted in `UnshadedSurfaceCount`.
- **Totals.** The 12 months add up to the `Irradiation` a rebuild from the stored factors gives. They match the solved `Irradiation` only within the quantization of the stored factors, at most 0.5/255 of the open-sky irradiation per hour.

## Provenance

`BuildingHeatDemandResult` records:

| What | Fields |
|---|---|
| Identity | reference, county id, building model id |
| Weather | weather source type and id |
| Solar | solar source (`Shaded` with a stored result, `Unshaded` without), solver version and radius, matched and unshaded surface counts |
| Constructions | construction flavour, construction-library version, construction-set source, building type |
| Year built | the year and its source |
| Usage | usage source, a fallback rule included |
| Input variant | `HeatDemandInputVariant`, taken from the preparation: `Generated`. With the method and version of the nested `HeatDemandResult`, the identity of the result ([Heat Demand Calculation](Heat-Demand-Calculation#identity-method-method-version-input-variant)) |
| Result | the nested `HeatDemandResult`, which carries its own source per value |

`CreatedAt` is left for the writer to stamp, as for a solar result.

## Hosts

`DiGi.GIS.Analytical.Energy` references by `HintPath`:
- `DiGi.Analytical.Building.Energy`
- `DiGi.Analytical.Building.HVAC`
- `DiGi.Analytical.Building.Regulation`
- `DiGi.Weather`

A host re-declares the NuGet dependencies of those assemblies: `SolarCalculator` (DiGi.Solar), `ProjNET4GeoAPI` (DiGi.GIS) and `QuikGraph` (DiGi.Geometry). See `Coding - Host Dependencies.md`.

## Limits

- A split piece takes the irradiation per m² of its whole original wall (above).
- Solar hours skip 29 February, while the temperatures of a leap-year weather file include it.
- A month without a valid temperature makes the engine return null, so the building has no result.
- Storage, the county batch and the tray task are DiGi-Organization/DiGi.GIS.PostgreSQL#143 and DiGi.GIS.PostgreSQL.UI#49.
- The EnergyPlus cross-check is DiGi-Organization/DiGi.EnergyPlus#1.
