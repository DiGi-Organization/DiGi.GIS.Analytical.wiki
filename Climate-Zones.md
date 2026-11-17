The climate zone I–V of a building, from a digitised copy of the PN-82/B-02403 zone map ([DiGi.GIS.Analytical#7](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/issues/7), phase E of [DiGi.Analytical#16](https://github.com/DiGi-Organization/DiGi.Analytical/issues/16)).

The zone selects the Regulation construction set where a limit depends on it:
- the external-wall limit of PN-53/57 and PN-64 (before 1976);
- the window limits from 1983 to 2013 (zones I–III against IV–V).

See [Construction Library](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Construction-Library).

## Usage

```csharp
ClimateZoneMap? climateZoneMap = Query.EmbeddedClimateZoneMap_PL();   // read once for a batch
ClimateZone climateZone = building2D.ClimateZone(climateZoneMap);      // or point2D.ClimateZone(climateZoneMap)
```

- **Coordinates.** Points and footprints are in EPSG:2180. A building is classified at an internal point of its footprint, not at the centroid, which can fall outside an L-shaped or courtyard footprint.
- **Boundaries.** A point on the boundary between two zones gets the colder one.
- **Outside.** A point outside every area gets `ClimateZone.Undefined`. The Regulation library then takes the zone I–III set.
- **Opening generation.** `Modify.GenerateOpenings` uses the zone of `OpeningGenerationInput` when one is given. When it is `Undefined`, the method reads the embedded map and takes the zone of the footprint. A batch caller sets the zone on the input itself, so the map is read only once.

| Zone | Design outdoor temperature | Area in the map | Areas |
|---|---|---|---|
| I | −16 °C | 36 933 km² | 1 |
| II | −18 °C | 75 421 km² | 1 |
| III | −20 °C | 151 494 km² | 1 |
| IV | −22 °C | 45 185 km² | 2: the north-east, and the southern strip from Żywiec to the Bieszczady |
| V | −24 °C | 5 296 km² | 2: Suwałki–Gołdap–Ełk–Augustów, and the Tatra around Zakopane |

**Zone V covers the high mountains as well as the north-east.** The source map draws a separate zone V pocket around Zakopane.

## Source

- **The norm.** Neither PN-82/B-02403 nor the national annex of PN-EN 12831:2006 is readable online (see [Required Standards](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Required-Standards)).
- **The reproduction used.** The map is Fig. 2.1 of M. Strzeszewski, P. Wereszczyński, *Norma PN-EN 12831. Nowa metoda obliczania projektowego obciążenia cieplnego. Poradnik*, version 1.10, Purmo, Warsaw 2009 ([PDF](https://www.purmo.com/docs/Poradnik-Purmo-nowa-metoda-obliczania_12831_01_2012.pdf), file dated 2012-01-26, retrieved 2026-11-17).
- **Why it stands for PN-82/B-02403.** The guide says the PN-EN 12831 division corresponds exactly to that of PN-82/B-02403, its reference [12]. The figure itself is credited to PN-EN 12831:2006, its reference [20]. M. Strzeszewski (Warsaw University of Technology, 2008) also states that the zone division stayed the same as in PN-82/B-02403.
- **The tag in the file:** `PN-82/B-02403 zone map as reproduced in Strzeszewski, Wereszczyński …, digitised 2026-11-17`.
- **Not committed.** The guide is a manufacturer's publication: only the derived polygons and the citation are committed.

## Method

1. **Boundary lines.** Fig. 2.1 is a vector drawing. The national outline, the six zone-boundary polylines and the 70 red town markers were read from the PDF drawing commands, so nothing was traced by hand.
2. **Georeferencing.** The markers were matched to town-centre coordinates (WGS 84, converted to EPSG:2180), and an affine transformation was fitted by least squares on 67 of them. Second- and third-order polynomials did not reduce the leave-one-out error, so the affine fit was kept.
3. **Cutting.** The georeferenced boundary lines, extended 25 km past their ends, cut the true national outline: the union of the 406 BDOT10k county parts read from the production API, buffered by 250 m. Each piece takes the zone of the map face it overlaps most. One 0.3 km² sliver created by an extended line was merged into its neighbour.
4. **Simplification.** The zones were simplified together with a 100 m tolerance (shapely `coverage_simplify`), so they still share their edges, and rounded to 1 m.

The result is the embedded resource `DiGi.GIS.Analytical/Resources/ClimateZoneMap_PL.geojson`, version 1.0.0: 6 587 vertices, no overlaps, covering 314 330 km².

### Accuracy

**Positional accuracy: 10 km**, stored as `ClimateZoneMap.PositionalAccuracy` = 10 000 m.

- **The affine fit.** 67 control points, RMS 5.7 km, leave-one-out RMS 6.0 km, maximum 10.1 km (Węgrów).
- **The line width.** The boundary lines are 2.7 pt wide, about 4 km on the ground.
- **Three markers excluded as misplaced on the source map.** Szczytno is off by 35 km: its marker sits on the III/IV boundary, south of its true position. Gliwice is off by 27 km and Katowice by 23 km.
- **The map is a schematic.** Within about 10 km of a boundary, the answer is the map's answer, not the climate's.

Residual per control point (km): Augustów 5.0; Bełchatów 9.9; Biała Podlaska 4.0; Białystok 6.4; Bielsko-Biała 4.8; Brzeg 7.8; Chełm 3.4; Chojnice 7.0; Ciechanów 6.6; Częstochowa 5.5; Elbląg 3.3; Ełk 2.0; Gdańsk 7.0; Gdynia 5.0; Gorzów 7.4; Gostyń 2.8; Gołdap 6.5; Grudziądz 2.6; Inowrocław 0.3; Jelenia Góra 3.0; Kalisz 1.2; Kielce 9.1; Koszalin 7.0; Koło 8.1; Kołobrzeg 5.5; Kraków 6.5; Legnica 10.0; Leszno 7.2; Lublin 8.2; Nowy Sącz 1.7; Olsztyn 0.3; Opole 1.4; Ostrołęka 7.5; Piotrków Trybunalski 2.9; Piła 3.2; Poznań 5.1; Przemyśl 5.6; Płock 5.0; Radom 1.2; Radomsko 9.2; Radzyń Podlaski 8.3; Rzeszów 3.1; Sanok 4.4; Siedlce 3.5; Sieradz 6.6; Skierniewice 1.1; Starogard Gdański 4.5; Suwałki 6.1; Szczecin 5.6; Słupsk 5.1; Tarnobrzeg 4.2; Tarnów 2.6; Toruń 5.5; Warszawa 5.7; Wałbrzych 3.9; Wrocław 3.1; Węgrów 10.1; Włocławek 7.9; Włodawa 8.7; Zakopane 5.1; Zamość 3.0; Zgorzelec 7.7; Zielona Góra 6.9; Złotów 2.9; Łomża 4.1; Łódź 5.0; Żywiec 4.9.

**Agreement with the source map.** 69 of the 70 town markers get, at their true coordinates, the zone their marker shows on the map. The exception is Węgrów, where the map shows IV and the digitised map gives III. It lies 3.8 km from zone IV, within the accuracy.

### Control towns

These are checked by the fact `ClimateZone_ControlTowns` (`DiGi.GIS.Analytical.xUnit`):

| Town | Zone | Note |
|---|---|---|
| Szczecin | I | |
| Poznań | II | |
| Warszawa | III | |
| Kraków | III | |
| Sanok | III | its marker lies just north of the southern zone IV strip |
| Białystok | IV | |
| Cisna | IV | southern strip, about 27 km from any other zone |
| Suwałki | V | north-east |
| Zakopane | V | Tatra; 1.6 km inside the zone V pocket, the closest control town to a boundary |

Berlin, Vilnius and Lviv give `Undefined` (fact `ClimateZone_Outside`).

## County → zone table

Every county part of the production database was classified at an internal point by the fact `ClimateZones_CountyReport` (`[LongFact]`, reads `api.digiproject.uk`). Each row is a county code with the county names filed under it, its number of polygon parts and every zone its parts lie in. No part lies outside the map, so the map covers the country at county level. Counts by zone: I 35, II 88, III 213, IV 38, V 6 (380 codes, refreshed 2026-11-17 after DiGi.GIS.PostgreSQL#142). Every code comes out in a single zone. Each part is classified at one internal point, so a county crossed by a zone boundary is listed under the zone of that point. The table is a convenience: the code uses the map, not the table.

**Data defect found and fixed (2026-11-17).** The first run of the report counted 379 codes: the stored object of the county part nakielski (id 6027) carried `Code` `1004`, the code of łęczycki, while its `code` column was `0410`. It was corrected in [DiGi.GIS.PostgreSQL#142](https://github.com/DiGi-Organization/DiGi.GIS.PostgreSQL/issues/142), and the fact now asserts 380 codes, so a repeat would fail it.

| Code | County | Parts | Zone |
|---|---|---|---|
| 0201 | bolesławiecki | 1 | II |
| 0202 | dzierżoniowski | 1 | III |
| 0203 | głogowski | 1 | II |
| 0204 | górowski | 1 | II |
| 0205 | jaworski | 1 | III |
| 0206 | karkonoski | 1 | III |
| 0207 | kamiennogórski | 1 | III |
| 0208 | kłodzki | 1 | III |
| 0209 | legnicki | 1 | II |
| 0210 | lubański | 1 | III |
| 0211 | lubiński | 1 | II |
| 0212 | lwówecki | 1 | III |
| 0213 | milicki | 1 | II |
| 0214 | oleśnicki | 1 | II |
| 0215 | oławski | 1 | III |
| 0216 | polkowicki | 1 | II |
| 0217 | strzeliński | 1 | III |
| 0218 | średzki | 1 | II |
| 0219 | świdnicki | 1 | III |
| 0220 | trzebnicki | 1 | II |
| 0221 | wałbrzyski | 1 | III |
| 0222 | wołowski | 1 | II |
| 0223 | wrocławski | 1 | II |
| 0224 | ząbkowicki | 1 | III |
| 0225 | zgorzelecki | 1 | III |
| 0226 | złotoryjski | 1 | III |
| 0261 | Jelenia Góra | 1 | III |
| 0262 | m. Legnica | 1 | II |
| 0264 | m. Wrocław | 1 | II |
| 0265 | Wałbrzych | 1 | III |
| 0401 | aleksandrowski | 1 | III |
| 0402 | brodnicki | 1 | III |
| 0403 | bydgoski | 1 | II |
| 0404 | chełmiński | 1 | II |
| 0405 | golubsko-dobrzyński | 1 | III |
| 0406 | grudziądzki | 1 | III |
| 0407 | inowrocławski | 1 | II |
| 0408 | lipnowski | 1 | III |
| 0409 | mogileński | 1 | II |
| 0410 | nakielski | 1 | II |
| 0411 | radziejowski | 1 | III |
| 0412 | rypiński | 1 | III |
| 0413 | sępoleński | 1 | II |
| 0414 | świecki | 1 | II |
| 0415 | toruński | 1 | II |
| 0416 | tucholski | 1 | II |
| 0417 | wąbrzeski | 1 | III |
| 0418 | włocławski | 3 | III |
| 0419 | żniński | 1 | II |
| 0461 | m. Bydgoszcz | 1 | II |
| 0462 | m. Grudziądz | 1 | II |
| 0463 | m. Toruń | 1 | III |
| 0464 | m. Włocławek | 1 | III |
| 0601 | bialski | 1 | IV |
| 0602 | biłgorajski | 1 | III |
| 0603 | chełmski | 1 | III |
| 0604 | hrubieszowski | 1 | III |
| 0605 | janowski | 1 | III |
| 0606 | krasnostawski | 1 | III |
| 0607 | kraśnicki | 1 | III |
| 0608 | powiat lubartowski | 1 | III |
| 0609 | lubelski | 1 | III |
| 0610 | łęczyński | 1 | III |
| 0611 | łukowski | 1 | III |
| 0612 | opolski | 1 | III |
| 0613 | parczewski | 1 | III |
| 0614 | puławski | 1 | III |
| 0615 | radzyński | 1 | III |
| 0616 | rycki | 1 | III |
| 0617 | świdnicki | 1 | III |
| 0618 | tomaszowski | 1 | III |
| 0619 | włodawski | 1 | III |
| 0620 | zamojski | 2 | III |
| 0661 | m. Biała Podlaska | 1 | IV |
| 0662 | m. Chełm | 2 | III |
| 0663 | m. Lublin | 1 | III |
| 0664 | m. Zamość | 1 | III |
| 0801 | gorzowski | 1 | I |
| 0802 | krośnieński | 1 | II |
| 0803 | międzyrzecki | 1 | II |
| 0804 | nowosolski | 1 | II |
| 0805 | słubicki | 1 | II |
| 0806 | strzelecko-drezdenecki | 1 | I |
| 0807 | sulęciński | 1 | II |
| 0808 | świebodziński | 1 | II |
| 0809 | zielonogórski | 1 | II |
| 0810 | żagański | 1 | II |
| 0811 | żarski | 1 | II |
| 0812 | wschowski | 1 | II |
| 0861 | m. Gorzów Wielkopolski | 1 | II |
| 0862 | m. Zielona Góra | 1 | II |
| 1001 | bełchatowski | 1 | II |
| 1002 | kutnowski | 1 | III |
| 1003 | łaski | 1 | II |
| 1004 | łęczycki | 1 | III |
| 1005 | łowicki | 1 | III |
| 1006 | łódzki wschodni | 1 | III |
| 1007 | opoczyński | 1 | III |
| 1008 | pabianicki | 1 | III |
| 1009 | pajęczański | 1 | II |
| 1010 | piotrkowski | 1 | III |
| 1011 | poddębicki | 1 | II |
| 1012 | radomszczański | 1 | III |
| 1013 | rawski | 1 | III |
| 1014 | sieradzki | 1 | II |
| 1015 | skierniewicki | 1 | III |
| 1016 | tomaszowski | 2 | III |
| 1017 | wieluński | 1 | II |
| 1018 | wieruszowski | 1 | II |
| 1019 | zduńskowolski | 2 | II |
| 1020 | zgierski | 1 | III |
| 1021 | brzeziński | 1 | III |
| 1061 | Łódź | 1 | III |
| 1062 | m. Piotrków Trybunalski | 1 | III |
| 1063 | Skierniewice | 1 | III |
| 1201 | bocheński | 1 | III |
| 1202 | brzeski | 1 | III |
| 1203 | chrzanowski | 1 | III |
| 1204 | dąbrowski | 1 | III |
| 1205 | gorlicki | 1 | III |
| 1206 | krakowski | 2 | III |
| 1207 | limanowski | 1 | III |
| 1208 | miechowski | 1 | III |
| 1209 | myślenicki | 1 | III |
| 1210 | nowosądecki | 1 | III |
| 1211 | nowotarski | 1 | IV |
| 1212 | olkuski | 1 | III |
| 1213 | oświęcimski | 1 | III |
| 1214 | proszowicki | 1 | III |
| 1215 | suski | 1 | III |
| 1216 | tarnowski | 1 | III |
| 1217 | tatrzański | 1 | V |
| 1218 | wadowicki | 1 | III |
| 1219 | wielicki | 1 | III |
| 1261 | Kraków | 1 | III |
| 1262 | Nowy Sącz | 1 | III |
| 1263 | m. Tarnów | 1 | III |
| 1401 | białobrzeski | 1 | III |
| 1402 | ciechanowski | 1 | III |
| 1403 | garwoliński | 1 | III |
| 1404 | gostyniński | 1 | III |
| 1405 | grodziski | 1 | III |
| 1406 | grójecki | 1 | III |
| 1407 | kozienicki | 1 | III |
| 1408 | legionowski | 1 | III |
| 1409 | lipski | 1 | III |
| 1410 | łosicki | 1 | IV |
| 1411 | makowski | 1 | III |
| 1412 | miński | 1 | III |
| 1413 | mławski | 1 | III |
| 1414 | nowodworski | 1 | III |
| 1415 | ostrołęcki | 1 | IV |
| 1416 | ostrowski | 1 | IV |
| 1417 | otwocki | 1 | III |
| 1418 | piaseczyński | 1 | III |
| 1419 | płocki | 1 | III |
| 1420 | płoński | 1 | III |
| 1421 | pruszkowski | 1 | III |
| 1422 | przasnyski | 1 | IV |
| 1423 | przysuski | 4 | III |
| 1424 | pułtuski | 1 | III |
| 1425 | radomski | 1 | III |
| 1426 | siedlecki | 1 | IV |
| 1427 | sierpecki | 1 | III |
| 1428 | sochaczewski | 1 | III |
| 1429 | sokołowski | 1 | IV |
| 1430 | szydłowiecki | 1 | III |
| 1432 | warszawski zachodni | 1 | III |
| 1433 | węgrowski | 1 | III |
| 1434 | wołomiński | 1 | III |
| 1435 | wyszkowski | 1 | III |
| 1436 | zwoleński | 1 | III |
| 1437 | żuromiński | 1 | III |
| 1438 | żyrardowski | 1 | III |
| 1461 | m. Ostrołęka | 1 | III |
| 1462 | m. Płock | 1 | III |
| 1463 | m. Radom | 1 | III |
| 1464 | m. Siedlce | 1 | IV |
| 1465 | m. St. Warszawa | 1 | III |
| 1601 | brzeski | 1 | III |
| 1602 | głubczycki | 1 | III |
| 1603 | kędzierzyńsko-kozielski | 1 | III |
| 1604 | kluczborski | 1 | III |
| 1605 | krapkowicki | 1 | III |
| 1606 | namysłowski | 1 | III |
| 1607 | nyski | 1 | III |
| 1608 | oleski | 1 | III |
| 1609 | opolski | 1 | III |
| 1610 | prudnicki | 1 | III |
| 1611 | strzelecki | 1 | III |
| 1661 | m. Opole | 1 | III |
| 1801 | bieszczadzki | 1 | IV |
| 1802 | brzozowski | 1 | III |
| 1803 | dębicki | 1 | III |
| 1804 | jarosławski | 1 | III |
| 1805 | jasielski | 1 | III |
| 1806 | kolbuszowski | 1 | III |
| 1807 | krośnieński | 1 | III |
| 1808 | leżajski | 1 | III |
| 1809 | lubaczowski | 1 | III |
| 1810 | łańcucki | 1 | III |
| 1811 | mielecki | 1 | III |
| 1812 | niżański | 1 | III |
| 1813 | przemyski | 1 | III |
| 1814 | przeworski | 1 | III |
| 1815 | ropczycko-sędziszowski | 1 | III |
| 1816 | rzeszowski | 1 | III |
| 1817 | sanocki | 1 | IV |
| 1818 | stalowowolski | 1 | III |
| 1819 | strzyżowski | 1 | III |
| 1820 | tarnobrzeski | 1 | III |
| 1821 | leski | 1 | IV |
| 1861 | Krosno | 1 | III |
| 1862 | Przemyśl | 1 | III |
| 1863 | Rzeszów | 1 | III |
| 1864 | Tarnobrzeg | 1 | III |
| 2001 | augustowski | 1 | IV |
| 2002 | białostocki | 1 | IV |
| 2003 | bielski | 1 | IV |
| 2004 | grajewski | 1 | IV |
| 2005 | hajnowski | 1 | IV |
| 2006 | kolneński | 1 | IV |
| 2007 | łomżyński | 1 | IV |
| 2008 | moniecki | 1 | IV |
| 2009 | sejneński | 1 | IV |
| 2010 | siemiatycki | 1 | IV |
| 2011 | sokólski | 1 | IV |
| 2012 | suwalski | 1 | V |
| 2013 | wysokomazowiecki | 1 | IV |
| 2014 | zambrowski | 1 | IV |
| 2061 | m. Białystok | 1 | IV |
| 2062 | m. Łomża | 1 | IV |
| 2063 | m. Suwałki | 1 | V |
| 2201 | bytowski | 1 | I |
| 2202 | chojnicki | 1 | II |
| 2203 | człuchowski | 1 | I |
| 2204 | gdański | 1 | I |
| 2205 | kartuski | 1 | I |
| 2206 | kościerski | 1 | II |
| 2207 | kwidzyński | 1 | III |
| 2208 | lęborski | 1 | I |
| 2209 | malborski | 1 | II |
| 2210 | nowodworski | 1 | II |
| 2211 | pucki | 1 | I |
| 2212 | słupski | 2 | I |
| 2213 | starogardzki | 1 | II |
| 2214 | tczewski | 1 | II |
| 2215 | wejherowski | 1 | I |
| 2216 | sztumski | 1 | III |
| 2261 | m. Gdańsk | 1 | I |
| 2262 | m. Gdynia | 2 | I |
| 2263 | Słupsk | 1 | I |
| 2264 | m. Sopot | 1 | I |
| 2401 | będziński | 2 | III |
| 2402 | bielski | 3 | III |
| 2403 | cieszyński | 1 | III |
| 2404 | częstochowski | 4 | III |
| 2405 | gliwicki | 2 | III |
| 2406 | kłobucki | 1 | III |
| 2407 | lubliniecki | 1 | III |
| 2408 | mikołowski | 1 | III |
| 2409 | myszkowski | 1 | III |
| 2410 | pszczyński | 2 | III |
| 2411 | raciborski | 1 | III |
| 2412 | rybnicki | 3 | III |
| 2413 | tarnogórski | 1 | III |
| 2414 | bieruńsko-lędziński | 1 | III |
| 2415 | wodzisławski | 1 | III |
| 2416 | zawierciański | 1 | III |
| 2417 | żywiecki | 1 | IV |
| 2461 | m. Bielsko-Biała | 1 | III |
| 2462 | m. Bytom | 1 | III |
| 2463 | m. Chorzów | 1 | III |
| 2464 | m. Częstochowa | 1 | III |
| 2465 | m. Dąbrowa Górnicza | 1 | III |
| 2466 | m. Gliwice | 1 | III |
| 2467 | m. Jastrzębie-Zdrój | 1 | III |
| 2468 | m. Jaworzno | 1 | III |
| 2469 | m. Katowice | 1 | III |
| 2470 | m. Mysłowice | 1 | III |
| 2471 | m. Piekary Śląskie | 1 | III |
| 2472 | m. Ruda Śląska | 1 | III |
| 2473 | m. Rybnik | 1 | III |
| 2474 | m. Siemianowice Śląskie | 1 | III |
| 2475 | m. Sosnowiec | 1 | III |
| 2476 | m. Świętochłowice | 1 | III |
| 2477 | m. Tychy | 1 | III |
| 2478 | m. Zabrze | 1 | III |
| 2479 | m. Żory | 2 | III |
| 2601 | buski | 1 | III |
| 2602 | jędrzejowski | 1 | III |
| 2603 | kazimierski | 1 | III |
| 2604 | kielecki | 1 | III |
| 2605 | konecki | 1 | III |
| 2606 | opatowski | 1 | III |
| 2607 | ostrowiecki | 1 | III |
| 2608 | pińczowski | 1 | III |
| 2609 | sandomierski | 1 | III |
| 2610 | skarżyski | 1 | III |
| 2611 | starachowicki | 1 | III |
| 2612 | staszowski | 2 | III |
| 2613 | włoszczowski | 1 | III |
| 2661 | m. Kielce | 1 | III |
| 2801 | bartoszycki | 1 | IV |
| 2802 | braniewski | 1 | III |
| 2803 | działdowski | 1 | III |
| 2804 | elbląski | 1 | III |
| 2805 | ełcki | 1 | V |
| 2806 | giżycki | 1 | IV |
| 2807 | iławski | 1 | III |
| 2808 | kętrzyński | 1 | IV |
| 2809 | lidzbarski | 1 | III |
| 2810 | mrągowski | 1 | IV |
| 2811 | nidzicki | 1 | IV |
| 2812 | nowomiejski | 1 | III |
| 2813 | olecki | 1 | V |
| 2814 | olsztyński | 1 | III |
| 2815 | ostródzki | 1 | III |
| 2816 | piski | 1 | IV |
| 2817 | szczycieński | 1 | IV |
| 2818 | gołdapski | 1 | V |
| 2819 | węgorzewski | 1 | IV |
| 2861 | m. Elbląg | 1 | II |
| 2862 | m. Olsztyn | 1 | IV |
| 3001 | chodzieski | 1 | II |
| 3002 | czarnkowsko-trzcianecki | 1 | II |
| 3003 | gnieźnieński | 1 | II |
| 3004 | gostyński | 1 | II |
| 3005 | grodziski | 1 | II |
| 3006 | jarociński | 1 | II |
| 3007 | kaliski | 1 | II |
| 3008 | kępiński | 1 | II |
| 3009 | kolski | 1 | II |
| 3010 | koniński | 1 | II |
| 3011 | kościański | 1 | II |
| 3012 | krotoszyński | 1 | II |
| 3013 | leszczyński | 1 | II |
| 3014 | międzychodzki | 1 | II |
| 3015 | nowotomyski | 1 | II |
| 3016 | obornicki | 1 | II |
| 3017 | ostrowski | 1 | II |
| 3018 | ostrzeszowski | 1 | II |
| 3019 | pilski | 1 | II |
| 3020 | pleszewski | 3 | II |
| 3021 | poznański | 1 | II |
| 3022 | rawicki | 1 | II |
| 3023 | słupecki | 1 | II |
| 3024 | szamotulski | 1 | II |
| 3025 | średzki | 1 | II |
| 3026 | śremski | 1 | II |
| 3027 | turecki | 1 | II |
| 3028 | wągrowiecki | 1 | II |
| 3029 | wolsztyński | 1 | II |
| 3030 | wrzesiński | 1 | II |
| 3031 | złotowski | 1 | II |
| 3061 | m. Kalisz | 1 | II |
| 3062 | m. Konin | 1 | II |
| 3063 | Leszno | 1 | II |
| 3064 | m. Poznań | 1 | II |
| 3201 | białogardzki | 1 | I |
| 3202 | choszczeński | 1 | I |
| 3203 | drawski | 1 | I |
| 3204 | goleniowski | 1 | I |
| 3205 | gryficki | 1 | I |
| 3206 | gryfiński | 1 | I |
| 3207 | kamieński | 1 | I |
| 3208 | kołobrzeski | 1 | I |
| 3209 | koszaliński | 1 | I |
| 3210 | myśliborski | 1 | I |
| 3211 | policki | 1 | I |
| 3212 | pyrzycki | 1 | I |
| 3213 | sławieński | 1 | I |
| 3214 | stargardzki | 1 | I |
| 3215 | szczecinecki | 1 | I |
| 3216 | świdwiński | 1 | I |
| 3217 | wałecki | 1 | I |
| 3218 | łobeski | 1 | I |
| 3261 | m. Koszalin | 1 | I |
| 3262 | m. Szczecin | 1 | I |
| 3263 | m. Świnoujście | 1 | I |
