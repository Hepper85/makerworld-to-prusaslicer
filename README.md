# MakerWorld to PrusaSlicer

[Open the 3MF converter](https://hepper85.github.io/makerworld-to-prusaslicer/)

Convert multicolor MakerWorld or Bambu Studio 3MF projects for PrusaSlicer. The converter runs in your browser. Your models stay on your device.

## Supported setups

| System | Printers | Color assignments |
| --- | --- | --- |
| INDX | CORE One / One+, CORE One L | 4 or 8 tools |
| XL / XL+ | 2T or 5T | 2 or 5 toolheads |
| MMU3 | CORE One / One+, CORE One L (community mod), MK4/S, MK3.9/S, MK3.5/S, MK3S/+ | 5 filament slots |
| MMU2S | MK3S/+, MK2.5S | 5 filament slots |
| MMU2 | MK3, MK2.5 | 5 filament slots |
| MMU1 | MK2S | 4 filament slots |

Selecting a setup sets the build volume using the [PrusaSlicer printer presets](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.20.ini). You can adjust it under **Export → Build volume**. The fit check covers model geometry only. Leave room for a wipe tower if your profile uses one.

## How to use it

1. Download the original `.3mf` project with model geometry. A file containing only G-code won't work.
2. Drop the project into the converter. Select the plates and objects to print, then check the preview.
3. Under **Printer and colors**, select your setup. Check that the assigned slots or tools match your spools. The converter keeps source filament numbers where possible and assigns out-of-range numbers to free positions. If you have more colors than positions, choose which colors to merge or export fewer objects.
4. Click **Convert to 3MF** and download the result.
5. Select the matching multi-material printer profile in PrusaSlicer and import the file. For an MMU, use the multi-material profile rather than Single mode. Keep each object's parts together. Check the extruder assignments, supports and sliced layers before printing.

The export preserves model geometry, relative positions within each object, [PrusaSlicer extruder assignments](https://help.prusa3d.com/article/assigning-tools-colors-extruders_124811) and supported surface painting. Choose your own printer, filament and print settings in PrusaSlicer. The converter omits AMS settings, layer-based color changes, modifiers, textures, painted supports and G-code.

## Run offline

Download [index.html](https://raw.githubusercontent.com/Hepper85/makerworld-to-prusaslicer/main/index.html) and open it in a recent desktop browser with JavaScript enabled. No installation, build step or server is required.

GitHub Pages serves the root of the `main` branch. The HTML file includes [pako](https://github.com/nodeca/pako) 1.0.11 as a compression fallback, with license notices in the source.
