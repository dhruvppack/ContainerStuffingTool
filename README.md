# ContainerStuffingTool

A manual container stuffing planner for export shipping. Plan every unit yourself in a 3D container, the way you would on the warehouse floor, then hand warehouse staff a printable step-by-step loading plan.

It is a single self-contained web page: `index.html`, with an app manifest, icons and an offline service worker so it installs on a phone or tablet home screen. Open it in Chrome, Edge or Safari (desktop or tablet). No install or build step; it loads three.js and the Schibsted Grotesk font from public CDNs.

## Features

- **Containers:** 20' Standard, 40' Standard, 40' High Cube, 45' High Cube and custom dimensions, with internal size and max payload preloaded (typical values – check the CSC plate of the actual box).
- **Cargo list:** description, type (carton, palletised goods, wooden crate, drums on pallet, plain box), L × W × H, weight, quantity, colour, stackable, rotatable and max weight on top.
- **3D workspace** with 3D, top, side and door-end views. Drag cargo in, move, rotate 90°, duplicate, remove and nudge items; snapping to walls and neighbours.
- **Tier-by-tier filling:** `+1` and `Load all` stuff units across the width, stack to height, then move to the next row toward the door.
- **Live checks:** no overlaps, nothing outside the container, stacked items 100% supported (no overhang), no stacking on non-stackable items, max stack weight respected. Invalid placements are blocked or shown in red; a banner warns if payload is exceeded.
- **Live totals:** units placed vs remaining per item, weight and volume used, floor length used, centre of gravity and nose/door and left/right weight split.
- **Loading sequence:** the order of placement is the loading order; reorder manually or auto-order nose → door, bottom → top.
- **Undo/redo, save/load** (in the browser, as a `.json` plan file, or copy-paste plan code).
- **Loading plan export** in two versions – **Detailed** (with the step-by-step sequence table) or **Summary** (overview, drawings and cargo list only): download an A4 PDF (3D, top and side drawings, numbered sequence with tick boxes, cargo list, sign-off lines and page numbers), print, save as PNG, or download a standalone printable HTML file.
- Metric by default, imperial option. Light and dark mode switch (remembered per browser). Works with mouse and touch.

## Keyboard

| Key | Action |
| --- | --- |
| R | Rotate selected item 90° |
| D | Duplicate selected item |
| Delete | Remove selected item |
| Arrow keys | Nudge selected item |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Esc | Deselect / close dialogs |

## Conventions

- Positions are measured to the item corner nearest the **nose** and the **left side wall**, with left as seen standing at the doors looking in.
- Balance guide: no more than 60% of the cargo weight in either half, and the centre of gravity within ±10% of the middle of the length.

## Install on iPhone or iPad

1. Open **https://dhruvppack.github.io/ContainerStuffingTool/** in **Safari**.
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.
3. Open **Stuffing** from the home screen. It runs full screen like an app and keeps working offline once opened.

PDFs, images and plan files open the iOS share sheet, so you can save them to Files or send them by Mail or WhatsApp. Plans saved in the app stay on that device; use **Save / load → Download plan file** to move a plan between devices.
