<p align="center">
  <a href="#cards">Cards</a> •
  <a href="#repository-layout">Layout</a> •
  <a href="#getting-started">Getting started</a> •
  <a href="#make-your-own-card">Make your own card</a> •
  <a href="#fabrication-notes">Fabrication</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#license">License</a> •
  <a href="https://docs.dockframe.com">Docs</a> •
  <a href="https://dockframe.com">Website</a>
</p>

<h1 align="center">DockFrame Hardware</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CERN--OHL--S_v2-green.svg" alt="License: CERN-OHL-S v2"></a>
  <a href="https://github.com/HW-Lab-Hardware-Design-Agency/DockFrame-Hardware/issues"><img src="https://img.shields.io/github/issues/HW-Lab-Hardware-Design-Agency/DockFrame-Hardware" alt="Issues"></a>
  <a href="https://www.kicad.org"><img src="https://img.shields.io/badge/KiCad-10-314CB0" alt="KiCad 10"></a>
  <a href="https://dockframe.com"><img src="https://img.shields.io/badge/website-dockframe.com-D31027" alt="Website"></a>
  <a href="https://docs.dockframe.com"><img src="https://img.shields.io/badge/docs-docs.dockframe.com-blue" alt="Documentation"></a>
  <a href="https://deepwiki.com/HW-Lab-Hardware-Design-Agency/DockFrame-Hardware"><img src="https://deepwiki.com/badge.svg" alt="Ask DeepWiki"></a>
  <a href="https://www.crowdsupply.com/hw-media-lab/dockframe"><img src="https://img.shields.io/badge/view_on-CrowdSupply-099" alt="View on Crowd Supply"></a>
</p>

## Overview

**DockFrame** is a modular USB-C hub from HW Media Lab. It takes Framework-compatible Expansion Cards and its own Tool Cards.

This repository holds the open hardware design files for the four DockFrame cards: the KiCad projects, the fabrication outputs and the mechanical models. The main hub board is not in this repository.

The designs are published so that you can study them, build them, and use them as a starting point for **your own cards**. We want DockFrame to grow into an ecosystem of cards made by many people, and this repository is the place to share them.

**Status:** these are the current design revisions, prepared for the next prototype build. They have not been validated on assembled boards yet. Build and test a prototype before you commit a design based on these files to production.

## Cards

| Card | What it is | PCB | Electrical | Mechanical |
|---|---|---|---|---|
| Multimeter Card | USB multimeter with an ESP32-S3 and an isolated USB link (ADuM3160) | 6 layers, 0.8 mm | [files](Electrical/multimeter-card) | [files](Mechanical/multimeter-card) |
| Power Supply Card | Programmable bench supply fed from USB-C PD, built around an ESP32-S3 and a TPS55289 buck-boost converter | 4 layers, 0.8 mm | [files](Electrical/power-supply-card) | [files](Mechanical/power-supply-card) |
| BreadBoard Card | Carrier for a removable Seeed Studio XIAO ESP32-C5 module | 4 layers, 0.8 mm | [files](Electrical/breadboard-card) | [files](Mechanical/breadboard-card) |
| Mini Hub Card | USB 3 hub with two downstream USB-C ports (GL3523, HD3SS3220) | 6 layers, 0.8 mm | [files](Electrical/mini-hub-card) | [files](Mechanical/mini-hub-card) |

The voltage and current ranges of the Multimeter and Power Supply cards are design targets, not measured ratings.

The USB isolation on the Multimeter Card is functional isolation: it breaks ground loops between the circuit under test and the computer. It is not a safety rating, so do not use the card on mains circuits.

## Repository layout

```
DockFrame-Hardware/
├── Electrical/            KiCad projects and fabrication outputs, one folder per card
│   └── <card>/
│       ├── kicad_project/     schematic, PCB, design rules, project libraries
│       └── fabrication/       Gerber and drill archive, BOM, part positions, IPC netlist
├── Mechanical/            3D models and card shells, one folder per card
│   └── <card>/
│       ├── 3d-model/          FreeCAD document, plus step/ and stl/ exports of the assembled board
│       ├── enclosure/         card shell parts (Power Supply and BreadBoard cards)
│       └── render/            GLB model (Mini Hub Card)
├── AGENTS.md              instructions for AI coding agents
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

[`Electrical/README.md`](Electrical/README.md) and [`Mechanical/README.md`](Mechanical/README.md) describe each part in more detail.

## Getting started

Use KiCad 10. Open the `.kicad_pro` file inside the card's `kicad_project/` folder, for example `Electrical/multimeter-card/kicad_project/multimeter-card.kicad_pro`.

The symbol, footprint and 3D libraries each project needs are inside its own `kicad_project/` folder (`schlib/`, `pcblib/`, `3Dlib/`) and are referenced with paths relative to the project. Some generic parts use 3D models from the standard KiCad library, so install KiCad with its 3D models to get a complete 3D view.

Each project has an interactive BOM at `kicad_project/bom/ibom.html`. It opens in a browser.

The mechanical models open in FreeCAD (`.FCStd`) or any STEP viewer. The STEP files are zipped; unpack them first.

## Make your own card

You can design a new card for DockFrame from the files here.

1. Pick the card closest to your idea and copy its folders from `Electrical/` and `Mechanical/`. The Mini Hub Card is the smallest design. The BreadBoard Card is the simplest one with a microcontroller.
2. Keep what a card needs to fit the hub: the board outline, the 0.8 mm thickness and the USB-C plug position.
3. Replace the circuit with your own, in KiCad 10.
4. Build and test a prototype.
5. Share it. Open an issue to show what you made, or send a pull request to add your card to this repository. [`CONTRIBUTING.md`](CONTRIBUTING.md) explains how.

The licence asks you to publish your design files under the same licence when you distribute a card based on these designs. See [License](#license).

## Fabrication notes

All four boards are 0.8 mm thick so that they fit the card shell.

The Mini Hub Card needs controlled impedance: 85 Ω differential, ±10 %, on the USB 3 SuperSpeed pairs, with ENIG finish. Order it with impedance control and ask the fabricator to confirm the stack-up and track geometry before production.

The Multimeter Card is built without conformal coating.

The BreadBoard Card BOM does not include the XIAO ESP32-C5 module. It plugs into the sockets and is bought separately.

Bottom-side rotations in the position files follow KiCad's mirrored convention. Check the assembler's placement preview before approving an order.

## Contributing

DockFrame hardware is an open project and contributions are welcome. You can report a problem you found on a board, review a schematic or layout, propose a fix, improve the documentation, or add a card of your own to the DockFrame ecosystem.

Open an issue before you start a larger change, so we can agree on the approach first. [`CONTRIBUTING.md`](CONTRIBUTING.md) explains how to report issues and how to prepare a pull request.

## License

Copyright © 2024–2026 HW Media Lab LLC.

SPDX-License-Identifier: CERN-OHL-S-2.0

This source describes Open Hardware and is licensed under the **CERN-OHL-S v2** (CERN Open Hardware Licence Version 2 – Strongly Reciprocal). You may redistribute and modify this source and make products using it under the terms of the CERN-OHL-S v2. See [`LICENSE`](LICENSE) or <https://ohwr.org/cern_ohl_s_v2.txt>.

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-S v2 for applicable conditions.

Source location: <https://github.com/HW-Lab-Hardware-Design-Agency/DockFrame-Hardware>

If you convey products made from these files, give each recipient the complete source of the design as you built it, or tell them where to find it, and keep the notices above. If you modify the design and share it, license your version under the CERN-OHL-S v2 as well. Sections 3 and 4 of the licence give the exact conditions.

### Third-party files

The project libraries include symbols, footprints and 3D models that come from the KiCad libraries, from component manufacturers and from other library providers. The interactive BOM pages are generated by InteractiveHtmlBom. These files stay under the terms set by their own authors; the CERN-OHL-S v2 applies to the DockFrame designs and to everything HW Media Lab created in this repository.

DockFrame and the DockFrame logo are names and marks of HW Media Lab LLC. The licence does not grant rights to use them.
