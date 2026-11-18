A comprehensive suite of C# engineering analysis libraries. It includes specialized modules for building thermal performance modeling (DiGi.Analytical.Building), HVAC systems calculation (DiGi.Analytical.Building.HVAC), solar radiation analysis (DiGi.Analytical.Building.Solar), and urban microclimate/environmental simulations (DiGi.Analytical.Urban).

* **Target Framework:** `netstandard2.0`

## 📖 Guides
* [Building Model Updaters](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Building-Model-Updaters) — how analytical geometry is written back into a `BuildingModel`: the updater pipeline, the identity and space assignment rules, and the known limitations.
* [Usage Profiles](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Usage-Profiles) — standard-use heating set-points, internal gains, ventilation, infiltration and hot water by usage type: the sources of every value (Dz.U. 2015 poz. 376, WT § 134, ASHRAE 90.1), how each is filled, and what is still missing to align with the Polish standards.
* [Opening Sizes](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Opening-Sizes) — default window and door sizes and glazing layouts per building type, construction period and large-panel system: the sources of every value (BN-85/7153-02, ITB, Warsaw tenement rules), the checks they pass, the frame fraction against TABULA, and what is still missing.
* [Construction Library](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Construction-Library): the Polish construction library.
  - Typical-as-built sets from TABULA and regulation sets from the technical conditions.
  - The typology data on each set: F_f, ΔU_tb, the floor boundary and cellar resistance, b_tr and F_w.
  - Since 1.1.0, floor U-values exclude the cellar resistance.
  - The TABULA data points checked.
* [Heat Demand](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Heat-Demand) — the monthly heat demand of `DiGi.Analytical.Building.Energy` (PN-EN ISO 52016-1 monthly method, as reproduced in ISO/FDIS 13790:2007): every term with its source, the defaults, the decisions of #10 and the gaps.
* [Required Standards](https://github.com/DiGi-Organization/DiGi.Analytical/wiki/Required-Standards): every norm the Polish heat-demand chain needs, sorted into three lists:
  - missing (not readable online): what each supplies, where the code uses it, what stands in for it now, and how to obtain it;
  - available primary sources;
  - the secondary sources in use until the missing norms are checked.

### 🔗 Dependencies
*   [DiGi.Core](https://github.com/DiGi-Organization/DiGi.Core/wiki)
*   [DiGi.Geometry](https://github.com/DiGi-Organization/DiGi.Geometry/wiki)
*   [DiGi.Solar](https://github.com/DiGi-Organization/DiGi.Solar/wiki)

---

## 🌐 DiGi Ecosystem
* **Foundational:** [DiGi.Core](https://github.com/DiGi-Organization/DiGi.Core/wiki) | [DiGi.Math](https://github.com/DiGi-Organization/DiGi.Math/wiki) | [DiGi.Unit](https://github.com/DiGi-Organization/DiGi.Unit/wiki) | [DiGi.Log](https://github.com/DiGi-Organization/DiGi.Log/wiki)
* **Geometry & Graphics:** [DiGi.Geometry](https://github.com/DiGi-Organization/DiGi.Geometry/wiki) | [DiGi.GLTF](https://github.com/DiGi-Organization/DiGi.GLTF/wiki) | [DiGi.Rhino](https://github.com/DiGi-Organization/DiGi.Rhino/wiki)
* **GIS & Data:** [DiGi.GIS](https://github.com/DiGi-Organization/DiGi.GIS/wiki) | [DiGi.OSM](https://github.com/DiGi-Organization/DiGi.OSM/wiki) | [DiGi.BDOT10k](https://github.com/DiGi-Organization/DiGi.BDOT10k/wiki)
* **Simulation:** [DiGi.Analytical](https://github.com/DiGi-Organization/DiGi.Analytical/wiki) | [DiGi.Solar](https://github.com/DiGi-Organization/DiGi.Solar/wiki) | [DiGi.Tas](https://github.com/DiGi-Organization/DiGi.Tas/wiki)

*Part of the DiGi software suite for BIM and CAD integrations.*

