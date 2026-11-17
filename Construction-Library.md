# Construction Library

`Create.ConstructionLibrary_PL()` builds the Polish construction library, and `Query.EmbeddedConstructionLibrary_PL()` reads its embedded copy (`DiGi.Analytical.Building.Regulation`). The library is built in phases:
- Phase 1 (DiGi-Organization/DiGi.Analytical#15) gives declared U-values.
- Phase 2 (DiGi-Organization/DiGi.Analytical#16) is split into sub-issues #17 to #20 and DiGi-Organization/DiGi.GIS.Analytical#7.

The current version is **1.7.1**:
- 1.7.1 names in every Regulation set's source the roles it takes from the TypicalAsBuilt set (InternalWall, PartyWall, IntermediateFloor), so every set lists each role it leaves empty (#16); no U-value changed;
- 1.7.0 filled DoorToUnheatedSpace and GarageDoor (#19);
- 1.6.0 checked Uw at the reference size against TABULA and gave the PVC windows from 2003 a modern frame (#19);
- 1.5.0 declared Uf and Ψg per frame generation (#19);
- 1.4.0 added glass, gas and the pane layers giving Ug (#19);
- 1.3.0 added cited materials and layered assemblies, and filled InternalWall, PartyWall and IntermediateFloor (#18);
- 1.2.0 added the Regulation sets of the norm stages before 1998-04-29 (#20);
- 1.1.0 the typology data (#17).

## Sets

| Flavour | Keyed by | Source |
|---|---|---|
| `TypicalAsBuilt` | year built × building type, the 7 TABULA periods | the 26 buildings of the Polish TABULA typology (webtool.building-typology.eu, read 2026-10-30). An apartment block before 1967 takes the multi-family constructions. |
| `Regulation` | design date × building type (× climate zone: walls until 1975, windows 1983–2013) | k(max) of the norms PN-53/57 to PN-91/B-02020 from 1955-01-01 (version 1.2.0, #20), then U(max) of every stage of the technical conditions from 1998-04-29 ([Required Standards](Required-Standards#regulation-stages-before-1998-04-29-16-phase-d)) |

**The climate zone of a building** comes from `Query.ClimateZone(building2D)` in DiGi.GIS.Analytical: the PN-82/B-02403 zone map, digitised with an accuracy of 10 km ([Climate Zones](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Climate-Zones), DiGi-Organization/DiGi.GIS.Analytical#7). `GetConstructionSet(date, buildingType, climateZone, flavour)` with `ClimateZone.Undefined` takes the zone I–III set.

The library holds **one construction per TABULA construction code**, and its name ends with the code, for example `Solid ground floor (PL.Floor.ReEx.05.01)`.

## Typology data (#17, version 1.1.0)

Every `TypicalAsBuilt` set carries `ConstructionSet.TypologyData`: the inputs of the TABULA building that are not constructions. A heat-demand calculation (DiGi-Organization/DiGi.Analytical#10) applies each of them once. `Regulation` sets hold null.

| Member | TABULA variable | Polish values |
|---|---|---|
| `FrameAreaFraction` | `f_f` | 0.3 for every building |
| `ThermalBridgingSurcharge` | `delta_u_thermalbridging` | 0.05–0.15 W/(m²K) |
| `FloorBoundary` | `code_constructionborder_floor_1` | `Soil` or `Cellar` |
| `AdditionalFloorResistance` | `r_add_unheatedspace_floor1` | 0.3 m²K/W over a cellar, 0 on soil |
| `RoofType` | `code_rooftype` | `Pitched` (TR) for single-family buildings, `Flat` (FR) for the others |
| `FloorTemperatureReductionFactor` | `b_tranmission_floor_1` | 0.5 for every building |
| `NonPerpendicularIncidenceFactor` | `f_w` | 0.9 for every building |
| `AttachedNeighbours` | `code_attachedneighbours` | 1 (`B_N1`) for terraced buildings, 0 (`B_Alone`) for the others |

`TypologyData.Source` names the building record and every variable as it was read.

### Floor U without the cellar resistance

Over an unheated cellar, TABULA publishes the floor U with the cellar's resistance included: U_published = 1 / (1 / U + R).
- In version 1.0.0 this meant one construction code carried two U-values. For example, `PL.Floor.ReEx.05.01` was 1.0 on soil and 0.769 over a cellar.
- Since 1.1.0 a floor construction carries **the construction's own U**, U = 1 / (1 / U_published − R). R is held in `AdditionalFloorResistance`.
- The derived values are round, which confirms the reading: 1.8, 1.5, 1.3, 1.1, 1.0, 0.8, 0.6 and 0.5 W/(m²K).

| Version | `PL.N.TH.05` floor (`PL.Floor.ReEx.05.01`) |
|---|---|
| 1.0.0 | U = 0.769 |
| 1.1.0 | U = 1.0, R = 0.3 |

### TABULA data points checked on 2026-10-30

| Point | Outcome |
|---|---|
| `PL.N.AB.03.Gen.ReEx.001` refers to the German roof `DE.Roof.SyAv.09.01` (U = 0.33), while the multi-family building of the period has 0.6 | still so in the record; kept as published. Flagged in the construction's description, the set's source and `TypologyData.Source`. |
| A cellar floor code appears with two U-values | resolved by the floor U change above |
| The last period was believed to be published as 2008–9999, overlapping 2003–2008 | **not so** in the current records: period PL.07 and its buildings are 2009–9999, so the periods do not overlap. The library starts the period in 2009 as before. |

The record also gives `code_cellarcond` (N or C). It does not match the floor boundary: for example, `PL.N.MFH.02` has `N` but its floor borders a cellar. It is not carried, and its meaning is still to be confirmed.

## Layers (#18, version 1.3.0)

Every wall, roof and floor construction has layers of `OpaqueMaterial`s with stable key-derived identifiers. Index 0 is the outermost layer; a floor's outer face is the ground or cellar side.

- **The declared U stays on the construction.** `Query.ThermalTransmittance(ConstructionRelationCluster, IPhysicalComponentConstruction, …)` returns it as it stands. The U of the layers alone is `Query.ThermalTransmittance(IEnumerable<(IStructureLayer, IMaterial?)>, HeatFlowDirection, bool)` applied to `GetStructureLayers` and `GetMaterial`. That overload is also the route to a floor's ground-contact U (#10, PN-EN ISO 13370).
- **TypicalAsBuilt:** one assembly per TABULA wall, roof and floor code.
  - The layers follow the TABULA name and the period's practice. The composition has no source.
  - One layer per assembly is fitted, rounded to 1 mm, so that the PN-EN ISO 6946 U reproduces the declared U.
  - Heat flow is horizontal for walls, upward for roofs and downward for floors, with no ground contact.
  - Floors carry the construction's own U (#17), without the cellar resistance and without the ground.
- **Tolerance:** |U_calc − U_declared| ≤ max(0.02 W/(m²K), 5 %), the constants `Create.ConstructionLibrary_PL_LayerTolerance_Absolute` and `_Relative`. The `ConstructionLibrary_PL_Layers` fact checks it and writes the deviation table below.
- **Solid brick walls** (`PL.Wall.ReEx.01.01`, `01.02`, `02.01`): no published λ reaches the TABULA U at the nominal thickness. A 2-brick wall of 510 mm gives U = 1.15 W/(m²K) with λ = 0.77, against 1.55 published. The masonry thickness is therefore the fitted layer, so these walls under-state their mass, and each description says so.
- **Large-panel periods:**
  - `PrefconConcretePanels` is a sandwich panel (RC / mineral wool / RC), the representative system of WUF-T / OW-T.
  - `H-Frame` of 1986–1992 is an expanded-clay concrete wall, the representative system of Szczecin / W-70.
- **Simplifications**, stated in the descriptions:
  - rafters, joists and timber-frame studs are not modelled; the layers are homogeneous;
  - a ventilated flat roof is taken from the inside up to the ventilated cavity.
- **Regulation:** one representative assembly per distinct Regulation construction (stage × group × U(max)).
  - Its insulation is in whole centimetres, the least that keeps U ≤ U(max) (`Query.IsCompliant`). The `ConstructionLibrary_PL_RegulationLayers` fact checks it.
  - External walls are solid brick 250 mm before 1975, aerated concrete 240 mm on cement-lime mortar from 1975 to 1990, and aerated concrete on thin-joint mortar from 1991, each with EPS.
- **InternalWall, PartyWall, IntermediateFloor:** `DEFAULT` layered assemblies for thermal mass, with no source and no declared U. They vary by period and, in the large-panel periods, by building type, and each set's source names them.

| Role | Until 1966 | 1967–1992 single-family / terraced | 1967–1992 multi-family / apartment block | From 1993 |
|---|---|---|---|---|
| InternalWall | solid brick 120 mm, lime plaster | hollow brick 120 mm, cement-lime plaster | RC panel 150 mm | aerated concrete 600, 120 mm |
| PartyWall | solid brick 380 mm, lime plaster | solid brick 250 mm | RC panel 150 mm | aerated concrete 700, 240 mm |
| IntermediateFloor | until 1945: timber joists with clay pugging; 1946–1966: Klein brick slab with light concrete and screed | RC slab 150 mm with screed | RC slab 150 mm with screed | RC slab 150 mm, floating screed on EPS 30 mm |

### Materials

All values were read on 2026-11-04 from a secondary source, *Tabl. ZA.1: Zestawienie parametrów fizycznych materiałów / wyrobów budowlanych wg PN-EN 12524, PN-EN ISO 6946 i PN-91/B-02020*. The table comes from *Ochrona cieplna – zadania na ćwiczenia*, a postgraduate course (Studia podyplomowe OiCEB), via [zanotowane.pl](https://zanotowane.pl/16/1384/).

- λ is the design value in medium-moist conditions; c is the dry specific heat.
- **The values are not checked against the original norms** ([Required Standards](Required-Standards#materials-16-phase-b)).
- No source gives μ, so it is not set.

| Material | λ [W/(mK)] | ρ [kg/m³] | c [J/(kgK)] | Tabl. ZA.1 row; notes |
|---|---|---|---|---|
| Solid ceramic brick masonry, cement-lime mortar (`PL.Material.SolidBrickMasonry`) | 0.77 | 1800 | 880 | row 20 "Mur z cegły ceramicznej pełnej na zaprawie c-w"; izosystems.pl (Wartości współczynnika lambda) gives 0.77 too, muratordom.pl (Współczynnik lambda) gives 0.70; 0.77 is used, the value of the norm table |
| Hollow ceramic brick masonry (dziurawka), cement-lime mortar (`PL.Material.HollowBrickMasonry`) | 0.62 | 1400 | 880 | row 21 "Mur z cegły dziurawki na zaprawie c-w" |
| Ceramic hollow block masonry (MAX) (`PL.Material.CeramicHollowBlockMasonry`) | 0.44 | 1100 | 880 | row 26 "Mur z pustaków ceramicznych MAX" for ρ and λ; the row prints no c, so c is DEFAULT, taken from the ceramic brick masonry of row 20 |
| Slag concrete (furnace slag) 1400 kg/m3 (`PL.Material.SlagConcrete_1400`) | 0.60 | 1400 | 840 | row 12 "Beton z żużla paleniskowego", ρ = 1400 |
| Slag concrete (furnace slag) 1200 kg/m3 (`PL.Material.SlagConcrete_1200`) | 0.50 | 1200 | 840 | row 12 "Beton z żużla paleniskowego", ρ = 1200 |
| Aerated concrete masonry 600 kg/m3, thin-joint mortar (`PL.Material.AeratedConcreteMasonry_600`) | 0.21 | 600 | 840 | row 15 "Mur z betonu komórkowego na cienkowarstwowej zaprawie klejącej", ρ = 600 |
| Aerated concrete masonry 600 kg/m3, cement-lime mortar (`PL.Material.AeratedConcreteMasonry_600_CementLimeMortar`) | 0.30 | 600 | 840 | row 16 "Mur z betonu komórkowego na zaprawie cementowo-wapiennej", ρ = 600 |
| Aerated concrete masonry 700 kg/m3, thin-joint mortar (`PL.Material.AeratedConcreteMasonry_700`) | 0.25 | 700 | 840 | row 15 "Mur z betonu komórkowego na cienkowarstwowej zaprawie klejącej", ρ = 700 |
| Expanded-clay concrete 1200 kg/m3 (`PL.Material.ExpandedClayConcrete_1200`) | 0.54 | 1200 | 840 | row 13 "Beton z kruszywa keramzytowego", ρ = 1200 |
| Reinforced concrete (`PL.Material.ReinforcedConcrete`) | 1.70 | 2500 | 840 | row 5 "Żelbet"; the same table also prints 2.30 / 2.50 W/(mK) for reinforced concrete with 1 % / 2 % steel in another column, and 1.70 is used |
| Plain concrete, stone aggregate, 2200 kg/m3 (`PL.Material.Concrete_2200`) | 1.30 | 2200 | 840 | row 7 "Beton zwykły z kruszywa kamiennego", ρ = 2200; another column prints 1.65 W/(mK) and c = 1000, and 1.30 is used |
| Light poured concrete (pumice or granulated slag aggregate) 1200 kg/m3 (`PL.Material.LightConcrete_1200`) | 0.40 | 1200 | 840 | row 11 "Beton z żużla pumeksowego lub granulowanego", ρ = 1200 |
| Expanded polystyrene (EPS) (`PL.Material.ExpandedPolystyrene`) | 0.040 | 30 | 1460 | row 145 "Styropian", ρ = 15-40 (30 used); the row also prints 0.045 for ρ = 10 and 0.043 for ρ = 20, and 0.040 is used |
| Mineral wool felt, mat or board (`PL.Material.MineralWool`) | 0.045 | 60 | 750 | row 121 "Filce, maty i płyty z wełny mineralnej", ρ = 40-80 (60 used) |
| Softwood (pine, spruce) across the grain (`PL.Material.Softwood`) | 0.16 | 550 | 2510 | row 49 "Sosna i świerk - w poprzek włókien" |
| Porous wood fibreboard (`PL.Material.PorousFibreboard`) | 0.06 | 300 | 2510 | row 54 "Płyty pilśniowe porowate"; another column prints 0.05, and 0.06 is used |
| Gypsum plasterboard (`PL.Material.GypsumPlasterboard`) | 0.23 | 1000 | 1000 | row 69 "Płyty gipsowo-kartonowe", ρ = 1000 |
| Lime plaster (`PL.Material.LimePlaster`) | 0.70 | 1700 | 840 | row 214 "Tynk wapienny" |
| Cement-lime plaster (`PL.Material.CementLimePlaster`) | 0.82 | 1850 | 840 | row 213 "Tynk lub gładź cementowo-wapienna" |
| Cement screed (`PL.Material.CementScreed`) | 1.00 | 2000 | 840 | row 211 "Tynk lub gładź cementowa" |
| Bituminous roofing felt (`PL.Material.RoofingFelt`) | 0.18 | 1000 | 1460 | row 163 "Papa asfaltowa" |
| Clay pugging (`PL.Material.ClayPugging`) | 0.85 | 1800 | 840 | row 72 "Glina"; the table has no row for pugging (polepa), so the clay row stands in for it |

### Assembly deviations

| Construction | Heat flow | Layers | U declared | U calc | Δ | Δ % |
|---|---|---|---|---|---|---|
| 2 brick wall (PL.Wall.ReEx.01.02) | Horizontal | Cement-lime plaster 15 / Solid ceramic brick masonry, cement-lime mortar 335 / Lime plaster 15 | 1.55 | 1.551 | +0.001 | +0.1 |
| Pitched roof insulated on rafter (PL.Roof.ReEx.01.03) | Upward | Bituminous roofing felt 5 / Softwood (pine, spruce) across the grain 25 / Mineral wool felt, mat or board 49 / Lime plaster 15 | 0.7 | 0.697 | -0.003 | -0.4 |
| Solid ground floor (PL.Floor.ReEx.01.01) | Downward | Plain concrete, stone aggregate, 2200 kg/m3 100 / Slag concrete (furnace slag) 1400 kg/m3 77 / Cement screed 40 | 2.2 | 2.197 | -0.003 | -0.2 |
| 1,5 brick wall1 (PL.Wall.ReEx.01.01) | Horizontal | Cement-lime plaster 15 / Solid ceramic brick masonry, cement-lime mortar 233 / Lime plaster 15 | 1.95 | 1.952 | +0.002 | +0.1 |
| Pitched roof insulated on ceilings (PL.Roof.ReEx.01.04) | Upward | Softwood (pine, spruce) across the grain 25 / Mineral wool felt, mat or board 29 / Softwood (pine, spruce) across the grain 25 / Lime plaster 15 | 0.9 | 0.894 | -0.006 | -0.6 |
| Flat roof nonventilated (PL.Roof.ReEx.01.02) | Upward | Bituminous roofing felt 10 / Cement screed 30 / Mineral wool felt, mat or board 35 / Reinforced concrete 150 / Cement-lime plaster 15 | 0.9 | 0.901 | +0.001 | +0.1 |
| Suspended floor (PL.Floor.ReEx.01.02) | Downward | Cement-lime plaster 15 / Reinforced concrete 150 / Slag concrete (furnace slag) 1400 kg/m3 119 / Cement screed 40 | 1.8 | 1.802 | +0.002 | +0.1 |
| 2 brick wall (PL.Wall.ReEx.02.01) | Horizontal | Cement-lime plaster 15 / Solid ceramic brick masonry, cement-lime mortar 338 / Cement-lime plaster 15 | 1.55 | 1.549 | -0.001 | -0.1 |
| Pitched roof insulated on rafter (PL.Roof.ReEx.02.03) | Upward | Bituminous roofing felt 5 / Softwood (pine, spruce) across the grain 25 / Mineral wool felt, mat or board 59 / Lime plaster 15 | 0.6 | 0.604 | +0.004 | +0.6 |
| Solid ground floor (PL.Floor.ReEx.02.01) | Downward | Plain concrete, stone aggregate, 2200 kg/m3 100 / Slag concrete (furnace slag) 1400 kg/m3 137 / Cement screed 40 | 1.8 | 1.801 | +0.001 | +0.1 |
| Flat roof nonventilated (PL.Roof.ReEx.02.02) | Upward | Bituminous roofing felt 10 / Cement screed 30 / Mineral wool felt, mat or board 75 / Reinforced concrete 150 / Cement-lime plaster 15 | 0.5 | 0.500 | 0.000 | +0.1 |
| Suspended floor (PL.Floor.ReEx.02.02) | Downward | Cement-lime plaster 15 / Reinforced concrete 150 / Slag concrete (furnace slag) 1400 kg/m3 186 / Cement screed 40 | 1.5 | 1.500 | 0.000 | 0.0 |
| hollowbloks (PL.Wall.ReEx.03.02) | Horizontal | Cement-lime plaster 15 / Ceramic hollow block masonry (MAX) 336 / Cement-lime plaster 15 | 1.03 | 1.031 | +0.001 | +0.1 |
| Pitched roof insulated on ceilings (PL.Roof.ReEx.03.04) | Upward | Mineral wool felt, mat or board 79 / Reinforced concrete 150 / Cement-lime plaster 15 | 0.5 | 0.499 | -0.001 | -0.1 |
| Solid ground floor (PL.Floor.ReEx.03.01) | Downward | Plain concrete, stone aggregate, 2200 kg/m3 100 / Expanded polystyrene (EPS) 12 / Cement screed 40 | 1.6 | 1.595 | -0.005 | -0.3 |
| Pitched roof insulated on rafter (PL.Roof.ReEx.03.03) | Upward | Bituminous roofing felt 5 / Softwood (pine, spruce) across the grain 25 / Mineral wool felt, mat or board 59 / Lime plaster 15 | 0.6 | 0.604 | +0.004 | +0.6 |
| PrefconConcretePanels (PL.Wall.ReEx.03.03) | Horizontal | Reinforced concrete 60 / Mineral wool felt, mat or board 21 / Reinforced concrete 150 | 1.3 | 1.315 | +0.015 | +1.2 |
| Flat roof ventilated (PL.Roof.ReEx.03.01) | Upward | Mineral wool felt, mat or board 64 / Reinforced concrete 150 / Cement-lime plaster 15 | 0.6 | 0.599 | -0.001 | -0.1 |
| Suspended floor (PL.Floor.ReEx.03.02) | Downward | Cement-lime plaster 15 / Reinforced concrete 150 / Expanded polystyrene (EPS) 17 / Cement screed 40 | 1.3 | 1.280 | -0.020 | -1.6 |
| average U-value for roofs or top ceilings / single-unit housing / construction years 1995 ... 2009 (SUH III) / not refurbished (DE.Roof.SyAv.09.01) | Upward | Bituminous roofing felt 10 / Expanded polystyrene (EPS) 109 / Reinforced concrete 150 / Cement-lime plaster 15 | 0.33 | 0.330 | 0.000 | +0.1 |
| PrefconConcretePanels (PL.Wall.ReEx.04.03) | Horizontal | Reinforced concrete 60 / Mineral wool felt, mat or board 21 / Reinforced concrete 150 | 1.3 | 1.315 | +0.015 | +1.2 |
| Pitched roof insulated on ceilings (PL.Roof.ReEx.04.04) | Upward | Mineral wool felt, mat or board 101 / Reinforced concrete 150 / Cement-lime plaster 15 | 0.4 | 0.401 | +0.001 | +0.4 |
| Solid ground floor (PL.Floor.ReEx.04.01) | Downward | Plain concrete, stone aggregate, 2200 kg/m3 100 / Expanded polystyrene (EPS) 15 / Cement screed 40 | 1.4 | 1.425 | +0.025 | +1.8 |
| brickwall & internal  insulation (3 layer) (PL.Wall.ReEx.04.01) | Horizontal | Cement-lime plaster 15 / Solid ceramic brick masonry, cement-lime mortar 250 / Mineral wool felt, mat or board 66 / Gypsum plasterboard 12.5 | 0.49 | 0.492 | +0.002 | +0.3 |
| Pitched roof insulated on rafter (PL.Roof.ReEx.04.03) | Upward | Bituminous roofing felt 5 / Softwood (pine, spruce) across the grain 25 / Mineral wool felt, mat or board 74 / Lime plaster 15 | 0.5 | 0.503 | +0.003 | +0.5 |
| H-Frame (PL.Wall.ReEx.04.04) | Horizontal | Cement-lime plaster 15 / Expanded-clay concrete 1200 kg/m3 379 / Cement-lime plaster 15 | 1.1 | 1.101 | +0.001 | +0.1 |
| Flat roof ventilated (PL.Roof.ReEx.04.01) | Upward | Mineral wool felt, mat or board 79 / Reinforced concrete 150 / Cement-lime plaster 15 | 0.5 | 0.499 | -0.001 | -0.1 |
| Suspended floor (PL.Floor.ReEx.04.02) | Downward | Cement-lime plaster 15 / Reinforced concrete 150 / Expanded polystyrene (EPS) 22 / Cement screed 40 | 1.1 | 1.103 | +0.003 | +0.3 |
| LightFrame (PL.Wall.ReEx.05.05) | Horizontal | Porous wood fibreboard 20 / Mineral wool felt, mat or board 87 / Gypsum plasterboard 12.5 | 0.4 | 0.401 | +0.001 | +0.4 |
| Pitched roof insulated on ceilings (PL.Roof.ReEx.05.04) | Upward | Mineral wool felt, mat or board 101 / Reinforced concrete 150 / Cement-lime plaster 15 | 0.4 | 0.401 | +0.001 | +0.4 |
| Solid ground floor (PL.Floor.ReEx.05.01) | Downward | Plain concrete, stone aggregate, 2200 kg/m3 100 / Expanded polystyrene (EPS) 27 / Cement screed 40 | 1 | 0.998 | -0.002 | -0.2 |
| brickwall & internal  insulation (3 layer) (PL.Wall.ReEx.05.01) | Horizontal | Cement-lime plaster 15 / Solid ceramic brick masonry, cement-lime mortar 250 / Mineral wool felt, mat or board 211 / Gypsum plasterboard 12.5 | 0.19 | 0.190 | 0.000 | +0.1 |
| H-Frame (PL.Wall.ReEx.05.02) | Horizontal | Cement-lime plaster 10 / Expanded polystyrene (EPS) 185 / Expanded-clay concrete 1200 kg/m3 240 / Cement-lime plaster 15 | 0.19 | 0.190 | 0.000 | -0.1 |
| Flat roof ventilated (PL.Roof.ReEx.05.01) | Upward | Mineral wool felt, mat or board 79 / Reinforced concrete 150 / Cement-lime plaster 15 | 0.5 | 0.499 | -0.001 | -0.1 |
| Suspended floor (PL.Floor.ReEx.05.02) | Downward | Cement-lime plaster 15 / Reinforced concrete 150 / Expanded polystyrene (EPS) 36 / Cement screed 40 | 0.8 | 0.796 | -0.004 | -0.5 |
| hollowbloks (PL.Wall.ReEx.05.03) | Horizontal | Cement-lime plaster 10 / Expanded polystyrene (EPS) 191 / Ceramic hollow block masonry (MAX) 250 / Cement-lime plaster 15 | 0.18 | 0.180 | 0.000 | +0.2 |
| hollowbloks (PL.Wall.ReEx.06.02) | Horizontal | Cement-lime plaster 10 / Expanded polystyrene (EPS) 191 / Ceramic hollow block masonry (MAX) 250 / Cement-lime plaster 15 | 0.18 | 0.180 | 0.000 | +0.2 |
| Pitched roof insulated on ceilings (PL.Roof.ReEx.06.04) | Upward | Mineral wool felt, mat or board 139 / Reinforced concrete 150 / Cement-lime plaster 15 | 0.3 | 0.300 | 0.000 | -0.1 |
| Suspended floor (PL.Floor.ReEx.06.02) | Downward | Cement-lime plaster 15 / Reinforced concrete 150 / Expanded polystyrene (EPS) 52 / Cement screed 40 | 0.6 | 0.604 | +0.004 | +0.6 |
| brickwall & internal  insulation (3 layer) (PL.Wall.ReEx.06.01) | Horizontal | Cement-lime plaster 15 / Solid ceramic brick masonry, cement-lime mortar 250 / Mineral wool felt, mat or board 211 / Gypsum plasterboard 12.5 | 0.19 | 0.190 | 0.000 | +0.1 |
| Flat roof ventilated (PL.Roof.ReEx.06.01) | Upward | Mineral wool felt, mat or board 101 / Reinforced concrete 150 / Cement-lime plaster 15 | 0.4 | 0.401 | +0.001 | +0.4 |
| brickwall & internal  insulation (3 layer) (PL.Wall.ReEx.07.01) | Horizontal | Cement-lime plaster 15 / Solid ceramic brick masonry, cement-lime mortar 250 / Mineral wool felt, mat or board 211 / Gypsum plasterboard 12.5 | 0.19 | 0.190 | 0.000 | +0.1 |
| Pitched roof insulated on ceilings (PL.Roof.ReEx.07.04) | Upward | Mineral wool felt, mat or board 169 / Reinforced concrete 150 / Cement-lime plaster 15 | 0.25 | 0.250 | 0.000 | -0.1 |
| Suspended floor (PL.Floor.ReEx.07.02) | Downward | Cement-lime plaster 15 / Reinforced concrete 150 / Expanded polystyrene (EPS) 66 / Cement screed 40 | 0.5 | 0.498 | -0.002 | -0.3 |
| hollowbloks (PL.Wall.ReEx.07.02) | Horizontal | Cement-lime plaster 10 / Expanded polystyrene (EPS) 191 / Ceramic hollow block masonry (MAX) 250 / Cement-lime plaster 15 | 0.18 | 0.180 | 0.000 | +0.2 |
| Flat roof ventilated (PL.Roof.ReEx.07.01) | Upward | Mineral wool felt, mat or board 139 / Reinforced concrete 150 / Cement-lime plaster 15 | 0.3 | 0.300 | 0.000 | -0.1 |

## Glazing (#19, versions 1.4.0 to 1.6.0)

Every TypicalAsBuilt window construction has **pane layers** (`OpeningConstructionPart.Pane`, index 0 outermost, keyed `<construction key>.Pane.<i>`) and declares the **Uf and Ψg** of its frame generation. The declared Uw and g stay, so:
- the library construction, which has no outline, keeps its TABULA Uw, also through `Query.ThermalTransmittance(ConstructionRelationCluster, IOpeningConstruction, …)`;
- a copy with an outline whose holes are the panes gets Uw = (Ag·Ug + Af·Uf + lg·Ψg) / (Ag + Af) per PN-EN ISO 10077-1, with Ug from the pane layers per PN-EN 673 (`Query.GlazingThermalTransmittance`).

[Opening Generation](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Opening-Generation) copies only Uw, g and τv for now, so the openings it generates keep the declared Uw.

All values were read on 2026-11-16. Every one is either tagged with its secondary source or `DEFAULT`, and none is checked against the original norm ([Required Standards](Required-Standards#glazing-16-phase-c-implemented-in-19)).

### Glass and gas

| Material | Values | Source |
|---|---|---|
| Clear float glass (`PL.Material.FloatGlass`) | λ 1.0 W/(mK), ε 0.837 / 0.837, τv 0.90, τe 0.83 | ε: PN-EN 673 / PN-EN 12898 as reproduced in the ift report 11-003309-PR01. λ, τv, τe: `DEFAULT` |
| Float glass with a low-e coating on its front face (`PL.Material.FloatGlass_LowE`) | ε 0.03 (front) / 0.837 (back), otherwise as clear glass | the coating of the ift report's units; the pane is the inner pane, coating on face 3 |
| Air (`PL.Material.Air`) | λ = 2.873e-3 + 7.760e-5·T, μ = 3.723e-6 + 4.940e-8·T, cp = 1002.737 + 1.2324e-2·T, M = 28.97 | ISO 15099 as reproduced in the Modelica Buildings library 2.0.0. The stored values are those at 283 K; ρ is the ideal-gas density at 101325 Pa |
| Argon (`PL.Material.Argon`) | λ = 2.285e-3 + 5.149e-5·T, μ = 3.379e-6 + 6.451e-8·T, cp = 521.9285, M = 39.948 | the same; at 283 K within 0.5 % of the PN-EN 673 table (λ 0.01684, μ 2.164e-5) |
| Argon 90 %, air 10 % (`PL.Material.Argon90`) | the volume-fraction weighted sum of argon and air | the fill of the ift report's argon units, PN-EN 673 mixing rule |

### Glazing types

One glazing type per TABULA window name. Ug is calculated per PN-EN 673: vertical glazing, Tm = 283 K, ΔT = 15 K.

| TABULA window | Pane layers (mm) | Ug [W/(m²K)] | Reference |
|---|---|---|---|
| single glazed, wood frame | 4 | 5.798 | Pressglass *Szklane fiszki*: 5.6–5.8 |
| French window (coupled) | 4 / air 40 / 4 | 2.801 | gap and panes `DEFAULT` |
| wood frame, double glazed air filled (7,5 mm gap) | 4 / air 7.5 / 4 | 3.134 | gap from the TABULA name, panes `DEFAULT` |
| plastic frame, glass unit (one cell) | 4 / air 12 / 4 low-e | 1.597 | ift type 5: 1.62 |
| plastic frame, glass unit (one cell gas filled) | 4 / argon 90 % 16 / 4 low-e | 1.113 | Pressglass: 1.0–1.1; 16 mm gap `DEFAULT` |

- **The one-cell air unit is low-e.** An uncoated unit (Ug 2.8–3.2) cannot give the TABULA Uw of 1.4–1.6.
- **Check against a published result:** the library's materials, rebuilt as the ift report's type 16 (4/12/4, 90 % argon, ε 0.03 on face 3), give Ug 1.263 against the published 1.28.

### Frames

| Frame generation | TABULA windows | Uf [W/(m²K)] | Ψg [W/(mK)] | Source |
|---|---|---|---|---|
| `TimberSingle` | single glazed, wood frame | 2.0 | 0 | Uf: PN-EN ISO 10077-1 Figure D.2, softwood, at d_f = 50 mm (`DEFAULT` thickness). Ψg: no sealed unit, no spacer (`DEFAULT`) |
| `TimberCoupled` | French window | 1.8 | 0 | Uf: Figure D.2 at d_f = (60 + 40 + 40) / 2 = 70 mm per Figure D.3 d) (`DEFAULT` thicknesses). Ψg: as above |
| `TimberDouble` | wood frame, double glazed (7,5 mm gap) | 1.9 | 0.04 | Uf: Figure D.2 at d_f = 60 mm. Ψg: Table E.1, timber frame, uncoated glazing |
| `PVC` | plastic frame, 1993–2002 | 2.0 | 0.06 | Uf: clause D.2, three-chamber reinforced PVC. Ψg: Table E.1, plastic frame, low-e glazing; ift WA-17/1 gives 0.077 (Pilkington TGI leaflet) |
| `PVC_WarmEdge` | plastic frame, from 2003 | 1.4 | 0.04 | ITB, Budujemy Dom 6/2007: Uf 1.4–2.1 for current PVC systems (lower bound used), warm-edge Ψ 0.040–0.045; TGI spacer in PVC 0.04 per WA-17/1. Not norm values |

- **Timber single glazing is not modelled as a box window.** TABULA's Uw of 5.0 describes a one-pane window, not a box window with two panes.
- **The 2003 split for PVC** was decided on 2026-11-16. With the annex defaults, the PVC windows from 2003 were 29–41 % above the TABULA Uw.

### Uw at the reference size

The `ConstructionLibrary_PL_Glazing` fact checks each TypicalAsBuilt set. It takes the PN-EN ISO 10077-1 reference window, 1.23 × 1.48 m with one light, and gives it the frame width of the set's living-room window layout ([Opening Sizes](Opening-Sizes)).
- **Tolerance:** |Uw − Uw_TABULA| ≤ max(0.1 W/(m²K), 20 %), the constants `Create.ConstructionLibrary_PL_WindowTolerance_Absolute` and `_Relative`.
- **The tolerance is set from the deviations below,** and the fact fails if it exceeds the largest deviation by more than 2 percentage points.

| TABULA windows | Frame width [m] | F_f | Uw | Uw TABULA | Δ % |
|---|---|---|---|---|---|
| single glazed, wood frame (01.01, 02.01) | 0.10 | 0.28 | 4.751 | 5.0 | −5.0 |
| French window (02.02, 03.01, 04.01) | 0.10 | 0.28 | 2.525 | 2.6 | −2.9 |
| wood frame, double glazed (03.02, 04.02) | 0.10 | 0.28 | 2.895 | 2.6 | +11.3 |
| plastic frame, one cell (05.02) | 0.12 | 0.33 | 1.875 | 1.6 | +17.2 |
| plastic frame, one cell (06.02) | 0.12 | 0.33 | 1.631 | 1.5 | +8.7 |
| plastic frame, one cell gas filled (06.04) | 0.12 | 0.33 | 1.305 | 1.2 | +8.7 |
| plastic frame, one cell (07.02) | 0.12 | 0.33 | 1.631 | 1.4 | +16.5 |
| plastic frame, one cell gas filled (07.04) | 0.12 | 0.33 | 1.305 | 1.1 | +18.6 |

The largest deviation is in 2009+. There TABULA lowers Uw (1.5 → 1.4, 1.2 → 1.1) while the window code names the same glazing. The fact's report, `reports/ConstructionGlazing.md`, also lists the Uw of each layout at its own size, where F_f is 0.29–0.37.

## Doors TABULA lacks (#19, version 1.7.0)

| Role | TypicalAsBuilt | Regulation |
|---|---|---|
| `DoorToUnheatedSpace` | the TABULA door construction (`DEFAULT`: a door to an unheated staircase, cellar or attic taken as the external door) | the door U(max), where the stage sets one |
| `GarageDoor` | until 2002: *Garage door, uninsulated steel*, U 6.53 W/(m²K); from 2003: *Garage door, insulated steel sectional*, U 1.76 W/(m²K) | none: no stage limits a garage door, and the set's source says so |

- **Where the garage-door U comes from:** no Polish source gives one, so the default U-factors of the Washington State Energy Code stand in. WAC 51-11C-610714, Table A107.1(4), gives 1.15 Btu/(h·ft²·°F) for "uninsulated, all products". For a sectional door with 1-3/8 in EPS, thermally broken, it gives 0.31, the row nearest to the 40 mm foam panels of doors sold in Poland.
- **Conversion:** 1 Btu/(h·ft²·°F) = 5.678263 W/(m²K).
- **The 2003 split** is the TABULA period boundary (`DEFAULT`).

## Related

* [Opening Generation](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Opening-Generation): clones the library's window and door constructions per outline and copies their declared U, g and τv (not yet Uf and Ψg).
* [Required Standards](Required-Standards): the norms phase 2 needs, and the secondary sources standing in for them.
* [Opening Sizes](Opening-Sizes): the window and door sizes the library's window and door constructions are cloned to.
* [DiGi.Analytical.Building.Regulation](DiGi.Analytical.Building.Regulation): generated API reference.
