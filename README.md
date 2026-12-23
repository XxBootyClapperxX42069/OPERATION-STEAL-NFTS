# Furniture plan

Mobile-first, to-scale furniture planner. Floor plan: B1 Jr. 1 bed, 396 sq ft interior plus balcony. Single file, no build step: open `index.html`.

- Drag pieces, pinch to zoom, drag the background to pan
- Add furniture from a catalog (twin to cal king beds, sofas, tables, storage, TVs, rugs) or a custom size
- Swap bed and TV sizes in place
- Live fit check: overlaps, pieces outside the walls, blocked doors, tightest gap
- Three starting layouts, plus named layouts saved on the device

Floor plan dimensions live in the `B1` object at the top of the script, in inches.

## Living room 3D

`living-room.html` is a to-scale 3D model of the living room (three.js from a CDN, so it needs a connection). Same room as the 3D file `living-room.glb`, which is in metres and opens in Blender, SketchUp and most viewers.

- Measured on site: the `MEASURED` object at the top of the script, in inches
- Estimated from photo perspective: `EST` (ceiling height, blind positions) and the desk, chair and decor. The KIVIK couch and chaise, Mirage table and rug use the listed product sizes. The end wall depth and TV niche footprint come from the B1 plan
