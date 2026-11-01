# Opening Sizes

Default window and door sizes, with their glazing layouts, for Polish residential buildings by building type, construction period and large-panel system, and where each value comes from (DiGi-Organization/DiGi.GIS.Analytical#6). The opening generator of DiGi-Organization/DiGi.GIS.Analytical#2 places these sizes.

They matter for the heat demand (DiGi-Organization/DiGi.Analytical#10):
- **Now:** they set the glazed area that receives solar gains.
- **Once DiGi-Organization/DiGi.Analytical#16 declares Ug, Uf and Ψg:** they also set the window U-value, which follows the frame-to-glazing geometry.

## Data model (`DiGi.Analytical.Building.Regulation`)

| Type | Holds |
|---|---|
| `OpeningSize` | the opening kind, the room use, and:<ul><li>`Width` × `Height` of the **frame outline**, which becomes the construction's outline with (0, 0) at the lower left;</li><li>`SillHeight` (null for doors and balcony doors);</li><li>the glazing layout: `Glazed`, `Columns` (sashes or leaves), a uniform `FrameWidth`, `DividerWidth` and an optional `TopLightHeight`;</li><li>`Source`.</li></ul> |
| `OpeningSizeSet` | `BuildingType`, `StartDate`–`EndDate`, `System` and `DefaultSystem`, the gross `StoreyHeight`, the `FacadeModule`, the sizes, the `WindowlessRoomUses` (a documented "none", for example the internal bathrooms of panel blocks) and `Source` |
| `OpeningSizeLibrary` | the sets, and `GetOpeningSizeSet(date built, BuildingType, system = null)` |

`OpeningKind` has these values:
- Window, StaircaseWindow, BalconyDoor, RoofWindow;
- EntranceDoor, StaircaseEntranceDoor, DoorToUnheatedSpace, GarageDoor.

`Query.OpeningConstructionRole` maps each kind to the `ConstructionRole` of the construction library; a staircase window takes the window construction.

`OpeningSizeSet.GetOpeningSize(kind, roomUse)` falls back in this order: the size for that room use, then the size for `RoomUse.Other`, then the first size of that kind. A windowless room use returns null.

### Usage

```csharp
OpeningSizeLibrary library = Create.OpeningSizeLibrary_PL();
OpeningSizeSet? set = library.GetOpeningSizeSet(new DateTimeOffset(1975, 1, 1, 0, 0, 0, TimeSpan.Zero), BuildingType.ApartmentBlock); // W-70
OpeningSize? window = set?.GetOpeningSize(OpeningKind.Window, RoomUse.LivingRoom);                                                       // 1.765 x 1.435
WindowConstruction? construction = window.WindowConstruction();                                                                           // "Window 1765x1435", panes as holes
```

`Create.WindowConstruction(OpeningSize)` and `Create.DoorConstruction(OpeningSize)` build the outline with `Query.Panes` as holes, through `DiGi.Analytical.Building.Create.WindowConstruction(name, outline, panes)`. They carry **geometry only**; the caller (#2) copies U, g and τv from the building's construction set. From a GIS building, `DiGi.GIS.Analytical.Query.BuildingType(building2D, partyWalls)` gives the key.

### Pane layout

Inside a uniform frame, the sashes sit side by side with a divider between each pair. A top light, when there is one, spans the full inner width above a transom of the divider width.

Panes never touch, which the window factory requires. A uniform frame and divider width converts exactly to EnergyPlus `WindowProperty:FrameAndDivider`.

## Keys

- **Date ranges.** They are the TABULA construction periods, keyed by the year built (no design lag), with "until 1945" **split at 1918**:

  | From | To |
  |---|---|
  | – | 1917 |
  | 1918 | 1945 |
  | 1946 | 1966 |
  | 1967 | 1985 |
  | 1986 | 1992 |
  | 1993 | 2002 |
  | 2003 | 2008 |
  | 2009 | – |

  Pass 1 January of the year built.
- **Building types.** SingleFamily, Terraced, MultiFamily, ApartmentBlock.
  - Terraced takes the single-family sizes.
  - ApartmentBlock takes the multi-family sizes outside 1967–1985; TABULA has no apartment block before 1967.
- **Large-panel systems (apartment blocks 1967–1985).** One set per system: W-70 (**default**), Wk-70, Szczecin, OWT-67, OWT-75, WUF-T.
  - Nothing in BDOT10k says which system a block uses, so a lookup without a system returns W-70.
  - A named system returns its own set, or null when there is none.

## Sources

Each `Source` is a list of `Quantity: TAG detail` items separated by `; `. Every item names its tag.

| Tag | Source | Gives |
|---|---|---|
| `PL-BN85` | **BN-85/7153-02**, the catalogue of typical windows and balcony doors (40 window and 12 balcony-door types), read through its reproduction on kb.pl (2023) and muratorplus. The BN text itself was not read. | <ul><li>frame sizes on a 300 mm module, less a 35 mm fitting gap in width and 65 mm in height: widths 565–2365 mm, heights 535–1635 mm;</li><li>balcony doors 865 × 2095–2295 and 1465/1765 × 2095–2295 mm;</li><li>sash counts.</li></ul> |
| `PL-ITB` | ITB, *Diagnostyka budynków wielkopłytowych*, training materials, 2019 | <ul><li>**W-70:** M = 60 cm, storey 280 cm.</li><li>**Wk-70:** a 330 cm storey.</li><li>**Szczecin:** grid n × 240 × 480 cm, storey 280 cm.</li><li>**OWT-67:** modules 540 × 480 / 480 × 270 cm; longitudinal walls of 120 cm spandrel elements.</li><li>**OWT-75:** storey 280 cm.</li><li>**WUF-T:** grid n × 150 × 480 cm, storey 270 cm.</li></ul> |
| `PL-OWT` | pl.wikipedia "OWT-67" | OWT-67 storey 270 cm. With the 120 cm spandrel this leaves a **1.50 m window band**, so the window is 1.435 m tall. |
| `PL-WAW` | Fundacja Hereditas, *Warszawskie kamienice przełomu XIX i XX w.* (2024), p. 22 | Warsaw building rules: residential storeys ≥ **3.40 m** |
| `PL-ROG` | J. Roguska, *Okna i ich oprawa architektoniczna w warszawskich kamienicach…*, Kwartalnik Architektury i Urbanistyki 56(1), 2011 | Tenement **pane layout**: two casements below a transom with a top light; box windows from c. 1900. No dimensions. |
| `PL-1928` | Dz.U. 1928 nr 23 poz. 202 | windows ≥ 1/10 of the floor area (noted on the 1918–1945 sets) |
| `PL-WT` | Dz.U. 2022 poz. 1225, § 62 and § 223 | entrance door ≥ 0.9 × 2.0 m in the clear; 0.8 m interstorey strip |
| `DEFAULT` | uncited | Calibrate these from façade imagery (#2 follow-up). |

The sources were read on 2026-10-30. Catalogue sizes are tagged `PL-BN85` wherever they are used. A set that uses them **before 1985** says so in its own source as `DEFAULT` applicability.

## Values

The full table, with every opening, door, layout and source, is written by the `OpeningSizeLibrary_PL_Report` fact (`DiGi.Test/DiGi.Analytical.xUnit`) to `reports/OpeningSizes.md`. The windows of each set:

| Type | Range | System | Storey [m] | Module [m] | Living | Kitchen | Bathroom | Layout |
|---|---|---|---|---|---|---|---|---|
| MultiFamily / ApartmentBlock | – 1917 | | 3.40 `PL-WAW` | | 1.20 × 2.20 | 1.00 × 2.00 | none | 2 casements + 0.55 top light `PL-ROG`; frame 0.12 |
| MultiFamily / ApartmentBlock | 1918–1945 | | 3.10 | | 1.45 × 1.60 | 1.15 × 1.45 | 0.60 × 0.90 | 2 sashes + 0.40 top light |
| MultiFamily / ApartmentBlock | 1946–1966 | | 2.90 | | 1.465 × 1.435 | 1.165 × 1.435 | none | wood 0.10 |
| MultiFamily | 1967–1985 | | 2.80 | | 1.465 × 1.435 | 1.165 × 1.435 | none | wood 0.10 |
| ApartmentBlock | 1967–1985 | **W-70** (default) | 2.80 `PL-ITB` | 0.60 | 1.765 × 1.435 | 1.165 × 1.435 | none | wood 0.10 |
| ApartmentBlock | 1967–1985 | Wk-70 | 3.30 `PL-ITB` | 0.60 | 1.765 × 1.435 | 1.165 × 1.435 | none | wood 0.10 |
| ApartmentBlock | 1967–1985 | Szczecin | 2.80 `PL-ITB` | 0.60 | 1.765 × 1.435 | 1.165 × 1.435 | none | wood 0.10 |
| ApartmentBlock | 1967–1985 | OWT-67 | 2.70 `PL-OWT` | 0.30 | 2.065 × 1.435 (3 sashes) | 1.165 × 1.435 | none | wood 0.10 |
| ApartmentBlock | 1967–1985 | OWT-75 | 2.80 `PL-ITB` | 0.30 | 2.065 × 1.435 (3 sashes) | 1.165 × 1.435 | none | wood 0.10 |
| ApartmentBlock | 1967–1985 | WUF-T | 2.70 `PL-ITB` | 1.50 | 1.465 × 1.435 | 1.465 × 1.435 | none | wood 0.10 |
| MultiFamily / ApartmentBlock | 1986–1992 | | 2.80 | | 1.465 × 1.435 | 1.165 × 1.435 | none | wood 0.10 |
| MultiFamily / ApartmentBlock | 1993–2008 | | 2.80 / 2.90 | | 1.465 × 1.435 | 1.165 × 1.435 | none | PVC 0.12 |
| MultiFamily / ApartmentBlock | 2009 – | | 2.90 | | 1.465 × 1.435 | 1.165 × 1.435 | none | PVC 0.12 |
| SingleFamily / Terraced | – 1917 | | 3.00 | | 1.00 × 1.60 | 0.80 × 1.40 | 0.60 × 0.90 | 2 casements, frame 0.12 |
| SingleFamily / Terraced | 1918–1945 | | 3.00 | | 1.20 × 1.50 | 0.90 × 1.40 | 0.60 × 0.90 | wood 0.10 |
| SingleFamily / Terraced | 1946–1992 | | 2.80 | | 1.465 × 1.435 | 1.165 × 1.135 | 0.565 × 0.835 | wood 0.10 |
| SingleFamily / Terraced | 1993 – | | 2.80 / 2.90 | | 1.465 × 1.435 | 1.165 × 1.135 | 0.565 × 0.835 | PVC 0.12 |

Notes on the table:
- A storey height without a tag is `DEFAULT`.
- The pre-1946 window dimensions are `DEFAULT`; the later ones are `PL-BN85` catalogue sizes.
- Sills are 0.85 m (`DEFAULT`, the WT minimum adopted for all periods). Small bathroom windows sit at 1.30–1.40 m; tenement windows at 0.80–0.90 m.

Every multi-family set from 1946 also has these openings:
- a balcony door 0.865 × 2.095 (`PL-BN85`);
- a staircase window 1.165 × 1.135;
- a staircase entrance door 1.40 × 2.10;
- a door to an unheated space 0.90 × 2.00.

Single-family sets have an entrance door 1.00 × 2.10 (≥ 0.9 × 2.0 clear, `PL-WT` § 62) and a roof window 0.78 × 1.40. From 1967 they also have a garage door 2.50 × 2.125 and, like the multi-family sets, a balcony door.

## Checks (`OpeningSizeLibrary_PL` fact)

- **Completeness.** Every building type has a set for every year. Every set has:
  - a living-room and a kitchen window;
  - a bathroom window, or a documented "none";
  - an entrance door.

  Every multi-family set from 1946 also has a balcony door.
- **Height.** For every window, sill + height ≤ storey − 0.30 m (slab and lintel), and storey − window height ≥ 0.80 m (WT § 223).
  - Balcony doors are exempt from the strip, because the balcony slab is the projection the paragraph allows.
- **Entrance doors.** In sets from 2003 they give ≥ 0.9 × 2.0 m in the clear (WT § 62).
- **Panel module.** Window width + 35 mm is a multiple of the system's module. This check caught a WUF-T "other room" window of 1.165 m on a 1.50 m module, which now takes the 1.465 m kitchen size.
- **Constructions.** Every size makes a valid window or door construction.
- **Sources.** Every source item is tagged.
- **Determinism.** Two library builds serialize identically.

## Frame fraction against TABULA

TABULA assumes a frame area fraction **F_f = 0.30** for every Polish building and period. The pane layouts here give 1 − Σpanes / outline as follows:

| Windows | Frame fraction |
|---|---|
| all windows | mean **0.40**, from 0.29 to 0.59 |
| large living-room windows | 0.29–0.32 (wood), 0.37 (PVC 0.12 m frame) |
| small bathroom windows | 0.48–0.59 |

So **Ag = 0.7·Aw overstates the glazing of small windows and of PVC windows**. DiGi.Analytical#10 should take the glazed area from the panes (`Query.Surface3Ds(…, OpeningConstructionPart.Pane)`), not from 0.7·Aw. The frame and divider widths themselves are `DEFAULT`s to calibrate.

## What is missing

The norms these gaps depend on, and how to obtain them, are listed on [Required Standards](Required-Standards).

| Gap | Now | To close it |
|---|---|---|
| The BN-85/7153-02 and PN-B-91000 / PN-88/B-10085 texts | read through a manufacturer-guide reproduction | Obtain the texts (PKN, a technical library; the Lublin University of Technology digital library holds BN scans) and check symbols, sizes and the fitting gap. |
| Window schedules of the large-panel systems | catalogue windows fitted to each system's module | System catalogues (ITB, Centrum Techniki Budownictwa Mieszkaniowego) per system: windows per axis and room, loggia façades. |
| Choosing a panel system per block | W-70 for every 1967–1985 apartment block | A system per city or estate (a map of system families by prefabrication plant), passed as `system`. |
| Pre-1946 dimensions | `DEFAULT` sizes, and pane layout from Roguska | Dimensioned inventories: municipal conservation programmes (for example the Małopolska joinery programme), measured surveys, YOLO façade imagery. |
| Storey heights after 1946, sills, frame and divider widths | `DEFAULT` | Survey data or YOLO calibration; the frame widths decide the frame fraction above. |
| Glazed balcony and loggia fronts, two-leaf doors with unequal leaves | not modelled; a two-leaf door is one leaf | An unequal-leaf layout if the generator needs it. |
| Non-residential typologies | not covered | Separate sets, or a documented fallback to the multi-family sets in #2. |
| Calibration | none | YOLO façade imagery per period and type; record the deviation from these values. |

## Related

* [Opening Generation](https://github.com/DiGi-Organization/DiGi.GIS.Analytical/wiki/Opening-Generation): the generator that places these sizes on building models (DiGi.GIS.Analytical#2), with its rules, defaults and limits.
* [Usage Profiles](Usage-Profiles) — the other per-building defaults of the heat-demand chain.
* [DiGi.Analytical.Building.Regulation](DiGi.Analytical.Building.Regulation) — generated API reference.
