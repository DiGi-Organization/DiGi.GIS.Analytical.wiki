Spatial and topographical analysis algorithms applied to geographic coordinates, boundaries, and terrain models.

* **Target Framework:** `netstandard2.0`
* **Performance & Verification:** [Benchmark](Benchmark)

## 📖 Guides
* [Heat Demand Calculation](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Heat-Demand-Calculation) — **start here** for the heat demand: every step from footprint to stored value, mapped to its code member, data source, assumptions and provenance field; the identity of a result (method, method version, input variant) and what is assumed rather than measured.
* [Usage Profile Assignment](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Usage-Profile-Assignment) — how a BDOT10k building is mapped to a usage type and given its internal condition, the fallback, and where occupancy and the year built come from.
* [Opening Sizes](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Opening-Sizes) — window and door sizes per period and building type; `Query.BuildingType(building2D, partyWalls)` gives a BDOT10k building its TABULA building type (single-family, terraced with party walls, multi-family, apartment block from 5 storeys).
* [Party Walls](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Party-Walls): how party walls between adjacent buildings are detected and stored in `building_data`. Includes the share of buildings with party walls and the party share of wall area in the four study counties, by county, shape class and function.
* [Opening Generation](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Opening-Generation): how windows and doors are generated on a building model. Covers the rules by regime with their sources and status, the decided defaults, the constraints on the input (party walls split first, storey bands when a model has no storey count) and the limits of the tool.
* [Climate Zones](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Climate-Zones): the climate zone I–V of a building from a digitised copy of the PN-82/B-02403 zone map (`Query.ClimateZone`). Covers the source, the georeferencing and its accuracy, the control towns and the county → zone table.
* [Heat Demand Assembly](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Heat-Demand-Assembly): how a stored building becomes the inputs of the monthly heat demand (`DiGi.GIS.Analytical.Energy`). Covers the inputs, the steps (party-wall split, openings, internal conditions, climate), the monthly irradiation with its split-wall matching and unshaded fallback, the provenance recorded and the limits.
* [Required Standards](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Required-Standards): the norms the heat-demand chain still needs, including PN-82/B-02403 for the climate zones and the window and door catalogues for opening generation.

### 🔗 Dependencies
*   [DiGi.Analytical](https://github.com/DiGi-Organization/DiGi.Analytical/wiki)
*   [DiGi.CityGML](https://github.com/DiGi-Organization/DiGi.CityGML/wiki)
*   [DiGi.Core](https://github.com/DiGi-Organization/DiGi.Core/wiki)
*   [DiGi.Geometry](https://github.com/DiGi-Organization/DiGi.Geometry/wiki)
*   [DiGi.GIS](https://github.com/DiGi-Organization/DiGi.GIS/wiki)

---

## 🌐 DiGi Ecosystem
* **Foundational:** [DiGi.Core](https://github.com/DiGi-Organization/DiGi.Core/wiki) | [DiGi.Math](https://github.com/DiGi-Organization/DiGi.Math/wiki) | [DiGi.Unit](https://github.com/DiGi-Organization/DiGi.Unit/wiki) | [DiGi.Log](https://github.com/DiGi-Organization/DiGi.Log/wiki)
* **Geometry & Graphics:** [DiGi.Geometry](https://github.com/DiGi-Organization/DiGi.Geometry/wiki) | [DiGi.GLTF](https://github.com/DiGi-Organization/DiGi.GLTF/wiki) | [DiGi.Rhino](https://github.com/DiGi-Organization/DiGi.Rhino/wiki)
* **GIS & Data:** [DiGi.GIS](https://github.com/DiGi-Organization/DiGi.GIS/wiki) | [DiGi.OSM](https://github.com/DiGi-Organization/DiGi.OSM/wiki) | [DiGi.BDOT10k](https://github.com/DiGi-Organization/DiGi.BDOT10k/wiki)
* **Simulation:** [DiGi.Analytical](https://github.com/DiGi-Organization/DiGi.Analytical/wiki) | [DiGi.Solar](https://github.com/DiGi-Organization/DiGi.Solar/wiki) | [DiGi.Tas](https://github.com/DiGi-Organization/DiGi.Tas/wiki)

*Part of the DiGi software suite for BIM and CAD integrations.*

