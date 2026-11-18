# Heat Demand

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

`Constants.Default.HeatDemandMethodVersion` (1) keys stored results.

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
| V | The volume of the external shell by the divergence theorem. Where the shell is open (one GIS model in six), the footprint area times the height, recorded in `Sources`. | #21 |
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
- The EnergyPlus cross-check on 10 or more buildings is DiGi-Organization/DiGi.EnergyPlus#1.
