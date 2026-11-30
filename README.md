# Coffee Pixel Studio

A browser-based creative editor for pixel art and ASCII experiments. Built as the web evolution of the original **Coffeepixel** iOS app.

## Features
- Pixel canvas with brush, eraser, fill and color picker tools.
- Adjustable canvas presets, brush diameter, opacity, zoom and pixel grid.
- Starter artwork, image import, transparent erasing and undo/redo history.
- Automatic local browser saving with session recovery.
- A local project library with create, duplicate, rename, switch and delete actions.
- Portable `.coffee-pixel.json` project files with import/export for moving work between browsers or devices. Artwork stays in the browser's local storage and is never uploaded.
- Live ASCII conversion with density, contrast and multiple character ramps.
- Export pixel art as PNG or SVG; export ASCII as TXT or copy to clipboard.
- Runs locally in the browser. Imported images are processed client-side and are not uploaded. Clearing browser site data also clears the locally saved projects. Export project files to keep independent backups.

## Run
Open `index.html` in a modern browser, or serve this directory:

```bash
python3 -m http.server 4173
```

Then visit http://localhost:4173.

## Project lineage
The original Coffeepixel app used Core Image's pixelation and color-controls filters with adjustable pixel size, brightness, contrast and saturation. This web edition carries those core ideas into an editable pixel canvas and adds a dedicated ASCII studio.

## References and attribution
The visual direction and feature research were informed by:
- [ASCII-Art-Generator](https://github.com/sedegah/ASCII-Art-Generator) — tonal character mapping and configurable character sets.
- [ASCII Magic](https://www.ascii-magic.com/) — live browser rendering, local-first processing, editor controls and export workflows.

This project is an independent implementation. It does not copy proprietary source code or assets from those references.
