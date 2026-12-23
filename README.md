# MakerWorld to PrusaSlicer

[Open the 3MF converter](https://hepper85.github.io/makerworld-to-prusaslicer/)

Convert a multicolor MakerWorld or Bambu Studio 3MF project for PrusaSlicer with INDX 4 or INDX 8. The converter runs in your browser. Your models stay on your device.

## How to use it

1. Download the original `.3mf` project with model geometry. A file containing only G-code won't work.
2. Drop the project into the converter. Select the plates and objects to print, then check the preview.
3. Assign each color to a tool and check the build volume. Colors assigned to the same tool will print in one color.
4. Click **Convert to 3MF** and download the result.
5. Select your INDX profile in PrusaSlicer and import the file. Keep each object's parts together. Check the tool assignments, supports and sliced layers before printing.

The export preserves model geometry, relative positions within each object, tool assignments and supported surface painting. Choose your own printer, filament and print settings in PrusaSlicer. The converter omits AMS settings, layer-based color changes, modifiers, textures, painted supports and G-code.

## Run offline

Download [index.html](https://raw.githubusercontent.com/Hepper85/makerworld-to-prusaslicer/main/index.html) and open it in a recent desktop browser with JavaScript enabled. No installation, build step or server is required.

GitHub Pages serves the root of the `main` branch. The HTML file includes [pako](https://github.com/nodeca/pako) 1.0.11 as a compression fallback, with license notices in the source.
