# Required Standards

> **End-to-end map:** [Heat Demand Calculation](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Heat-Demand-Calculation) traces every heat-demand value through each step to its code, data source, assumptions and provenance, and defines the identity of a result (method, method version, input variant).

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
| **PN-EN ISO 10456**: Building materials and products — Hygrothermal properties — Tabulated design values and procedures for determining declared and design thermal values | design λ, ρ, c and μ of generic building materials (its tables 3 and 4) | the material catalogue of #16 B, used by `Create.ConstructionLibrary_PL` | not reproduced by the source in use: the catalogue takes the PN-EN 12524 / PN-91/B-02020 values of Tabl. ZA.1 (below). The λ values in technical press differ from each other: solid brick masonry is given as 0.77 (Tabl. ZA.1, izosystems.pl) and as 0.70 W/(mK) (muratordom.pl), and 0.77 is used. **Not checked against the original** |
| **PN-EN 12524** (withdrawn; superseded by PN-EN ISO 10456): Building materials and products — Hygrothermal properties — Tabulated design values | the same tables, as used in Polish design in the 2000s | #16 B: λ, ρ and c of the 22 materials of `Create.ConstructionLibrary_PL` (#18, version 1.3.0) | as reproduced in Tabl. ZA.1 (below). **Not checked against the original** |
| **PN-91/B-02020**, Annex: *Ochrona cieplna budynków — Wymagania i obliczenia* | λ of the materials of Polish buildings before 1998: hollow brick, slag concrete, expanded-clay concrete, the panel concretes | #16 B, for the historical assemblies of the TABULA periods to 1992 | as reproduced in Tabl. ZA.1, beside the PN-EN 12524 column; where the two columns differ, the description of the material names both and the one used. **Not checked against the original** |

### Opaque elements (implemented, not checked)

| Standard | Supplies | Used by | Now |
|---|---|---|---|
| **PN-EN ISO 6946**: Building components and building elements — Thermal resistance and thermal transmittance — Calculation methods | surface resistances R_si / R_se by heat-flow direction; air-layer resistances; the layered U | `Query.SurfaceResistance`, `Query.AirLayerThermalResistance` (cites the 2008 edition), `Query.ThermalTransmittance` | implemented from secondary knowledge of the method |
| **PN-EN ISO 13370**: Thermal performance of buildings — Heat transfer via the ground — Calculation methods | ground-floor and basement U by characteristic dimension B′ and the soil | `Query.ThermalTransmittance(…, groundContact)`, ground floors as layers (#18); `Energy.Query.GroundThermalTransmittance` and `ExposedPerimeter` (#21) | slab on ground in the steady state (#21), implemented from secondary knowledge of the method; the conventions (λ_g = 2.0 W/(mK) for sand/gravel, R_f without R_si, party walls out of the exposed perimeter) as reproduced in BRE BR 443 (below). R_f comes from the floor's layers through the layer-list overload, never its declared U. **Not checked against the original** |

### Glazing (#16 phase C, implemented in #19)

The glazing of `Create.ConstructionLibrary_PL` (versions 1.4.0 to 1.6.0) is described on [Construction Library](Construction-Library#glazing-19-versions-140-to-160).

| Standard | Supplies | Used by | Now |
|---|---|---|---|
| **PN-EN 673**: Glass in building — Determination of thermal transmittance (U value) — Calculation method | Ug of a glazing unit from its panes, gaps and gas; he = 23, hi = 8 W/(m²K) at the corrected emissivity 0.837 | `Query.GlazingThermalTransmittance`; the pane layers of #19 | the method is implemented, not checked. The library's glass emissivities and boundary conditions are as reproduced in the ift report 11-003309-PR01 (below), and the library's materials reproduce its 4/12/4 argon Ug of 1.28 as 1.263. **Not checked against the original** |
| **PN-EN 12898**: Glass in building — Determination of the emissivity | the normal emissivity of coated and uncoated glass (εn 0.89 uncoated; ε 0.03 for the low-e coating) | the glass materials of #19 | as reproduced in the ift report 11-003309-PR01. **Not checked against the original** |
| **ISO 15099**: Thermal performance of windows, doors and shading devices — Detailed calculations | gas property coefficients (conductivity, viscosity, specific heat as a + b·T) and molar mass | `FluidMaterial`, `Query.GlazingThermalTransmittance`; the air and argon of #19 | as reproduced in the Modelica Buildings library 2.0.0 (below); at 283 K argon is within 0.5 % of the PN-EN 673 table values. **Not checked against the original** |
| **PN-EN ISO 10077-1**: Thermal performance of windows, doors and shutters — Calculation of thermal transmittance — Part 1: General | the formula Uw = (Ag·Ug + Af·Uf + lg·Ψg) / (Ag + Af) and the reference size 1.23 × 1.48 m; Annex D default Uf by frame material and depth; Table E.1 Ψg of aluminium and steel spacers | `Query.ThermalTransmittance(IOpeningConstruction, …)`; the Uf / Ψg per frame generation of #19 | the formula is implemented. Annex D (2006 edition: Figure D.2 softwood, clause D.2 PVC) as reproduced by Cornwall Glass; Table E.1 as reproduced by Pressglass (2006). From 2003 the PVC window uses ITB's modern frame and warm-edge values instead. **Not checked against the original** |
| **PN-EN 410**: Glass in building — Determination of luminous and solar characteristics of glazing | g and τv from the pane spectra | the glass materials of #19 (`TransparentMaterial`) | TABULA's g_gl,n stays declared on the window; the glass τv 0.90 and τe 0.83 are `DEFAULT` |
| **PN-EN 13241** / **PN-EN 12428**: Industrial, commercial, garage doors and gates — Product standard / Thermal transmittance — Requirements for the calculation | the U of a garage door | the `GarageDoor` constructions of #19 | no Polish source found: the default U-factors of the Washington State Energy Code (below) stand in, `DEFAULT` by period |

### Regulation stages before 1998-04-29 (#16 phase D)

The thermal limits in force before the first technical conditions with U(max) (Dz.U. 1997 nr 132 poz. 878) were set by norms, not acts. Since `ConstructionLibrary_PL` 1.2.0 (#20) they are five stages of `RegulatedHeatTransferCoefficientsManager`, from 1955-01-01; only a design date before then falls back to TypicalAsBuilt. Each stage's `RegulationAct.Description` names its sources, records every candidate in-force date and the reason for the one chosen: an explicit in-force date beats a period boundary, which beats the norm's designation year. kcal/(m²·h·°C) values are converted with 1.163 W/(m²K).

| Standard | Supplies | Used by | Now |
|---|---|---|---|
| **PN-53/B-02405; PN-57/B-02405** *(title to confirm)* | k_max from **1955-01-01** (candidates 1953, 1957, 1958-07-01, 1959): wall 1.45375 in zones I–III / 1.163 in IV–V, flat roof 0.87, attic ceiling 1.04, cellar ceiling 1.163 W/(m²K); no window or door limit | `RegulatedHeatTransferCoefficients_1957` (#20) | PN-53/57 as reproduced in Lis and Kaczmarzyk; the regional split from MCBE 2017 and PBS 2015 |
| **PN-64/B-03404** *(title to confirm)* | k_max from **1966-01-01** (candidates 1964, 1968-01-01): wall k = 1.0–1.25 kcal/(m²·h·°C) by zone = 1.163 (IV–V) / 1.45375 (I–III), otherwise as PN-57 | `RegulatedHeatTransferCoefficients_1964` (#20) | PN-64 as reproduced in Lis, Miros and Kaczmarzyk; 1968 from Podawca and Rutkowska |
| **PN-74/B-03404** *(title to confirm)* | k_max from **1976-01-01** (candidates 1974, 1976-07-01), zones dropped: wall 1.163, flat roof 0.70, attic ceiling 0.93, cellar ceiling 1.163 W/(m²K) | `RegulatedHeatTransferCoefficients_1974` (#20) | PN-74 as reproduced in Lis, Miros and Kaczmarzyk |
| **PN-82/B-02020**: *Ochrona cieplna budynków — Wymagania i obliczenia* | k_max from **1983-01-01**: wall 0.75, flat roof 0.45, attic ceiling 0.40, cellar ceiling 1.16, windows 2.6 / 2.0 (zones I–III / IV–V), door 2.6 W/(m²K) | `RegulatedHeatTransferCoefficients_1982` (#20) | PN-82 as reproduced in Lis, Miros and Kaczmarzyk |
| **PN-91/B-02020**: *Ochrona cieplna budynków — Wymagania i obliczenia* | k_max from **1992-01-01** until 1998-04-29: wall 0.55, flat roof 0.30, attic ceiling 0.30, cellar ceiling 0.60, windows 2.6 / 2.0, door 2.6 W/(m²K) | `RegulatedHeatTransferCoefficients_1991` (#20) | PN-91 as reproduced in Lis, Miros and Kaczmarzyk |

A floor on ground has no requirement in any of them. The zone mapping is an approximation: the norms split the wall limit between western/coastal and central/eastern Poland, mapped onto zones I–III and IV–V, so zone III (central Poland) takes the looser value.

### Climate (#16 phase E, #10)

| Standard | Supplies | Used by | Now |
|---|---|---|---|
| **PN-82/B-02403**: *Ogrzewnictwo — Temperatury obliczeniowe zewnętrzne* | the design outdoor temperatures, and the map of climate zones I–V | `Enums.ClimateZone` (the wall limits before 1976 and the window limits 1983–2013); the zone map of DiGi.GIS.Analytical `Query.ClimateZone` (#16 E, DiGi-Organization/DiGi.GIS.Analytical#7) | the map as reproduced in Strzeszewski and Wereszczyński (Purmo), digitised with an accuracy of 10 km ([Climate Zones](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Climate-Zones)); a point outside the map stays `ClimateZone.Undefined`, which falls back to the zone I–III set |
| **PN-EN 12831-1** and its **national annex**: Energy performance of buildings — Method for calculation of the design heat load — Part 1: Space heating load | the design heat load; the national annex gives the Polish design temperatures | `Energy.Query.DesignHeatLoad` (#21); `Regulation.Query.DesignOutdoorTemperature` and `AnnualMeanOutdoorTemperature` | the simplified method from secondary knowledge (f_g1 = 1.45, f_g2 = (θ_int − θ_m,e) / (θ_int − θ_e)); θ_e and θ_m,e per zone as reproduced in Strzeszewski and Wereszczyński (Purmo 2009), Table 2.1. **Not checked against the original** |

### Calculation (#10)

| Standard | Supplies | Used by | Now |
|---|---|---|---|
| **PN-EN ISO 52016-1**: Energy performance of buildings — Energy needs for heating and cooling, internal temperatures and sensible and latent heat loads — Part 1: Calculation procedures | the monthly quasi-steady method | `DiGi.Analytical.Building.Energy`, `Create.HeatDemandResult` (#21); chosen on #10 over the 2015 Polish methodology | ISO/TR 52016-2:2017, 5.2.4 (public preview, below) states that the monthly method is basically that of ISO 13790; its listed differences (intermittent heating, unconditioned adjacent zones, sunspaces, free-floating temperature, overheating) are outside a continuously heated single zone. The equations are therefore taken from ISO/FDIS 13790:2007 (below). See [Heat Demand](Heat-Demand). **Not checked against the original** |
| **PN-EN ISO 13790** (withdrawn; superseded by PN-EN ISO 52016-1): Energy performance of buildings — Calculation of energy use for space heating and cooling | the monthly method and the intermittent-heating correction, both named by the 2015 methodology | #21 (the monthly balance); the [Usage Profiles](Usage-Profiles) gaps (β, intermittent heating) | Eq. (44)–(48), (53)–(57), (63), (67) and Tables 9 and 11 as reproduced in ISO/FDIS 13790:2007, the approval draft (below); the ASHRAE β; continuous heating. **Not checked against the original** |
| **PN-EN ISO 13786**: Thermal performance of building components — Dynamic thermal characteristics — Calculation methods | the areal heat capacity κ of a building element (Annex A, simplified) | `Energy.Query.ArealHeatCapacity`, `InternalHeatCapacity` (#21) | from secondary knowledge: κ = Σ ρ·c·d from the face up to 0.10 m (ISO/FDIS 13790:2007, Table 11), half the element or the first insulating layer (λ ≤ 0.10 W/(mK), `DEFAULT`). **Not checked against the original** |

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
| A. Lis, *Budownictwo o zoptymalizowanym potencjale energetycznym* 1(13) 2014, Tabela 1 ([baztech](https://yadda.icm.edu.pl/baztech/element/bwmeta1.element.baztech-7e0a2104-5809-4d2a-ba5d-749971da2e8c/c/LIS_A..pdf)) | PN-53/57 to PN-91/B-02020: values and periods | `RegulatedHeatTransferCoefficientsManager` (#20) |
| A. Miros, *Wyzwania*, Prace ICiMB 19 (2014), Tabela 1 ([baztech](https://yadda.icm.edu.pl/baztech/element/bwmeta1.element.baztech-4420ca0f-04f0-42f4-9751-cdb8199cb0bc/c/Miros_Wyzwania_19_2014.pdf)) | the same, walls only, with explicit in-force dates (1966, 1976, 1983, 1992), which match Lis | #20 |
| M. Kaczmarzyk, *Czasopismo Inżynierii Lądowej, Środowiska i Architektury* XXXIV/64 (2017), Tabela 1 ([PDF](http://doi.prz.edu.pl/pl/pdf/biis/794)) | the full five-norm table, including doors and the ground floor (`b/w`) | #20 |
| T. Tatara et al., MCBE, *Ekspertyza* (2017), Tabl. 2 ([PDF](https://www.gov.pl/documents/33377/436740/EkspertyzaMCBE2017.pdf)) | the periods, and the regional wall split before 1976 | #20 |
| K. Podawca, ZNUV 57(6) 2017, Tabela 1 ([PDF](https://cejsh.icm.edu.pl/cejsh/element/bwmeta1.element.desklight-e753fdb3-f9ab-4ecf-a84a-cdcac1a453f4/c/06_PDFsam_Vistula-Zeszyty-naukowe-57_2017-male.pdf)); G. Rutkowska et al., SGGW ([PDF](http://iks.pn.sggw.pl/z42/art14.pdf)) | candidate in-force dates, among them PN-64 from 1968 | #20 (recorded, not chosen) |
| SPB, *Projektowanie cieplno-wilgotnościowe*, §2.3 ([PDF](https://www.hplush.com/fileadmin/PL/do_pobrania/publikacje/SPB/projektowanie-cieplnowilgotnosciowe-31.pdf)) | the kcal values of PN-64/PN-74 and PN-74 dropping the zones | #20 |
| ROCKWOOL PL, *Współczynnik przenikania ciepła U – według norm* ([page](https://www.rockwool.com/pl/inspiracje-baza-wiedzy/baza-wiedzy/efektywnosc-energetyczna/obliczanie-wspolczynnika-przenikania-ciepla/)); energooszczednydom.net ([page](https://energooszczednydom.net/izolacyjnosc-cieplna-przegrod-budowlanych/)) | corroboration and conflicting readings (designation years; pre-1983 window limits), recorded in the stage descriptions | #20 (recorded, not adopted) |
| Tabl. ZA.1, *Zestawienie parametrów fizycznych materiałów / wyrobów budowlanych wg PN-EN 12524, PN-EN ISO 6946 i PN-91/B-02020*, Ochrona cieplna – zadania na ćwiczenia, Studia podyplomowe OiCEB ([zanotowane.pl](https://zanotowane.pl/16/1384/), read 2026-11-04) | PN-EN 12524 and PN-91/B-02020: design λ (medium-moist), ρ and dry c; no μ | the material catalogue of `Create.ConstructionLibrary_PL` (#18): [Construction Library](Construction-Library#materials) |
| izosystems.pl, *Wartości współczynnika lambda* ([page](https://izosystems.pl/content/16-wspolczynniki-lambda)); muratordom.pl, *Współczynnik lambda* ([page](https://muratordom.pl/budowa/dom-energooszczedny/wspolczynnik-lambda-co-to-jest-i-dlaczego-jest-wazny-dla-osob-budujacych-dom-aa-irgE-orp4-BDYB.html)) | corroboration (0.77) and a conflicting value (0.70) for solid brick masonry | #18 (recorded, 0.77 adopted) |
| K. Firkowicz-Pogorzelska, J. A. Pogorzelski, *Izolacyjność cieplna ścian z betonu komórkowego*, Prace ITB 2(118) 2001 ([baztech](https://yadda.icm.edu.pl/baztech/element/bwmeta1.element.baztech-article-BTB2-0008-0033/c/Firkowicz-Pogorzelska.pdf)) | **not** a requirements history (read for #20): λ of aerated concrete, anchor χ and wall U | the aerated-concrete assemblies of #16 B |
| kb.pl (2023) and muratorplus, BN-85 window tables | BN-85/7153-02 | `Create.OpeningSizeLibrary_PL` |
| Pressglass, Ψ of spacers ([pressglass.com](https://www.pressglass.com/pl/?p=63348)), citing ift WA-17/1 and EN ISO 10077 | warm-edge Ψ by spacer product | not used: the library takes Table E.1 from the 2006 article below |
| ift Rosenheim, test report 11-003309-PR01 "Guardian ClimaGuard Premium", 2011-12-07, for Effect Glass ([Świat Szkła library](https://glass.effector.pl/library/2023/03/29/150348834745.pdf), read 2026-11-16) | PN-EN 673 and PN-EN 12898: corrected emissivity 0.837 (εn 0.89), hi = 8, he = 23 W/(m²K), coating ε 0.03, and Ug of 4/12/4 units with air and 90 % argon | the glass materials and the Ug check of #19 |
| Modelica Buildings library 2.0.0, `Buildings.HeatTransfer.Data.Gases` (LBNL, [page](https://simulationresearch.lbl.gov/modelica/releases/v2.0.0/help/Buildings_HeatTransfer_Data_Gases.html), read 2026-11-16) | ISO 15099:2003: a and b of λ, μ and cp, and M, of air and argon | the air and argon of #19 |
| Pressglass, *Szklane fiszki cz. 1*, p. 5 ([PDF](https://www.pressglass.com/wp-content/uploads/2021/11/Szklane_fiszki.pdf), 2021, read 2026-11-16) | historical Ug ranges: single glazing 5.6–5.8, first units 3.2–2.8, low-e units 1.4–1.6, current units 1.0–1.1 | the Ug ranges of #19 |
| Pressglass, *Uw a współczynnik Ψ*, 2006-08-14, Tabela 1 ([PDF](https://www.pressglass.com/wp-content/uploads/2016/10/Uw_a_wspolczynnik_psi.pdf), read 2026-11-16) | PN-EN ISO 10077-1 Table E.1: Ψ 0.04 (uncoated) / 0.06 (low-e) for timber and plastic frames | the Ψg of #19 |
| Cornwall Glass, *Determination of whole window U-value using tabulated values in BS EN ISO 10077-1:2006* ([PDF](https://cornwallglass.co.uk/wp-content/uploads/2017/03/Determination-of-whole-window-U-value-using-tables-in-BS-EN-ISO-10077-1-2006.pdf), read 2026-11-16) | Annex D: Figure D.2 (Uf of softwood and hardwood frames by thickness), Figure D.3 (frame thickness of coupled sashes), clause D.2 (PVC 2.2 / 2.0 W/(m²K)) | the Uf of #19 |
| K. Kasperkiewicz, R. Geryło (ITB), *Przegrody przezroczyste*, Budujemy Dom 6/2007, pp. 50–51 ([PDF](https://budujemydom.pl/files/kli/050_51_bd6_07.pdf), read 2026-11-16) | Uf of current frames (timber 1.3–1.9, PVC 1.4–2.1 W/(m²K)) and warm-edge Ψ 0.040–0.045 W/(mK): not norm values | the 2003+ PVC window of #19 |
| Pilkington Polska, leaflet *TGI-Spacer* ([PDF](https://www.pilkington.com/~/media/Pilkington/Site%20Content/Poland/Trade/Downloads/ulotka%20o%20ramkach%20TGI%20Spacer.pdf), read 2026-11-16) | Ψ per ift WA-17/1: aluminium spacer 0.081 (timber) / 0.077 (PVC), TGI spacer 0.04 | #19: the warm-edge Ψg of the 2003+ PVC window; 0.077 recorded as conflicting with Table E.1 |
| Washington State Energy Code (2021 IECC adoption), WAC 51-11C-610714, Table A107.1(4) *Default U-factors for steel garage and hangar doors* ([PDF](https://lawfilesext.leg.wa.gov/Law/WACArchive/2024/pdf/WAC%20%2051%20-%2011C%20CHAPTER/WAC%20%2051%20-%2011C-610714.pdf), certified 2023-02-20, read 2026-11-16) | a garage door U: uninsulated 1.15, sectional 1-3/8 in EPS thermally broken 0.31 Btu/(h·ft²·°F) | the `GarageDoor` of #19 (6.53 and 1.76 W/(m²K)) |
| M. Strzeszewski, P. Wereszczyński, *Norma PN-EN 12831. Nowa metoda obliczania projektowego obciążenia cieplnego. Poradnik*, version 1.10, Purmo, Warsaw 2009, Fig. 2.1 ([PDF](https://www.purmo.com/docs/Poradnik-Purmo-nowa-metoda-obliczania_12831_01_2012.pdf), read 2026-11-17); M. Strzeszewski, Warsaw University of Technology, 2008 ([PDF](https://strzeszewski.is.pw.edu.pl/articles/warszawa2008_pormet.pdf)), stating that the zone division is unchanged | PN-82/B-02403 (and the national annex of PN-EN 12831:2006): the map of climate zones I–V, digitised from the vector figure | `Query.EmbeddedClimateZoneMap_PL` and `Query.ClimateZone` in DiGi.GIS.Analytical (DiGi-Organization/DiGi.GIS.Analytical#7): [Climate Zones](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Climate-Zones) |
| ISO/FDIS 13790:2007(E), approval draft of 2007-05-29, ISO TC 163/SC 2 ([PDF](https://www.sysecol2.ethz.ch/OptiControl/LiteratureOC/ISO_07_FDIS_13790_ApprovalDraft.pdf), ETH Zürich OptiControl literature, read 2026-11-18) | PN-EN ISO 13790 and, through ISO/TR 52016-2:2017 5.2.4, the monthly method of PN-EN ISO 52016-1: Eq. (44)–(48), (53)–(57), (63), (67); Table 9 (a_H,0 = 1.0, τ_H,0 = 15 h), Table 11 (0.10 m), 11.4.6 (h_r = 5ε, Δθ_er = 11 K, F_r 1 / 0.5), Eq. (48) (F_w = 0.90) | `DiGi.Analytical.Building.Energy` (#21): `Constants.Source`, `Constants.Default` |
| ISO/TR 52016-2:2017, first edition, preview pages ([sis.se](https://www.sis.se/api/document/preview/921999/), read 2026-11-18), 5.2.4 | the statement that the monthly method of ISO 52016-1 is basically the monthly method of ISO 13790, with the listed differences | #21: the choice of ISO/FDIS 13790:2007 as the reproduction of the monthly method |
| B. Anderson, L. Kosmina, *Conventions for U-value calculations*, BRE BR 443, 2019 edition, chapter 9 ([PDF](https://www.cibse.org/media/wzrjrf3l/conventions-for-u-value-calculations.pdf), read 2026-11-18) | PN-EN ISO 13370 conventions: λ_ground 1.5 / 2.0 / 3.5 W/(mK) for clay / sand / rock, R_f excluding R_si, walls to heated neighbours left out of the perimeter | `Energy.Query.GroundThermalTransmittance`, `ExposedPerimeter` (#21) |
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
