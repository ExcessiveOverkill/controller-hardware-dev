# Serial Module: production files

Generated 2026-12-22 from `Serial Module.kicad_pcb`. DRC: 0 errors, 0 unconnected items, 0 schematic-parity issues.

## Files
| File | Use |
|---|---|
| `Serial Module gerbers.zip` | Upload to the board house. Contains the four copper layers, masks, paste, silkscreen, outline, and PTH/NPTH Excellon drills (mm). |
| `gerbers/` | Same files, unzipped. |
| `jlcpcb_BOM.csv` | JLCPCB assembly BOM (Comment, Designator, Footprint, LCSC Part #). 45 lines, 562 placements. |
| `jlcpcb_CPL.csv` | JLCPCB pick-and-place (Designator, Mid X, Mid Y, Layer, Rotation). All parts are on the top side. |
| `BOM_full.csv` | Full BOM with manufacturer part numbers. |
| `Serial Module.step` | 3D assembly for the enclosure (DNP parts left out). |
| `Serial Module schematic.pdf` | Schematic. |

## Board order settings
- **Layers:** 4
- **Size:** 85 × 100 mm
- **Thickness:** 1.6 mm
- **Stackup:** standard 4-layer, 7628 prepreg
- **Copper weight:** 1 oz on all layers
- **Surface finish:** HASL lead-free
- **Minimums:** 0.1 mm track, 0.1 mm clearance, 0.2 mm via drill with 0.5 mm pad
- **Via-in-pad:** only the open 0.2 mm thermal vias under U15, U19, U22 and U23 (12 each). No filled vias.

## Assembly notes
- **Hand-fit parts:** four 2.54 mm jumper shunts (C100114) for JP1–JP4. They aren't in the BOM or CPL.
- **Do not populate:** C114 and C135. They're excluded from the BOM and CPL.
- **No part to place:** J2 and J4 are Tag-Connect programming footprints.
- **Through-hole parts:** J1 (card connector), J3 (RJ45 2×4), J5 (terminal header) and JP1–JP4. Order through-hole assembly, or hand-solder them.
- **Rotations:** the CPL uses KiCad's rotations. Check part orientation in JLCPCB's placement preview before ordering, especially the SOT-23, SC-70, QFN and DHVQFN parts, whose zero orientation often differs from LCSC's.

## Stock check (LCSC, 2026-11-10)
- **TPS274160BRLHR** (U15, U19, U22, U23): 1 in stock, 4 needed per board.
- **SN74HCS596QPWRQ1** (U24, U25): 8 in stock, enough for 4 boards.
- **STM32F411RET6** (U1): 0 in stock.
- **TSW-101-22-G-T-RA** (JP1–JP4): 4 in stock on 2026-12-22, 4 needed per board. C3348476 also fits, with its pins trimmed.
