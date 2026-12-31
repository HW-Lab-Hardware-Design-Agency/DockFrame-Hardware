# AGENTS.md

## Overview

**DockFrame Hardware** holds the open hardware designs for four cards that fit the DockFrame
modular USB-C hub. The main hub board is not in this repository.

Each card has a KiCad 10 project, fabrication files and mechanical models. The current revisions
are prepared for a prototype build. They have not been tested on assembled boards yet.

The designs are open so that people can make their own cards and add them to the DockFrame
ecosystem. A user may ask you to change an existing card or to help design a new one. For a new
card, read [New Cards](#new-cards).

A mistake here costs a board run. Check your work in KiCad and tell the user what still needs a
test on real hardware.

Read [CONTRIBUTING.md](CONTRIBUTING.md) and follow the [Workflow](#workflow). The sections after
[Checkpoints](#checkpoints) are reference: come back to them when a step points there.

## Ground Rules

A maintainer reads every pull request (PR). The user you work for opens it and answers the review,
so they must understand the change as well as you do.

- **The user owns the PR.** Walk them through the change and name the sheets, nets, parts and
  board areas to look at closely. Ask them to write the PR description (what, why, how it was
  checked) and to answer review comments in their own words.
- **Question the request before you build it.** If a change looks risky, incomplete or in conflict
  with a board constraint, stop, say why briefly, propose a better way, and let the user decide.
- **Use the right tools.** Edit electrical designs in KiCad 10 and mechanical models in FreeCAD.
  Never add, move or rewire parts by editing KiCad S-expression files by hand.
- **Never weaken a rule to make a check pass.** Do not loosen a clearance, remove a keepout, add
  an exclusion or lower a severity to make a violation disappear.
- **One topic per PR.** Keep changes to different cards in separate PRs. Tell the user about
  unrelated problems you find and suggest a separate PR, even for a small fix.
- **Large changes need an issue first.** A different component, a new function or a board outline
  change starts with a Change proposal issue. Small fixes can go straight to a PR.
- **Say what you did not check.** Never claim a pass for a check you did not run.
- **Keep your messages short and simple.** Use short sentences and common words. Say only what the
  user needs to act on.

## Workflow

### 1. Understand

- Identify the card and the problem you are solving. Read the README files and the card's
  `.kicad_dru` file before you propose an edit.
- Follow the affected nets through every schematic sheet and onto the PCB. Check the parts,
  footprints, net classes and custom rules they use.
- Check what else depends on the change: power, heat, signal paths, connector positions, board
  edges and the fit in the shell. See [Board Constraints](#board-constraints).
- For a fault, record the reference designators, net names or coordinates, and take a screenshot
  before you change anything.
- Run ERC and DRC before an electrical change, so you can tell which findings are new.

### 2. Change

- Work on a branch from `main`. Make the smallest change that fixes the cause.
- Keep the existing sheet structure, names and layout style.
- For a circuit change, edit the schematic first, then update the PCB from the schematic in KiCad.
- Check [Components](#components) before you add or replace a part.
- Some rules match nets or parts by name. Check them whenever you rename a net or a part.

### 3. Verify

- Run ERC on the root schematic and DRC with schematic parity on the board. See
  [ERC and DRC](#erc-and-drc).
- Compare the reports with the ones from before the change. Fix the cause of each new error.
  Explain any waiver.
- Look at the changed area in KiCad: copper layers, zone fills, vias, clearances, return paths and
  the board outline. Check the 3D view for collisions and connector access.
- Regenerate the outputs and check that they describe the same revision as the design. See
  [Generated Files](#generated-files).

DRC checks only the rules it is given. A clean report does not prove controlled impedance, thermal
behaviour, mechanical fit, electrical safety or how the circuit behaves on a real board.

### 4. Review and hand over

- Read the full diff. Remove unrelated changes, local files and leftovers from earlier attempts.
- Go through [Checkpoints](#checkpoints).
- Give the user a short summary: what changed, what you checked, and what is still open or needs
  a prototype or bench test.
- Remind them to attach before and after screenshots for schematic and layout changes, and help
  them fill in the [PR template](.github/pull_request_template.md).

## Checkpoints

- [ ] The PR covers one topic and one card.
- [ ] Edits were made in KiCad 10 or FreeCAD, not by hand in the files.
- [ ] All affected sheets, nets, footprints and mechanical parts were checked.
- [ ] ERC, DRC and schematic parity were run. New findings are fixed or explained.
- [ ] No clearance, isolation, skew or impedance rule was weakened.
- [ ] New parts have a part number, a datasheet link, stock at more than one distributor, and a
      footprint checked against the datasheet drawing.
- [ ] Fabrication files, the interactive BOM and the board model are regenerated, or listed as
      still to do before merge.
- [ ] New library files and models have a known source and a licence that allows redistribution.
- [ ] The diff has no local files, backups or unrelated changes.
- [ ] The user knows what still needs a prototype or bench test.

## Repository Map

The folder names under `Electrical/` and `Mechanical/` match. The KiCad project names differ.

| Card | Folder | Project in `kicad_project/` | PCB |
|---|---|---|---|
| Multimeter Card | `multimeter-card/` | `multimeter-card.kicad_pro` | 6 layers, 0.8 mm |
| Power Supply Card | `power-supply-card/` | `powersupply-card.kicad_pro` | 4 layers, 0.8 mm |
| BreadBoard Card | `breadboard-card/` | `seed-studio-card.kicad_pro` | 4 layers, 0.8 mm |
| Mini Hub Card | `mini-hub-card/` | `usb3-dual-expansion.kicad_pro` | 6 layers, 0.8 mm |

- `Electrical/<card>/kicad_project/`: schematic sheets, board, custom rules (`*.kicad_dru`) and
  the project libraries `schlib/`, `pcblib/`, `3Dlib/`. Keep library paths relative to the project
  with `${KIPRJMOD}`. Only the sheets referenced from the root schematic are part of the design.
- `Electrical/<card>/fabrication/`: generated manufacturing files.
- `Mechanical/<card>/`: FreeCAD documents and exported models. The Power Supply and BreadBoard
  cards also have shell parts in `enclosure/`.

See [Electrical/README.md](Electrical/README.md) and [Mechanical/README.md](Mechanical/README.md).

## New Cards

- Start from the existing card closest to the user's idea. Copy its project in KiCad and rename
  it there. Do not rename project files by hand.
- Keep what makes a card fit the hub: the board outline, the 0.8 mm thickness and the USB-C plug
  position. Check the fit in the 3D view against the card you started from.
- Remove the circuits, rules and library files the new card does not use. Custom rules that name
  nets or parts of the old card do not protect the new one. Write new rules where the new circuit
  needs them.
- Use `Electrical/<card>/kicad_project/`, `Electrical/<card>/fabrication/` and
  `Mechanical/<card>/`, with the same folder name in both places. Add the card to the README
  tables with its status.
- A new card starts with a Change proposal issue. See [CONTRIBUTING.md](CONTRIBUTING.md).
- State only what was tested. A new card has no ratings until someone measures them.

## ERC and DRC

Use KiCad 10, in the GUI or with `kicad-cli`. For example, from
`Electrical/multimeter-card/kicad_project/`:

```sh
kicad-cli sch erc --severity-all -o /tmp/erc.rpt multimeter-card.kicad_sch
kicad-cli pcb drc --schematic-parity --severity-all --refill-zones -o /tmp/drc.rpt multimeter-card.kicad_pcb
```

- Use the root schematic and the board of the card you changed.
- Write the reports outside the repository. Do not add `--save-board` unless the user asks.
- A project can set some checks to "ignore" in its settings. Those do not show in the report, so
  "0 violations" covers only the checks that are enabled. Say so when you report a result.

## Board Constraints

These are examples of constraints you must keep. Read the card's `.kicad_dru` file for the full set.

### Multimeter Card

Read `multimeter-card.kicad_dru` before you touch the input or isolation circuits. Rule order
matters there: when several rules match, the last one in the file wins.

- The board is built without conformal coating, and the input is limited to 150 V peak. The
  clearances are sized for that. Keep the `HV_IN` and `HV_DIV` net classes and their rules.
- `HV_IN` has 0.8 mm clearance, and 2.5 mm at the J1 and J2 pads. The smaller exceptions apply
  only to the parts and nets they name. Do not widen them.
- A 5.5 mm barrier separates the USB side from the measurement side. Only U1, TR1 and C44 cross
  it. The 3.3 mm exception at C44 applies only inside the `C44_crossing` rule area.
- The barrier rules list the USB-side nets by name. If you add a net on the USB side, add it to
  both barrier rules.

### Mini Hub Card

- The USB 3 SuperSpeed pairs need 85 Ω differential impedance, ±10 %, with ENIG finish. The
  fabricator must confirm the stack-up and track geometry before production.
- `usb3-dual-expansion.kicad_dru` limits skew inside a pair to 0.1 mm for SuperSpeed and 1.25 mm
  for USB 2. One named exception covers the DN1 transmit pairs. Keep it limited to those pairs.
- Do not change pair width, gap, layer or reference plane without checking the whole channel again.

### All cards

- All four boards are 0.8 mm thick so that they fit the card shell.
- The BreadBoard Card BOM leaves out the XIAO ESP32-C5 module on purpose. It plugs into sockets.

## Components

- Choose parts that are easy to buy and in stock at more than one distributor.
- Give the manufacturer part number and a datasheet link.
- Check pin numbers, pad sizes, pitch, orientation and package size against the datasheet drawing,
  and the symbol against the pinout.
- Check voltage, current and power ratings in the circuit that uses the part.

## Generated Files

Change the source, regenerate the output, commit both. Never patch an output by hand. For a board
change this can wait until the end of the review, but it must be done before the PR is merged.

| Output | How to update it |
|---|---|
| `Electrical/<card>/fabrication/` | Fabrication Toolkit plugin, with the card's `kicad_project/fabrication-toolkit-options.json` |
| `kicad_project/bom/ibom.html` | InteractiveHtmlBom plugin |
| `Mechanical/<card>/3d-model/step/`, `stl/` | Export the board from KiCad again, update the FreeCAD document, export STEP and STL, zip the STEP file |
| `Mechanical/<card>/enclosure/*.step` | Edit the shell in FreeCAD and export the changed parts |

- The plugins run inside the KiCad PCB editor. If you cannot run them, tell the user which outputs
  are stale.
- This repository does not document how the assembler-specific position files
  (`fabrication/nextpcb/`, the Multimeter centroid files) and the Mini Hub GLB model are made. Do
  not regenerate them by guessing. Tell the user they need an update.
- Bottom-side rotations in the position files follow KiCad's mirrored convention. The user must
  check the assembler's placement preview before approving an order.

## Files to Leave Out

Follow [.gitignore](.gitignore). Do not commit local settings, caches, locks, autosaves or backups:
`*.kicad_prl`, `fp-info-cache`, `*.lck`, `*-backups/`, `_autosave-*`, `*.FCBak`, numbered FreeCAD
backups, editor folders. Do not commit ERC or DRC reports.

The files in `fabrication/`, the interactive BOMs and the exported models are published on
purpose. They belong in the repository.

Write commit subjects in the imperative mood and name the technical change, for example
`Fix CHIPEN and RESET circuit errors in GL3523`. One topic per commit.

## Safety

- The voltage and current ranges of the Multimeter and Power Supply cards are design targets.
  Never present them as measured ratings.
- The USB isolation on the Multimeter Card is functional isolation. It breaks ground loops. It is
  not a safety rating.
- These are low-voltage designs. Never propose or test a change on mains circuits.

## License

The DockFrame designs are licensed under the [CERN-OHL-S v2](LICENSE) (`CERN-OHL-S-2.0`).
Contributions are licensed the same way. Keep the copyright and licence notices.

- Third-party symbols, footprints, 3D models and the generated `ibom.html` keep their own terms.
- Do not add a file unless you can show it may be redistributed. Name the source and licence of
  new third-party material in the PR.
- The licence gives no right to use the DockFrame name or logo.
