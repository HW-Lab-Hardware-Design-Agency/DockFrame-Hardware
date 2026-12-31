# Electrical

KiCad 10 projects and fabrication outputs for the DockFrame cards.

| Folder | Card | KiCad project file | PCB |
|---|---|---|---|
| [`multimeter-card/`](multimeter-card) | Multimeter Card | `kicad_project/multimeter-card.kicad_pro` | 6 layers, 0.8 mm |
| [`power-supply-card/`](power-supply-card) | Power Supply Card | `kicad_project/powersupply-card.kicad_pro` | 4 layers, 0.8 mm |
| [`breadboard-card/`](breadboard-card) | BreadBoard Card | `kicad_project/seed-studio-card.kicad_pro` | 4 layers, 0.8 mm |
| [`mini-hub-card/`](mini-hub-card) | Mini Hub Card | `kicad_project/usb3-dual-expansion.kicad_pro` | 6 layers, 0.8 mm |

## Inside each card folder

| Path | Contents |
|---|---|
| `kicad_project/*.kicad_pro`, `*.kicad_sch`, `*.kicad_pcb` | Project, schematic sheets and board |
| `kicad_project/*.kicad_dru` | Custom design rules, where the card has them |
| `kicad_project/schlib/`, `pcblib/`, `3Dlib/` | Symbol, footprint and 3D model libraries used by the project |
| `kicad_project/bom/ibom.html` | Interactive BOM, opens in a browser |
| `fabrication/*.zip` | Gerber and drill archive |
| `fabrication/*.gbrjob` | Gerber job file with the stack-up (Mini Hub Card) |
| `fabrication/bom.csv` | Bill of materials |
| `fabrication/positions.csv`, `designators.csv` | Part positions and designators for assembly |
| `fabrication/netlist.ipc` | IPC-D-356 netlist for electrical test |
| `fabrication/nextpcb/` | Position file in one assembler's format (Power Supply and BreadBoard cards) |

## Notes

Bottom-side rotations in the position files follow KiCad's mirrored convention. Check the assembler's placement preview before approving an order.

The fabrication files are generated from the KiCad project in the same folder with the Fabrication Toolkit plugin (settings in `kicad_project/fabrication-toolkit-options.json`). The interactive BOM is generated with the InteractiveHtmlBom plugin. If you change a board, regenerate them; do not edit them by hand.
