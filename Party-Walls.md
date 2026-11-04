# Party Walls

Party walls are the walls a building shares with an adjacent building. Before them, every wall counted as external, which overstated the heat-loss area of terraced houses and perimeter blocks. This page covers how they are detected and stored, and their statistics in the four study counties (DiGi-Organization/DiGi.GIS.Analytical#4).

## Detection and storage

**Detection:** `DiGi.Analytical.Building.Query.PartyWalls(buildingModels, neighbours, maxDistance = 0.2, maxAngle = 5°, minArea = 0.1)` returns one `PartyWallResult` per pair of walls that share a part. A part is shared when:
- the two faces are parallel within 5°;
- their outward normals point at each other;
- every vertex of the neighbour face is within 0.2 m of the wall's plane.

The shared part is the 2D intersection of the two faces in the wall's plane. A lower, shifted or gabled neighbour therefore shares only the part both walls cover.

**Storage:** `PostgreSQLBuildingDataExternalComponentsUpdateTask` (DiGi.GIS.PostgreSQL), with `PartyWalls` on, fills nine `building_data` columns in the External Components Area category:
- `party_wall_area`, the total;
- one per azimuth sector, `party_north_wall_area` … `party_northwest_wall_area`.

The existing `external_*_wall_area` columns stay **gross**, so the net external wall area of a sector is external − party. The neighbours are searched across county borders.

## Statistics, four study counties

**The run:** the external components task, with party walls on and 0.2 m, run on the database server on 2026-10-31.

**Read:** through `api.digiproject.uk` on 2026-10-31, from `tablebybuildingdatabypagingparameter` by county id.

**How the figures are computed:**
- **Buildings with party walls:** `party_wall_area > 0`.
- **Party share of wall area:** Σ party wall area ÷ Σ gross external wall area (the sum of the eight `external_*_wall_area` sectors).
- Every row of the four counties carries a party wall value: 318 587 rows, none null.

### By county

| County (id) | Buildings | With party walls | Share | Party wall area [m²] | Gross wall area [m²] | Party share of wall area |
|---|---|---|---|---|---|---|
| 1414 nowodworski (46769) | 41 461 | 8 018 | 19.3 % | 520 630 | 10 640 596 | 4.89 % |
| 1420 płoński (49654) | 60 523 | 11 045 | 18.2 % | 557 338 | 14 315 667 | 3.89 % |
| 1432 warszawski zachodni (53477) | 61 296 | 17 749 | 29.0 % | 1 283 480 | 19 277 690 | 6.66 % |
| 1465 m.st. Warszawa (55417) | 155 307 | 75 428 | 48.6 % | 11 131 797 | 117 779 254 | 9.45 % |
| **All four** | 318 587 | 112 240 | 35.2 % | 13 493 245 | 162 013 207 | 8.33 % |

### By shape class

The shape class is `calculated_building_shape`, with its values as stored ("Circural" is the stored spelling). Each cell gives the share of buildings with party walls / the party share of wall area. A class with fewer than 30 buildings in a county shows only its count, in brackets.

| Shape | Buildings | 1414 | 1420 | 1432 | 1465 | All four |
|---|---|---|---|---|---|---|
| Rectangular | 173 323 | 22 % / 5.8 % | 19 % / 4.1 % | 33 % / 8.2 % | 51 % / 12.5 % | 36 % / 10.0 % |
| L | 72 128 | 20 % / 5.1 % | 20 % / 4.4 % | 28 % / 6.2 % | 50 % / 8.8 % | 39 % / 8.1 % |
| T | 29 076 | 9 % / 1.9 % | 9 % / 2.4 % | 18 % / 3.7 % | 43 % / 8.3 % | 27 % / 6.6 % |
| Square | 17 140 | 14 % / 3.5 % | 16 % / 3.3 % | 26 % / 6.7 % | 42 % / 12.0 % | 30 % / 9.0 % |
| X | 10 493 | 12 % / 2.7 % | 9 % / 1.9 % | 24 % / 4.3 % | 42 % / 6.8 % | 33 % / 6.1 % |
| Other | 9 975 | 13 % / 2.1 % | 11 % / 2.3 % | 27 % / 4.8 % | 36 % / 4.5 % | 31 % / 4.4 % |
| U | 3 262 | 19 % / 1.2 % | 30 % / 4.8 % | 28 % / 3.5 % | 44 % / 6.8 % | 40 % / 6.6 % |
| O | 1 274 | 28 % / 5.9 % | 29 % / 5.1 % | 44 % / 9.3 % | 65 % / 11.3 % | 56 % / 11.1 % |
| H | 1 042 | 42 % / 10.4 % | (22) | 61 % / 19.0 % | 67 % / 13.9 % | 64 % / 14.1 % |
| F | 647 | 19 % / 2.3 % | 9 % / 1.9 % | 55 % / 10.2 % | 44 % / 6.0 % | 43 % / 6.2 % |
| Circural | 120 | (18) | (9) | (10) | 11 % / 1.4 % | 8 % / 1.3 % |
| E | 107 | (6) | (6) | (14) | 35 % / 2.3 % | 35 % / 2.3 % |

### By function

`is_residential`. Each cell gives the share of buildings with party walls / the party share of wall area.

| Function | 1414 | 1420 | 1432 | 1465 | All four |
|---|---|---|---|---|---|
| Residential | 12.5 % / 3.43 % | 10.0 % / 2.93 % | 24.5 % / 6.05 % | 50.5 % / 9.52 % | 35.2 % / 8.42 % |
| Non-residential | 28.4 % / 6.84 % | 25.2 % / 4.74 % | 37.7 % / 7.88 % | 44.0 % / 9.23 % | 35.3 % / 8.11 % |

### Reading the figures

- **Context dominates shape.** Warsaw's share is two to three times that of the rural counties in every shape class. In the two counties beyond the suburbs (1414, 1420), non-residential buildings share walls more often than houses do (25–28 % against 10–13 %). Outbuildings and garages built against a house are the likely cause.
- **Compact courtyard and wing forms share the most wall:** H (64 % / 14.1 %) and O (56 % / 11.1 %). Rectangular blocks in Warsaw follow, at 51 % / 12.5 %.
- **The party wall area is small per building:** the median is 74 m², and 90 % of buildings with party walls share under 228 m². The heat-loss correction therefore matters most where it is concentrated: Warsaw's perimeter blocks.
- **Plausibility:**
  - 283 buildings (0.25 % of those with party walls) share under 1 m², so slivers are rare.
  - 54 share over 90 % of their gross wall area, mostly buildings enclosed by others.
  - In 5 the party area exceeds the gross sum and is capped in the statistics.

### The run

The run log is on the database server, 2026-10-31. The run went from 10:32 to 13:41, about 3 h 9 min, with no warnings or errors.

| Counter | Value | Meaning |
|---|---|---|
| Counties | 4 processed, 0 failed | scope 46769, 49654, 53477, 55417; skip completed false; party walls on within 0.2 m |
| Models / rows | 318 587 / 318 587 | 0 degenerate, 0 failed |
| `PartyWallBuildingCount` | **112 240** | buildings sharing a wall. This matches the count read through the API exactly. |
| `MissingNeighbourModelCount` | **0** | every touching neighbour has a stored model, so no shared wall went unmeasured |
| `PartyWallFailedBatchCount` | **0** | every batch was measured |
| `OpenEnvelopeCount` | 12 507 (3.9 %) | models whose external envelope does not close. Their sector values, and the outward-normal test of party wall detection, may rest on an arbitrary face side, so their party walls are the least certain. |
| `SkippedComponentCount` | 312 676 | components with no definable sector (a wall with a vertical normal). Skipped, not failed. |

With no missing neighbour models and no failed batches, the shares above are **complete within the detection tolerances** (0.2 m, 5°, 0.1 m²). They are not a lower bound. The only uncertainty left is the 3.9 % of models with open envelopes.

| County (id) | Duration | Open envelopes |
|---|---|---|
| 1414 nowodworski (46769) | 5 min | 580 |
| 1420 płoński (49654) | 8 min | 568 |
| 1432 warszawski zachodni (53477) | 13 min | 1 799 |
| 1465 m.st. Warszawa (55417) | 2 h 44 min | 9 560 |

Warsaw took 87 % of the run time for 49 % of the buildings. Its dense blocks mean more neighbours per batch.

## Related

* [Opening Generation](Opening-Generation): skips every wall carrying `ComponentParameter.PartyWall`, so split party walls before generating openings.
* [Usage Profile Assignment](Usage-Profile-Assignment): the other per-building inputs of the heat-demand chain.
* [Construction Library](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Construction-Library): since library 1.3.0 (DiGi-Organization/DiGi.Analytical#18) the `PartyWall` role has a layered DEFAULT construction for thermal mass, which a party wall now takes. A party wall is adiabatic in the heat-loss area.
