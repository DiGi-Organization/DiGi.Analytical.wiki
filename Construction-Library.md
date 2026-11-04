# Construction Library

`Create.ConstructionLibrary_PL()` builds the Polish construction library, and `Query.EmbeddedConstructionLibrary_PL()` reads its embedded copy (`DiGi.Analytical.Building.Regulation`). The library is built in phases:
- Phase 1 (DiGi-Organization/DiGi.Analytical#15) gives declared U-values.
- Phase 2 (DiGi-Organization/DiGi.Analytical#16) is split into sub-issues #17 to #20 and DiGi-Organization/DiGi.GIS.Analytical#7.

The current version is **1.2.0**: 1.2.0 added the Regulation sets of the norm stages before 1998-04-29 (#20); 1.1.0 the typology data (#17).

## Sets

| Flavour | Keyed by | Source |
|---|---|---|
| `TypicalAsBuilt` | year built × building type, the 7 TABULA periods | the 26 buildings of the Polish TABULA typology (webtool.building-typology.eu, read 2026-10-30). An apartment block before 1967 takes the multi-family constructions. |
| `Regulation` | design date × building type (× climate zone: walls until 1975, windows 1983–2013) | k(max) of the norms PN-53/57 to PN-91/B-02020 from 1955-01-01 (version 1.2.0, #20), then U(max) of every stage of the technical conditions from 1998-04-29 ([Required Standards](Required-Standards#regulation-stages-before-1998-04-29-16-phase-d)) |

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

## Related

* [Opening Generation](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Opening-Generation): clones the library's window and door constructions per outline and copies their declared U, g and τv.
* [Required Standards](Required-Standards): the norms phase 2 needs, and the secondary sources standing in for them.
* [Opening Sizes](Opening-Sizes): the window and door sizes the library's window and door constructions are cloned to.
* [DiGi.Analytical.Building.Regulation](DiGi.Analytical.Building.Regulation): generated API reference.
