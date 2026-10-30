# Required Standards

This page lists every norm and standard the Polish heat-demand chain needs, and whether we have its text. The chain covers:
- opening sizes (DiGi-Organization/DiGi.GIS.Analytical#6);
- usage profiles (DiGi-Organization/DiGi.Analytical#9);
- the construction library (DiGi-Organization/DiGi.Analytical#15 and #16);
- opening generation (DiGi-Organization/DiGi.GIS.Analytical#2);
- the heat-demand calculation (DiGi-Organization/DiGi.Analytical#10).

**Why this page exists.** None of the norms in the first table could be read online on 2026-10-30. Where the code already uses one of their values or methods, it was taken from a **secondary source**: a paper, training material or manufacturer table that reproduces the norm. Following the decision on #16, such values are tagged `PN-xx as reproduced in <source>` and count as **not checked against the original**.

When a norm is obtained:
1. Check every value tagged with it.
2. Move its row to [Checked](#checked), with the date and the values that changed.
3. Raise the version of the library holding those values.

## Missing

"Now" says what stands in for the norm today:
- a secondary source, from [Secondary sources in use](#secondary-sources-in-use);
- `DEFAULT`, an uncited value;
- nothing, when the feature is not built yet.

Titles marked *(to confirm)* were not read on the norm itself.

### Materials (#16 phase B)

| Standard | Supplies | Used by | Now |
|---|---|---|---|
| **PN-EN ISO 10456**: Building materials and products — Hygrothermal properties — Tabulated design values and procedures for determining declared and design thermal values | design λ, ρ, c and μ of generic building materials (its tables 3 and 4) | the material catalogue of #16 B, used by `Create.ConstructionLibrary_PL` | nothing; the λ values in technical press differ from each other (solid brick masonry is given as both 0.77 and 0.70 W/(mK)) |
| **PN-EN 12524** (withdrawn; superseded by PN-EN ISO 10456): Building materials and products — Hygrothermal properties — Tabulated design values | the same tables, as used in Polish design in the 2000s | #16 B, as a cross-check for buildings of 2000–2009 | nothing |
| **PN-91/B-02020**, Annex: *Ochrona cieplna budynków — Wymagania i obliczenia* | λ of the materials of Polish buildings before 1998: hollow brick, slag concrete, expanded-clay concrete, the panel concretes | #16 B, for the historical assemblies of the TABULA periods to 1992 | nothing |

### Opaque elements (implemented, not checked)

| Standard | Supplies | Used by | Now |
|---|---|---|---|
| **PN-EN ISO 6946**: Building components and building elements — Thermal resistance and thermal transmittance — Calculation methods | surface resistances R_si / R_se by heat-flow direction; air-layer resistances; the layered U | `Query.SurfaceResistance`, `Query.AirLayerThermalResistance` (cites the 2008 edition), `Query.ThermalTransmittance` | implemented from secondary knowledge of the method |
| **PN-EN ISO 13370**: Thermal performance of buildings — Heat transfer via the ground — Calculation methods | ground-floor and basement U by characteristic dimension B′ and the soil | `Query.ThermalTransmittance(…, groundContact)`, ground floors as layers (#16 B), #10 | the ground method in code; TABULA's declared floor U |

### Glazing (#16 phase C)

| Standard | Supplies | Used by | Now |
|---|---|---|---|
| **PN-EN 673**: Glass in building — Determination of thermal transmittance (U value) — Calculation method | Ug of a glazing unit from its panes, gaps and gas | `Query.GlazingThermalTransmittance` | implemented, not checked |
| **ISO 15099**: Thermal performance of windows, doors and shading devices — Detailed calculations | gas property coefficients (conductivity, viscosity, specific heat against temperature) | `FluidMaterial`, `Query.GlazingThermalTransmittance` | implemented, not checked |
| **PN-EN ISO 10077-1**:2017-10: Thermal performance of windows, doors and shutters — Calculation of thermal transmittance — Part 1: General | the formula Uw = (Ag·Ug + Af·Uf + lg·Ψg) / (Ag + Af); the annex tables of default Uf by frame material and depth, and Ψg by spacer | `Query.ThermalTransmittance(IOpeningConstruction, …)`; the Uf / Ψg per frame generation of #16 C | the formula is implemented. Ψg comes from a manufacturer table (Pressglass); Uf has nothing. |
| **PN-EN 410**: Glass in building — Determination of luminous and solar characteristics of glazing | g and τv from the pane spectra | #16 C pane layers (`TransparentMaterial`) | TABULA's g_gl,n only |

### Regulation stages before 1998-04-29 (#16 phase D)

The thermal limits in force before the first technical conditions with U(max) (Dz.U. 1997 nr 132 poz. 878) were set by norms, not acts. Today a design date before 1998-04-29 falls back to TypicalAsBuilt.

| Standard | Supplies | Used by | Now |
|---|---|---|---|
| **PN-57/B-02405** *(title to confirm)* | k_max from the late 1950s | `RegulatedHeatTransferCoefficientsManager` (#16 D) | the k_max history tables of LIS and Miros, which differ on the in-force dates |
| **PN-64/B-03404** *(title to confirm)* | k_max from 1966 or 1968 (the sources differ), dependent on the climate zone: wall k = 1.0–1.25 kcal/(m²·h·°C) by zone | #16 D | the same secondary tables |
| **PN-74/B-03404** *(title to confirm)* | k_max without zones: wall 1.0 kcal/(m²·h·°C) | #16 D | the same |
| **PN-82/B-02020**: *Ochrona cieplna budynków — Wymagania i obliczenia* | k_max from 1983: wall 0.75 W/(m²K) | #16 D | the same |
| **PN-91/B-02020**: *Ochrona cieplna budynków — Wymagania i obliczenia* | k_max from 1992: wall 0.55 W/(m²K) | #16 D | the same |

### Climate (#16 phase E, #10)

| Standard | Supplies | Used by | Now |
|---|---|---|---|
| **PN-82/B-02403**: *Ogrzewnictwo — Temperatury obliczeniowe zewnętrzne* | the design outdoor temperatures, and the map of climate zones I–V | `Enums.ClimateZone` (the window limits until 2013); #16 E digitises the map | `ClimateZone.Undefined`, which falls back to the zone I–III set |
| **PN-EN 12831-1** and its **national annex**: Energy performance of buildings — Method for calculation of the design heat load — Part 1: Space heating load | the design heat load; the national annex gives the Polish design temperatures | #10 (design heat load) | nothing |

### Calculation (#10)

| Standard | Supplies | Used by | Now |
|---|---|---|---|
| **PN-EN ISO 52016-1**: Energy performance of buildings — Energy needs for heating and cooling, internal temperatures and sensible and latent heat loads — Part 1: Calculation procedures | the monthly quasi-steady method | #10 | nothing; #10 has to choose it or the 2015 Polish methodology |
| **PN-EN ISO 13790** (withdrawn; superseded by PN-EN ISO 52016-1): Energy performance of buildings — Calculation of energy use for space heating and cooling | the monthly method and the intermittent-heating correction, both named by the 2015 methodology | #10; the [Usage Profiles](Usage-Profiles) gaps (β, intermittent heating) | the ASHRAE β; continuous heating |

### Usage profiles (#9 gaps)

| Standard | Supplies | Used by | Now |
|---|---|---|---|
| **PN-EN 16798-1**: Energy performance of buildings — Ventilation for buildings — Part 1: Indoor environmental input parameters for design and assessment of energy performance of buildings… | occupant density, per-person gains and schedules by building use (Annex B) | `HVAC.Create.UsageProfile`, `HVAC.Create.InternalCondition` | ASHRAE 90.1-1989 through the Seattle Energy Code copy |
| **ASHRAE Standard 90.1-1989** and its User's Manual | the original Table B102 and schedule tables | `HVAC.Create.UsageProfile` (tag `ASHRAE-90.1`) | the Seattle Energy Code 2018, Appendix B, which reproduces them |

### Openings (#6 gaps)

| Standard | Supplies | Used by | Now |
|---|---|---|---|
| **BN-85/7153-02** *(title to confirm)*: the catalogue of typical windows and balcony doors | frame sizes, the fitting gaps, sash counts | `Create.OpeningSizeLibrary_PL` (tag `PL-BN85`) | the reproduction on kb.pl and muratorplus |
| **PN-B-91000** *(title to confirm)* | window dimensions | `Create.OpeningSizeLibrary_PL` | nothing |
| **PN-88/B-10085** *(title to confirm)* | listed by #6 for door dimensions | `Create.OpeningSizeLibrary_PL` (door sizes) | `DEFAULT`, and WT § 62 for the clear size |
| Large-panel system catalogues (ITB, Centrum Techniki Budownictwa Mieszkaniowego): documentation, not norms | window schedules per axis and room of W-70, Wk-70, Szczecin, OWT-67, OWT-75, WUF-T | the panel sets of `Create.OpeningSizeLibrary_PL` | catalogue windows fitted to the module (ITB 2019 gives the modules) |

### Out of scope, listed for later

| Standard | Supplies | Would be used by |
|---|---|---|
| **PN-EN ISO 14683**: Thermal bridges in building construction — Linear thermal transmittance — Simplified methods and default values | default Ψ of thermal bridges | #10. Until then, TABULA's ΔU_tb surcharge stands in (#16 A). |

### How to obtain them

- **Current PN and PN-EN norms:** buy them from the PKN shop, or read them in the PKN reading room.
- **Withdrawn norms** (PN-EN 12524, PN-EN ISO 13790, the PN-xx/B norms): the PKN reading room, or the norm collection of a technical university library.
- **BN norms:** the digital library of the Lublin University of Technology holds scans. Its pages were not reachable for #6.
- **ASHRAE 90.1-1989:** the ASHRAE bookstore (historical editions).

## Available

Primary sources already read and cited in code:

| Source | Gives | Used by |
|---|---|---|
| Dz.U. 1928 nr 23 poz. 202 | windows ≥ 1/10 of the floor area | `Create.OpeningSizeLibrary_PL` (`PL-1928`) |
| Technical conditions: Dz.U. 1997 nr 132 poz. 878; Dz.U. 2002 nr 75 poz. 690; Dz.U. 2008 nr 201 poz. 1238; Dz.U. 2013 poz. 926; Dz.U. 2017 poz. 2285; consolidated text Dz.U. 2022 poz. 1225 | U(max) by stage; § 62 doors, § 134 set-points, § 223 the interstorey strip | `HVAC.Create.RegulatedHeatTransferCoefficientsManager`, `Create.ConstructionLibrary_PL` (Regulation sets), `Create.OpeningSizeLibrary_PL`, `HVAC.Create.UsageProfile` |
| Energy-certificate methodology, Dz.U. 2015 poz. 376, Annex 1 (amended by Dz.U. 2017 poz. 22, 2019 poz. 1829, 2023 poz. 697) | Tables 23–27, eq. 70 | `HVAC.Create.UsageProfile`, `HVAC.Create.InternalCondition` (`PL-376`) |
| TABULA web tool (webtool.building-typology.eu), the Polish national typology | the 26 typology buildings: U, g_gl,n, F_f, ΔU_tb | `Create.ConstructionLibrary_PL` (TypicalAsBuilt sets) |
| ITB, *Diagnostyka budynków wielkopłytowych*, training materials, 2019 | modules and storey heights of the large-panel systems | `Create.OpeningSizeLibrary_PL` (`PL-ITB`) |

## Secondary sources in use

| Source | Stands in for | Used by |
|---|---|---|
| A. Lis, a k_max history table ([baztech](https://yadda.icm.edu.pl/baztech/element/bwmeta1.element.baztech-7e0a2104-5809-4d2a-ba5d-749971da2e8c/c/LIS_A..pdf)) | PN-57/B-02405 to PN-91/B-02020 | #16 D |
| Miros, *Wyzwania* 19/2014 ([baztech](https://yadda.icm.edu.pl/baztech/element/bwmeta1.element.baztech-4420ca0f-04f0-42f4-9751-cdb8199cb0bc/c/Miros_Wyzwania_19_2014.pdf)) | the same; its in-force dates differ from Lis | #16 D |
| Firkowicz-Pogorzelska, ITB ([baztech](https://yadda.icm.edu.pl/baztech/element/bwmeta1.element.baztech-article-BTB2-0008-0033/c/Firkowicz-Pogorzelska.pdf)); the host refused automated reading, so not read yet | the history of the Polish thermal requirements | #16 D |
| kb.pl (2023) and muratorplus, BN-85 window tables | BN-85/7153-02 | `Create.OpeningSizeLibrary_PL` |
| Pressglass, Ψ of spacers ([pressglass.com](https://www.pressglass.com/pl/?p=63348)), citing ift WA-17/1 and EN ISO 10077 | the Ψg annex of PN-EN ISO 10077-1 | #16 C |
| Seattle Energy Code 2018, Appendix B | ASHRAE 90.1-1989 Table B102 and schedules | `HVAC.Create.UsageProfile` |
| Fundacja Hereditas (2024); J. Roguska, KAiU 56(1), 2011 | dimensioned pre-war inventories (not a norm) | `Create.OpeningSizeLibrary_PL` |

## Checked

Norms whose text has been obtained and whose tagged values have been checked against it.

| Standard | Date | Values changed | Issue |
|---|---|---|---|

_None yet._

## Related

* [Usage Profiles](Usage-Profiles): the usage gaps that depend on PN-EN 16798-1 and PN-EN ISO 13790.
* [Opening Sizes](Opening-Sizes): the opening gaps that depend on BN-85/7153-02, PN-B-91000 and PN-88/B-10085.
* [DiGi.Analytical.Building.Regulation](DiGi.Analytical.Building.Regulation): generated API reference.
