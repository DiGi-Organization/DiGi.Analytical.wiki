# Heat Demand

> **End-to-end map:** [Heat Demand Calculation](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Heat-Demand-Calculation) traces every heat-demand value through each step to its code, data source, assumptions and provenance, and defines the identity of a result (method, method version, input variant).

`DiGi.Analytical.Building.Energy` calculates the monthly and annual energy need for space heating and the design heat load of a `BuildingModel` (DiGi-Organization/DiGi.Analytical#21). It is the engine of the Monthly Heat Demand feature: [DiGi.Analytical#10](https://github.com/DiGi-Organization/DiGi.Analytical/issues/10) tracks it across repositories.

The engine needs a model that is already assembled: constructions, openings and internal conditions all assigned. DiGi.GIS.Analytical assembles one from GIS data (DiGi-Organization/DiGi.GIS.Analytical#14).

```csharp
HeatDemandResult? result = buildingModel.HeatDemandResult(monthlyClimate, typologyData, heatDemandOptions);
```

- `MonthlyClimate`: the 12 monthly mean external temperatures, the design and mean annual temperatures of the climate zone, and the monthly irradiation of each external surface (keyed by component identifier, "D" format).
- `TypologyData`: TABULA data of the TypicalAsBuilt set of the year built. It is always this set, even when the constructions come from a Regulation set.
- `HeatDemandOptions`: every default, listed below.

The result holds:
- every coefficient;
- the monthly series;
- the design heat load;
- the provenance: a source per value, the components excluded for an unknown U, the openings that used the frame-fraction fallback, and the surfaces without irradiation.

A result is identified by its **method** and **method version**: `HeatDemandResult.HeatDemandMethod` and `HeatDemandResult.MethodVersion`. See [Methods](#methods).

## Methods

Every `HeatDemandResult` names the method that calculated it (`DiGi.Analytical.Building.Energy.Enums.HeatDemandMethod`, [DiGi.Analytical#23](https://github.com/DiGi-Organization/DiGi.Analytical/issues/23)). It also carries the revision of that method (`MethodVersion`). Results of different methods are stored side by side and compared, never mixed. This is the Heat Demand Method Identity feature, tracked in [DiGi.GIS.Analytical#19](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/issues/19).

| Member | Integer | Engine | Equations | Current version |
|---|---|---|---|---|
| `Undefined` | 0 | Not known. Never stored. | - | - |
| `Monthly` | 1 | `DiGi.Analytical.Building.Energy.Create.HeatDemandResult`: one continuously heated zone, a monthly quasi-steady balance | PN-EN ISO 52016-1 monthly method as reproduced in ISO/FDIS 13790:2007 (`Constants.Source.Method`). See [Source of the method](#source-of-the-method). | `Constants.Default.HeatDemandMethodVersion` = 1 |

- **The method is not the version.** `MethodVersion` counts revisions *within* one method. Bump `Constants.Default.HeatDemandMethodVersion` when the monthly method, a default or an input rule changes. A new engine (the hourly method of PN-EN ISO 52016-1, EnergyPlus, a calibrated method) is a new member with its own version constant, starting at 1.
- **Integers never change.** Results are stored and sent with the integer, because member names may be renamed.
- **A result serialized before the method was recorded** has no `HeatDemandMethod` member. It reads as `Monthly`, the only method there was.
- **`HeatDemandResult.Method`** is the source of the method as text (`Constants.Source.Method`). The identity is `HeatDemandMethod`.

| Method version | Monthly: what changed |
|---|---|
| 1 | First version ([#21](https://github.com/DiGi-Organization/DiGi.Analytical/issues/21), decisions of [#10](https://github.com/DiGi-Organization/DiGi.Analytical/issues/10)). |

A result is calculated on a model whose inputs were assembled in some way. For GIS buildings that is the input variant (`DiGi.GIS.Analytical.Energy.Enums.HeatDemandInputVariant`, owned by DiGi.GIS.Analytical). Comparing two methods on the same inputs means fixing the input variant.

## Source of the method

None of the norms is in hand ([Required Standards](Required-Standards)). Every equation and default is tagged with the public reproduction it comes from, and counts as **not checked against the original**.

- **PN-EN ISO 52016-1, monthly method.** The public preview of ISO/TR 52016-2:2017 states in 5.2.4 that this method is basically the monthly method of ISO 13790. The differences it lists are intermittent heating and cooling, unconditioned adjacent zones, sunspaces, the free-floating internal temperature, and overheating. None of them applies to a continuously heated single zone.
- **The equations** are therefore those of ISO 13790, as reproduced in its approval draft **ISO/FDIS 13790:2007**, a public copy in ETH Zürich's OptiControl literature.
- **Ground:** PN-EN ISO 13370, from secondary knowledge, with the conventions of BRE BR 443 (2019), chapter 9.
- **Design heat load:** PN-EN 12831-1 simplified, from secondary knowledge. The zone temperatures are as reproduced in Strzeszewski and Wereszczyński (Purmo 2009), Table 2.1.

## Method

One zone per building, continuously heated at the thermostat lower limit of the usage profile. The balance is per month m (all 12; the heating season is the months with a positive need). t_m is the hours of a non-leap month.

| Symbol | Definition | Source |
|---|---|---|
| H_D | Σ U·A of the external walls (net of their openings), roofs, windows, doors and floors over outside air. The opaque U follows PN-EN ISO 6946 from the model (a declared U wins): walls with a horizontal heat flow, roofs upward, exposed floors downward. Windows and doors take the **declared Uw over the whole outline**; Uw is computed from the pane layout only when none is declared. | 6946 (implemented, not checked); decision on #10 |
| Party walls | Adiabatic: walls marked `ComponentParameter.PartyWall` are left out. | DiGi.GIS.Analytical#4 |
| Unknown U | The component or opening is excluded and listed in `ExcludedComponents`, never counted as 0. | #21 |
| H_tb | ΔU_tb·ΣA over every heat-loss element. | TABULA `TypologyData.ThermalBridgingSurcharge` |
| H_g | Slab on ground (Soil). B′ = A / (0.5·P), with P the footprint perimeter less the base of the party walls at the lowest level. d_t = w + λ_g·(R_si + R_f + R_se), with R_f from the floor's **layers** (1/U − R_si, `groundContact: true`), never the declared U. U = 2λ_g / (πB′ + d_t)·ln(πB′/d_t + 1) when d_t < B′, else λ_g / (0.457B′ + d_t). Steady state, applied with the monthly θ_e. | 13370; BR 443 |
| H_U | Floor over a cellar: b·A / (1/U_f + R_add), U_f from the floor's layers, so the cellar is counted once. | TABULA `AdditionalFloorResistance`, `FloorTemperatureReductionFactor` |
| H_ve | ρ_a·c_a·(q_ve + n_inf·V / 3600), ρ_a·c_a = 1200 J/(m³K). q_ve = `OutsideAirPerArea`·A_ref; n_inf from the usage profile's infiltration. | Dz.U. 2015 poz. 376, Eq. (57); [Usage Profiles](Usage-Profiles) |
| V | The volume of the external shell by the divergence theorem, summed about the **centre of the shell's bounding box**: a reference point outside the shell turns the residual of a slightly open one into a lever-arm error, which is what made sample 53477_2 read 215 017 m³ off a floor plane sitting at the map origin ([DiGi.Analytical#22](https://github.com/DiGi-Organization/DiGi.Analytical/issues/22)). A shell is rejected when \|Σ A·n\| exceeds 1 % of its area, and now also when that residual could move the result by more than 1 % of it (\|Σ A·n\| times half the bounding-box diagonal, over 3). Where the shell is open (one GIS model in six), the footprint area times the height, recorded in `Sources`. | #21, #22 |
| A_ref | The gross floor area of every space (its floors at its lowest level), matching `building_data.TotalArea`. | decision on #10 |
| Q_tr, Q_ve | (H_D + H_tb + H_g + H_U)·Δθ·t_m and H_ve·Δθ·t_m, with Δθ = θ_int − θ_e,m. | 13790 |
| Q_int | q_int·A_ref·t_m, q_int the floor-area weighted mean of the total internal gain profiles. | [Usage Profiles](Usage-Profiles) |
| Q_sol | Glazing: Σ F_w·g_gl,n·A_g·I_m, A_g the pane faces; a construction without panes uses (1 − F_f)·A_w and is counted. Opaque: Σ α·R_se·U·A·I_m. I_m is the monthly irradiation of the host surface; a surface missing from the climate gains 0 and is counted. | 13790 Eq. (45), (46), (48) |
| Q_sky | Σ F_r·R_se·U·A·h_r·Δθ_er·t_m over walls, roofs and their openings, **subtracted from the gains** (Eq. (44)), not added to the losses. | 13790 11.3.5, 11.4.6 |
| C_m | Σ κ·A. Each face of an element in contact with the zone counts: one face of an envelope or party element, both faces of an element between two spaces. κ = Σ ρ·c·d from the face up to 0.10 m, half the element, or the first insulating layer. | 13790 Eq. (67), Table 11; 13786 Annex A |
| τ, a | τ = C_m / 3600 / (H_tr + H_ve); a = a_H,0 + τ / τ_H,0. | 13790 Eq. (57), (63) |
| γ, η | γ = Q_gn / Q_ht; η = (1 − γ^a)/(1 − γ^(a+1)); a/(a+1) at γ = 1; 1/γ for γ < 0. η = 1 in a month whose gains are not positive. | 13790 Eq. (53)–(56) |
| Q_H,nd,m | max(0, Q_ht − η·Q_gn). | 13790 |
| Φ_HL | (H_D + H_tb + H_U + f_g1·f_g2·H_g + H_ve)·(θ_int − θ_e), with f_g1 = 1.45 and f_g2 = (θ_int − θ_m,e)/(θ_int − θ_e). θ_e is −16 … −24 °C and θ_m,e is 7.7 … 5.5 °C for zones I–V (`Regulation.Query.DesignOutdoorTemperature`, `AnnualMeanOutdoorTemperature`). | 12831-1 simplified; Purmo 2009, Table 2.1 |

**Classification.** Components are classified by `Regulation.Query.ConstructionRoles`, the rules DiGi.GIS.Analytical's envelope assignment uses. The engine adds two rules for floors carried by the external shell that the roles call intermediate:
- such a floor within 0.1 m of the lowest level is treated as a floor on the ground;
- one above that level is a floor over outside air.

A roof the shell does not carry gets no role and is not a heat-loss element.

## Defaults (`HeatDemandOptions`, `Constants.Default`)

| Value | Default | Source |
|---|---|---|
| a_H,0, τ_H,0 | 1.0, 15 h | ISO/FDIS 13790:2007, Table 9 (monthly method) |
| λ_g | 2.0 W/(mK) | 13370 default; BR 443 (sand/gravel) |
| w (no external wall layers) | 0.30 m | `DEFAULT` |
| α (opaque) | 0.6 | `DEFAULT`: the source leaves it to national values |
| ε (so h_r = 5ε = 4.5 W/(m²K)) | 0.9 | h_r = 5ε per 11.4.6; ε `DEFAULT` |
| Δθ_er | 11 K | 11.4.6, intermediate zones |
| F_r wall / roof | 0.5 / 1.0 | 11.4.6 |
| F_w (fallback) | 0.90 | Eq. (48); TABULA |
| ΔU_tb (fallback) | 0.10 W/(m²K) | `DEFAULT`, the middle of TABULA's 0.05–0.15 |
| F_f (fallback) | 0.30 | 11.4.5 note; TABULA |
| Maximum κ thickness | 0.10 m | Table 11 |
| Insulating layer | λ ≤ 0.10 W/(mK) | `DEFAULT` |
| Opaque solar gains, sky radiation | included | 11.3.4 and 11.4.6 allow a national choice to drop them |

## Decisions (#10, 2026-11-17)

- **Method:** the PN-EN ISO 52016-1 monthly method, not the 2015 Polish methodology.
- **Thermal bridges:** TABULA's ΔU_tb surcharge. Junction Ψ values (PN-EN ISO 14683) are a follow-up.
- **Windows:** the declared TABULA Uw over the whole outline. A Uw from each opening's pane layout is a later option; it differs by −5 % to +19 % at the reference size.
- **Ground:** steady-state 13370. The periodic terms are out of scope.
- **Zoning and heating:** one zone, continuous heating.
- **Reference area:** the gross floor area.
- **Typology data:** always from the TypicalAsBuilt set of the year built.
- **Design temperatures:** the PN-82/B-02403 zone values.

## EnergyPlus cross-check (DiGi.EnergyPlus#1, 2026-11-19)

The same prepared building models were calculated by this monthly method and by **EnergyPlus 26.2.0-4bd7a1f26f**. The models come from DiGi.GIS.Analytical `Create.HeatDemandPreparationResult`; DiGi.EnergyPlus writes the IDF, runs it and reads the result back. The comparison isolates what the monthly method approximates: the dynamics, the solar gains and the gain utilisation. Every steady-state input on the EnergyPlus side is therefore DiGi's own.

**How the IDF matches the calculation:**
- **Zone:** one zone per building, with the calculation's volume and reference floor area.
- **Opaque elements:** layered constructions, outermost layer first, keeping their mass, matched to DiGi's U (a declared U wins).
- **Windows and doors:**
  - windows use `SimpleGlazingSystem` with U = the declared Uw and SHGC = g·A_g / A_w;
  - F_w is not applied, because EnergyPlus models the incidence angle itself;
  - doors are massless with the declared U.
- **Ground and cellar:** U = H_g / A (or H_U / A), facing the monthly mean external temperature.
- **Loads:** the constant internal gain, H_ve as one flow at standard air density, and a 20 °C set-point heated by ideal loads.
- **Shading:** a shaded building gets the neighbours within the solar radius (100 m) as shading surfaces; an unshaded one gets none, as in the calculation.
- **Thermal bridges:** H_tb is carried by one hidden surface whose outside face follows the hourly outdoor dry-bulb temperature. Both sides use the same H_tb, so DiGi's figures are unchanged.

**Samples:** twelve buildings, three from each of the four study counties, captured once through `api.digiproject.uk`; after the volume fix of [DiGi.Analytical#22](https://github.com/DiGi-Organization/DiGi.Analytical/issues/22) the nested result of eleven of them was regenerated from the fixed engine in place, the provenance around it untouched.
- **Construction periods are assigned:** each sample gets a year from a different TABULA period (1935–2012). The data's year built is 2008 for most of the stock (see Findings).
- **Weather is IMGW only:** IWEC station 55 may not be redistributed, so it is replaced by IMGW Warszawa-Okęcie (56), from the same WMO station. A stored solar result is rebuilt for that weather from its stored shading factors. Płońsk uses Płock (36).
- **Occupancy:** the API serves occupancy only as a county summary, so the usage profile falls back to the building's function.
- **Where to find them:** the samples and both weather files are in `DiGi.Test/files/EnergyPlus_Samples.zip`. The comparison is the `[LongFact]` `EnergyPlus_Comparison` (about 10 minutes); it recomputes every DiGi result and asserts it equals the captured one.

| Sample | Type | Year (assigned) | Solar | A_ref [m²] | H_D DiGi / E+ [W/K] | Q_H,nd DiGi [kWh/(m²·a)] | Q_H,nd E+ | E+ vs DiGi |
|---|---|---|---|---|---|---|---|---|
| 46769_1 | SingleFamily | 2012 | unshaded | 82.2 | 97.6 / 97.9 | 215.2 | 191.3 | −11.1 % |
| 46769_2 | Undefined | 1935 | unshaded | 47.9 | 221.5 / 226.5 | 624.0 | 465.6 | −25.4 % |
| 46769_3 | MultiFamily | 1960 | unshaded | 153.3 | 360.7 / 370.1 | 389.8 | 316.8 | −18.7 % |
| 49654_1 | Undefined | 1975 | unshaded | 77.6 | 294.2 / 301.1 | 346.2 | 260.1 | −24.9 % |
| 49654_2 | SingleFamily | 1990 | unshaded | 84.7 | 282.4 / 289.3 | 471.7 | 362.2 | −23.2 % |
| 49654_3 | Terraced | 1998 | unshaded | 110.5 | 82.9 / 83.3 | 171.7 | 151.0 | −12.0 % |
| 53477_1 | SingleFamily | 1990 | shaded, 12 neighbours | 81.9 | 236.5 / 242.3 | 415.7 | 317.3 | −23.7 % |
| 53477_2 | Terraced | 1998 | shaded, 35 neighbours | 112.3 | 85.0 / 85.3 | 139.4 | 121.4 | −12.9 % |
| 53477_3 | Undefined | 2005 | shaded, 12 neighbours | 1 469.8 | 770.0 / 760.4 | 96.1 | 87.0 | −9.5 % |
| 55417_1 | SingleFamily | 1935 | shaded, 46 neighbours | 245.9 | 805.1 / 823.1 | 457.5 | 346.0 | −24.4 % |
| 55417_2 | Terraced | 1960 | shaded, 33 neighbours | 87.7 | 494.6 / 508.7 | 763.3 | 578.9 | −24.2 % |
| 55417_3 | Undefined | 1975 | shaded, 3 neighbours | 641.3 | 1 289.1 / 1 312.7 | 229.4 | 183.0 | −20.2 % |

**Findings:**
- **EnergyPlus needs less heat than the monthly method:** median −21.7 % over all twelve samples, range −25.4 % to −9.5 %.
  - The gap depends on the construction period: −9.5 % to −12.9 % for 1998–2012, and −18.7 % to −25.4 % for 1935–1990.
  - The monthly results are larger in every heating month, and relatively most so in the shoulder months.
  - Candidates to examine:
    - the gain utilisation parameters (a_H,0 = 1, τ_H,0 = 15 h);
    - the sky-radiation term;
    - the steady-state monthly treatment of envelopes with a high heat loss.
- **The envelope agrees:** H_D agrees within 5 % on every sample (asserted), so the export reproduces the envelope.
  - Opaque U differs by at most 0.05 W/(m²·K), because EnergyPlus uses its own surface film coefficients rather than the PN-EN ISO 6946 R_si and R_se.
  - Door U differs by up to 0.6 W/(m²·K), for the same reason; glazing U matches the declared Uw.
- **53477_2 was an engine defect, fixed (DiGi-Organization/DiGi.Analytical#22).** Its captured model gave the shell a heated volume of 215 017 m³ (V / A_ref 1 914 m) although its bounding box holds 591.7 m³: the divergence sum took its reference point from the plane origin of the floor, which a footprint extruded by `Create.Plane(z)` keeps at the map origin about 800 km away, and the shell's 0.9 % residual was levered out over that distance into H_ve = 14 376 W/K. Summed about the centre of the shell's bounding box instead, the residual is bounded (|Σ A·n| · half the diagonal / 3 ≤ 1 % of V), and this shell falls outside that bound: the sample now takes the recorded footprint-times-height fallback of 337 m³ (V / A_ref 3.0 m). Its result, and the ten others the reference point moved, were regenerated from the fixed engine, so the sample now deviates like a normal one (−12.9 %) and is part of the figures above.
- **Year built:** 124 of the 170 candidate buildings have year built 2008 and none is earlier. This looks like the first orthophoto year, which would put most of the stock into the newest TABULA period. It matters for the production run (DiGi-Organization/DiGi.GIS.PostgreSQL#144).

## Gaps

- None of the norms has been checked against its original.
- Sky radiation follows the source (subtracted from the gains), not the #10 table, which put it into the losses.
- Not modelled:
  - intermittent heating;
  - unheated attics and staircases as separate zones;
  - the periodic ground terms;
  - junction thermal bridges;
  - shading by movable devices (only the shading already in the solar irradiation).
- The defaults marked `DEFAULT` (α, ε, w, ΔU_tb fallback, insulating layer) are to be calibrated.
- The EnergyPlus cross-check (above) finds the monthly results 10 % to 25 % above EnergyPlus; the cause is not yet attributed.
