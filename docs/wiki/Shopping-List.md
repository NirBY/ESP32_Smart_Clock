# Parts and purchase links

Board variants differ. Match the measured hardware in the enclosure guide,
especially the USB-C ESP32 board, speaker mounting pattern and power socket.
Prices, shipping and selected variants have not been verified.

| Quantity | Part | Measured fit / requirement | Verified product URL |
|---|---|---|---|
| 1 | ESP32 30-pin USB-C / CH340C board | PCB 51.6 × 28.2 mm; 53.5 mm including USB | Missing |
| 1 | MAX7219 8×32 matrix, standard 1088-series (1088AB = blue) | 132.1 × 32.1 mm; 17.8 mm wired | [Example: 32×8 4-in-1 module](https://he.aliexpress.com/item/1005009517965382.html) (pick the colour option; the listing does not state 1088AB) |
| 1 (alternative) | MAX7219 8×32 matrix, larger **1588AS** (4 × 38 mm) | 152.2 × 37.9 × 15 mm; 154.7 mm with plug; use the [1588AS enclosure](../../ESP32_Smart_Clock_3D_Design/variant-1588AS/README.md) | [AliExpress 4-in-1 1588AS module](https://he.aliexpress.com/item/1005012983918256.html) (red/green/blue/white options) |
| 1 | NS4168 I2S amplifier | PCB 38.5 × 22.4 mm; wired length 42.4 mm | Missing |
| 1 | Rectangular speaker | 69.7 × 31.2 × 16.6 mm; confirm impedance/power with amp | Missing |
| 1 | AHT20 + BMP280 sensor board | 15 × 15 mm; 7.6 mm wired | [AliExpress AHT20 + BMP280](https://he.aliexpress.com/item/1005007868094906.html) |
| 1 | Snap-in illuminated USB-C 5 V input | Body 12.8 × 5.2 mm, 12.7 mm deep; 15.7 mm spring span | [AliExpress USB-C socket with LED](https://he.aliexpress.com/item/1005010364230519.html) |
| 14 | M3 brass inserts | 2.9 mm long, max OD 4.2 mm | Missing |
| 14 | M3 screws plus required washers | See print guide for location/length | Missing |
| 1 | Regulated 5 V USB supply | 3 A starting point, cable rated for load | Missing |
| As needed | Wires, connectors, white PLA | Approximately 20 cm wires used in prototype | Missing |

Product pages were opened and matched by title on 2026-12-05; seller dimensions,
colour options and stock were not verified. Always compare with the measured
dimensions above before ordering.

- Matched above: the AHT20 + BMP280 sensor, the illuminated USB-C socket and the
  two display modules.
- [AliExpress item 1005010567979964](https://he.aliexpress.com/item/1005010567979964.html)
  is an I2S amplifier titled **MAX98375** (MAX98357-class), **not** the NS4168
  board in the table, so it is not listed as the amplifier.
- The 1088AB / 1088AS / 1588AS names are the bare 8×8 matrix part numbers
  (32 × 32 mm and 38 × 38 mm); the modules above carry four of them on one board.

The previously supplied aliexpress-media image URL is an image, not a product
purchase page. Exact amplifier, ESP32, speaker and insert listings remain needed.
