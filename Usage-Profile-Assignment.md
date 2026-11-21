# Usage Profile Assignment

> **End-to-end map:** [Heat Demand Calculation](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Heat-Demand-Calculation) traces every heat-demand value through each step to its code, data source, assumptions and provenance, and defines the identity of a result (method, method version, input variant).

How `DiGi.GIS.Analytical` gives every space of a GIS building model its standard-use internal condition (DiGi-Organization/DiGi.Analytical#9). The values themselves, their sources and the gaps against the Polish standards are on [Usage Profiles](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Usage-Profiles).

## Usage

```csharp
BuildingModel? buildingModel = Create.BuildingModel(building2D);
buildingModel.AssignInternalConditions(building2D, occupancyData, yearBuilt, "occupancy_data_building_2d");
```

`Modify.AssignInternalConditions` runs these steps in order:
1. `Query.UsageType` maps the building to a usage type.
2. `Create.UsageProfile` builds that type's usage profile.
3. `Create.InternalCondition` turns it into an internal condition.
4. `Modify.AssignInternalCondition` assigns the condition to every space.

It returns `true` when every space was assigned.

## BDOT10k function → usage type (`Query.UsageType`)

**Specific functions first.** When several specific functions name a usage, the first in this order wins:
1. MultiFamily
2. SingleFamily
3. CollectiveResidence
4. Healthcare
5. Education
6. Sport
7. Gastronomy
8. Retail
9. Office
10. Production
11. Storage

People living in a building outweigh what else it is used for, and a building with both single- and multi-family functions is multi-family.

| Usage type | Specific functions |
|---|---|
| SingleFamily | `single_family_building` |
| MultiFamily | `multi_family_building` |
| CollectiveResidence | `student_dormitory`, `boarding_school_dormitory`, `social_care_home`, `childrens_home`, `juvenile_shelter`, `homeless_shelter`, `tourist_shelter`, `monastery`, `monastery_house`, `retreat_house`, `parish_house`, `hotel`, `motel`, `workers_hotel`, `guesthouse`, `barracks`, `prison`, `prison_or_correctional_facility`, `correctional_facility`, `remand_prison` |
| Healthcare | `hospital`, `healthcare_facility`, `hospice`, `emergency_medical_service_unit`, `blood_donation_station`, `sanitary_epidemiological_station`, `sobering_up_station` |
| Education | `nursery`, `kindergarten`, `primary_school`, `secondary_school`, `higher_education_institution_or_university`, `other_educational_facility`, `care_educational_facility`, `research_facility`, `observatory_or_planetarium` |
| Sport | `sports_hall`, `gym`, `swimming_pool`, `ice_rink`, `arena`, `tennis_courts`, `riding_hall`, `bowling_alley`, `indoor_go_kart_track`, `sports_club` |
| Gastronomy | `restaurant`, `inn`, `club_disco`, `wedding_house` |
| Retail | `shopping_center`, `department_store`, `hypermarket_or_supermarket`, `market_hall`, `commercial_service_building`, `pharmacy`, `bank` |
| Office | `ministry_building`, `voivodeship_office`, `marshals_office`, `county_office`, `municipal_office`, `city_hall`, `city_and_municipality_office`, `court_building`, `prosecutors_office`, `other_public_administration_office`, `company_headquarters`, `postal_operators_office`, `diplomatic_or_consular_office` |
| Production | `production_building`, `livestock_production_building`, `repair_workshop`, `refinery`, `mill`, `greenhouse_or_hothouse` |
| Storage | `warehouse`, `cold_storage`, `archive`, `silo`, `grain_elevator` |

**Then the general function:**

| General function | Usage type |
|---|---|
| `office_buildings` | Office |
| `commercial_service_buildings` | Retail |
| `buildings_for_education_science_culture_and_sports` | Education |
| `hospital_and_healthcare_buildings` | Healthcare |
| `agricultural_production_service_utility_buildings`, `industrial_buildings` | Production |
| `tanks_silos_and_storage_buildings` | Storage |
| `residential_buildings` without a single- or multi-family function, `transport_and_communication_buildings`, `other_non_residential_buildings`, unknown | Undefined → fallback |

The other specific functions name no usage of the methodology, for example:
- culture: museums, theatres, churches;
- transport: stations, garages, depots;
- technical: boiler rooms, transformer stations, pumping stations.

They defer to the general function. The `Building2D_UsageType` fact pins the count of specific functions per usage type, so a change to the table fails loudly.

## Fallback

When the functions name no usage type:
- a residential or occupied building (`GIS.Query.IsResidential` / `IsOccupied`) gets **MultiFamily**;
- any other building gets **Office**.

The `UsageSource` parameter then starts with `fallback: …` and names the rule. Every space has a condition, and the guess stays visible on the model.

## Data sources

| Input | Source | Used for |
|---|---|---|
| General and specific functions | BDOT10k `OT_BUBD_A` (`building_2d`) | the usage type |
| Persons | `OccupancyData.Occupancy` (`occupancy_data_building_2d`). BDOT10k persons are residential, so in practice only residential buildings are scaled. | occupancy scaling |
| Floor area the persons share | `OccupancyData.OccupancyArea`, else footprint area × storeys | occupancy scaling |
| Year built | the Year Built estimate (`year_built_data`), passed by the caller | infiltration: 0.2 1/h after 1995, 0.3 1/h otherwise or unknown |

When reading `year_built_data` or `occupancy_data_building_2d` by reference, pass `fallbackByReference: true`, because a county code maps to one row per polygon part.

## Related

* [Usage Profiles](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Usage-Profiles) — values, sources, how each is filled, and what is missing to align with the Polish standards.
* [DiGi.GIS.Analytical](DiGi.GIS.Analytical) — generated API reference.
