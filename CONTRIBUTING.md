# Contributing to DockFrame Hardware

Thank you for helping with [DockFrame](https://dockframe.com). These designs are open so that people can make their own cards and grow the [DockFrame](https://dockframe.com) ecosystem together. This page explains how to report a problem, how to send a change and how to add a card of your own.

## Ways to contribute

- Report a problem you found on a board, in a schematic or in a fabrication file.
- Review a schematic or a layout and tell us what you would change.
- Fix a documented issue.
- Improve the README files.
- Design your own card and add it to the [DockFrame](https://dockframe.com) ecosystem.

## Reporting an issue

Search the existing issues first. If yours is new, open one and include:

- the card and the file (for example `Electrical/multimeter-card/kicad_project/multimeter-card.kicad_pcb`);
- the commit you looked at;
- what you saw and what you expected, with reference designators, net names or coordinates;
- a screenshot, a measurement or a datasheet page if you have one.

For a problem on an assembled board, also say which revision is printed on the board and how you tested it.

## Proposing a change

Open an issue before you start a larger change, such as a different component, a new function or a board outline change. Small fixes can go straight to a pull request.

1. Fork the repository and create a branch from `main`.
2. Make one logical change per pull request. Keep changes to different cards in separate pull requests.
3. Edit the designs with KiCad 10 and the mechanical models with FreeCAD. Do not edit KiCad files by hand in a text editor.
4. Run ERC and DRC in KiCad. A pull request should not add new errors. If you waive a violation, say why.
5. If you changed a board, regenerate the files in `fabrication/` (Fabrication Toolkit plugin, settings in `fabrication-toolkit-options.json`), the interactive BOM (InteractiveHtmlBom plugin) and the board model in `Mechanical/`. You can leave this for the end of the review, but it must be done before the pull request is merged.
6. Describe the change in the pull request: what it does, why, and how you checked it. Add before and after screenshots for schematic and layout changes.

### Adding your own card

New cards are welcome. Open a Change proposal issue first and describe what the card does, so we can agree on the name and the scope.

- Start from the existing card closest to your idea. Keep the board outline, the 0.8 mm thickness and the USB-C plug position, so the card fits the hub.
- Put the KiCad project in `Electrical/<your-card>/kicad_project/` and the fabrication files in `Electrical/<your-card>/fabrication/`. Put the models in `Mechanical/<your-card>/`. Use the same folder name in both places.
- Include only the library symbols, footprints and 3D models your card uses, and say where they come from.
- Add your card to the tables in the README files, with a short description and its status (design only, prototype built, tested).
- Say what you tested on a real board and what you did not. Do not state ratings you have not measured.

You keep the copyright on your card. It is published under the CERN-OHL-S v2, like the rest of the repository.

### Commit messages

Write the subject in the imperative mood and name the technical change, for example `Fix CHIPEN and RESET circuit errors in GL3523`. Keep one topic per commit.

### Files to leave out

Do not commit local files: `*.kicad_prl`, `fp-info-cache`, `*-backups/`, `*.lck`, `*.FCBak`, editor folders. The `.gitignore` already covers them. The files in `fabrication/` and the exported models in `Mechanical/` are published on purpose and do belong in the repository.

Do not add library files, 3D models or documents that you are not allowed to redistribute. Say where a new symbol, footprint or model comes from.

### Components

New or replaced components should be easy to buy and in stock at more than one distributor. Give the manufacturer part number and a datasheet link, and check the footprint against the datasheet drawing.

## Review

A maintainer reviews every pull request. Hardware changes take longer to review than software, because a mistake costs a board run. Expect questions, and expect that a change to a board is accepted only once it has been checked in KiCad.

## License of contributions

This project is licensed under the CERN-OHL-S v2 (see [`LICENSE`](LICENSE)). By sending a contribution you agree that your own work in it is licensed under the same licence, and you confirm that you have the right to submit it. Third-party material that you are allowed to redistribute keeps its own licence; name its source and licence in the pull request.

## Safety

The cards are low-voltage designs. Do not propose or test changes on mains circuits. The isolation on the Multimeter Card is functional isolation, not a safety rating.
