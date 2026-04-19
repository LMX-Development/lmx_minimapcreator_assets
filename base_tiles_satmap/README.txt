Oulsen Satmap tiles go here.

Expected file names (six total):
  minimap_sea_0_0.png
  minimap_sea_0_1.png
  minimap_sea_1_0.png
  minimap_sea_1_1.png
  minimap_sea_2_0.png
  minimap_sea_2_1.png

How to get the tiles:
  1. Download the Oulsen Satmap repo from https://github.com/Oulsen/oulsen_satmap
     (repo is MIT-licensed, archived Nov 2025 but still available).
  2. Inside the repo you'll find YTD files in the grid/ or nogrid/ folder.
  3. Open each minimap_sea_R_C.ytd in CodeWalker (free from dexyfex/CodeWalker),
     extract the embedded texture, save it as the matching PNG filename above.
  4. Drop all six PNGs into THIS folder (base_tiles_satmap/).
  5. Restart the resource.
  6. In the editor, switch to "Oulsen Satmap" from the tile-set dropdown.

The satmap has zone names and street labels baked into the artwork. The editor
auto-detects this (bakedLabels flag in Config.TileSets) and switches to modify
mode when you select it: hit Q to click-edit any baked label, or use M/B
(mask rectangle / mask brush) + T (text) for finer control.
