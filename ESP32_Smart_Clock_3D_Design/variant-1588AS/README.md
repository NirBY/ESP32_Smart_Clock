# 1588AS display variant

Enclosure for the larger **1588AS** 4-in-1 MAX7219 display (4 x 38 mm matrices) instead of the
standard 132 mm module. Everything else (ESP32, amplifier, speaker, sensor, power USB-C,
firmware) is the same as the main design in the parent folder.

| Display module (measured) | |
|---|---|
| Length | 152.2 mm (154.7 mm including the connector on one end) |
| Width | 37.9 mm |
| Height | 15 mm |

Module source (example listings, check the dimensions before ordering):
[1588AS 4-in-1 module](https://he.aliexpress.com/item/1005012983918256.html); the standard
1088-series module it replaces is an [8x32 4-in-1 module](https://he.aliexpress.com/item/1005009517965382.html).

## Files (`stl/`)
- `body.stl` - new front shell, display recess 153.2 x 38.9 mm
- `lid.stl` - new rear lid
- `sensor_cage.stl` - **identical to the main design** (byte-for-byte copy)

## Size
Outer case 162.7 x 60 x 49.7 mm (main design: 158 x 60 x 49.7 mm).
- The case is symmetric: 2.5 mm connector room at **both** ends, so the module can be fitted
  either way round (works with the firmware "rotate 180" option).
- Width stays 60 mm: the lid screw bosses at the bottom edge need that margin from the display.
- Outer corner radius is 10 mm (main design 16 mm) and the display corner stops are 8 mm high (as in the main design).
  The display connector sits at the centre of the short edge and stands about 25 mm above the display front (total 25 mm with plug and wire), so it clears the corner stops and the speaker (30.6 mm) by about 5 mm.

## Rebuild
`clock_1588as.scad` is the source (`-D part="body"`, `"lid"`). The existing 3MF print profile was
made for the main design; re-slice these parts with the same settings (0.15 mm layers,
3 walls, 20% gyroid, white PLA) before printing.

Status: geometry checked (closed single solids, display / ESP / amplifier / speaker volumes
do not intersect the shell). Not yet test-printed.
