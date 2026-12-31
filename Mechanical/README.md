# Mechanical

3D models of the assembled boards and the card shell parts.

| Folder | Card | Contents |
|---|---|---|
| [`multimeter-card/`](multimeter-card) | Multimeter Card | Board model |
| [`power-supply-card/`](power-supply-card) | Power Supply Card | Board model, card shell |
| [`breadboard-card/`](breadboard-card) | BreadBoard Card | Board model, card shell parts, XIAO ESP32-C5 module model |
| [`mini-hub-card/`](mini-hub-card) | Mini Hub Card | Board model, GLB model for web viewers |

## Inside each card folder

| Path | Contents |
|---|---|
| `3d-model/*.FCStd` | FreeCAD document of the assembled board |
| `3d-model/step/<card>.step.zip` | STEP export of the assembled board, zipped |
| `3d-model/stl/<card>.stl` | STL export of the assembled board |
| `enclosure/` | Card shell: FreeCAD document and STEP parts |
| `render/` | GLB model |

## Notes

The board STEP files are zipped to keep the repository small. Unpack them before opening.

The FreeCAD documents (`.FCStd`) are the editable sources. The STEP, STL and GLB files are exports.

The board models are exported from the KiCad projects in [`../Electrical`](../Electrical). If a board changes, export its model again.

Print and fit a shell before you order parts in quantity.
