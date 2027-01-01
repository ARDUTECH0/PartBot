# PartBot assembly checklist
[العربية](Assembly.ar.md) · [Print quantities](README.md) · [Project](https://github.com/ARDUTECH0/PartBot)

For **one three-drawer unit**. Choose either the original controller or the ESP32-C3 SuperMini mount. Quantities below are installed counts, not retail pack sizes. Buy a few spares for fit tests.

## Fasteners

| Location | Specification | Original | C3 |
| --- | --- | ---: | ---: |
| LED front bezel | M2 × 6 mm, low-profile Phillips pan head | 2 | 2 |
| LED cassette | M2 × 10 mm, Phillips pan head | 2 | 2 |
| Original PCB | M2 × 5 mm, Phillips pan head | 2 | — |
| C3 carrier and retainer | M2 × 6 mm, low-profile Phillips head suitable for the printed posts | — | 2 + 2 |
| Rear cover | M3 × 8 mm, hex socket cap head | 4 | 4 |
| **Total** | | **10** | **12** |

**Shopping totals** — Original mount uses 2 each of M2×5, M2×6 and M2×10, plus 4 M3×8. C3 uses 6 M2×6, 2 M2×10 and 4 M3×8. The four cover screws can be reused during an upgrade. The C3 counts include the 2 front screws.

- Measure length under the head. Match the thread to your printed holes. Use a straight-sided head seat rather than a countersunk screw. The two bezel pockets are 1.9 mm deep with 0.7 mm of material underneath. Check the actual head diameter and height against the pockets before ordering in bulk.
- Print [TestBase](Fit-Test/TestBase.stl) and [TestCap](Fit-Test/TestCap.stl) in the same material. Starting profile for the coupon on an A1 with a 0.4 mm nozzle is 0.20 mm first layer, 0.10 mm subsequent layers, 2 walls, no supports. Put the cap openings up with both semicircular marks on the left. From left to right test M2×6, M2×10 and M3×8. The M3 head sits proud. Test M2×5 on the original PCB mount separately.
- Turn by hand until seated. Stop if the plastic splits, the screw spins freely or resistance rises sharply. The coupon does not reproduce every horizontal hole or post.

## Parts and consumables

| Item | Quantity | Selection |
| --- | ---: | --- |
| Printed set | 1 | [Print list](README.md). Allow roughly 500 g black PLA+ and 5 g white light-diffusing PLA for the reference build. Check your slice for changes, inserts and retries. |
| Controller | 1 | Compatible, already programmed original RGB board **or** ESP32-C3 SuperMini with downward pins, USB-C data cable and matching PartBot firmware. Firmware is not included. |
| LED strip | 1 | 5 V WS2812B, 60 LEDs/m, 10 mm bare strip, 200 mm cut at the marked pads, 12 pixels total. |
| LED supply | 1 | Regulated 5 V, 2 A external adapter with a matching rated lead for one strip. Allow up to 0.72 A for 12 pixels alone. Recalculate for extensions. |
| Power pair | 30 cm each | Red +5 V and black GND, 22 AWG stranded copper. |
| Signal pair | 30 cm each | 26 AWG insulated stranded data and ground reference. Measure the route before cutting. |
| Connectors | 1 pair each | SM 2-pin male/female pigtails for power and SM 3-pin male/female for the signal harness. Match pitch and pin order. If using only data and ground on the 3-pin plug, insulate the spare conductor at both ends. |
| Data interface | 1 set if missing | 74AHCT125 or equivalent 3.3 V to 5 V logic buffer with its decoupling capacitor, 330 Ω series resistor near the first DIN, 1000 µF 10 V electrolytic across strip power, observing polarity. Check existing components before adding duplicates. |
| Insulation and retention | 1 set | 25 cm each of 2, 3 and 6 mm heat shrink, five 100 mm cable ties, double-sided mounting tape for the rear base, solder and flux. |
| Tools | 1 set | Calipers, small Phillips driver, matching metric hex key, wire cutter and stripper, soldering iron with stand, heat-shrink tool and multimeter. Use a crimper only for unassembled connectors. |

## Assembly sequence

1. Dry-fit the drawers and dividers. Slide the LED strip under the retaining lips, centre it, install two stops, then fit the three diffusers and bezel. See the [stop diagram](Stops.png).
2. Check the rear base position and cable route before applying tape. For a C3, fit the carrier, seat the board pins down with the USB-C port facing the side opening and fit the U-shaped retainer. Confirm clearance with the actual cable. [Mount](C3-assembly.png) · [Pin clearance](C3-pins.png).
3. Disconnect power while wiring. For the C3 prototype with matching firmware, GPIO21 feeds the logic buffer and the buffer feeds the first DIN through 330 Ω. Feed the strip directly from its 5 V supply. Connect the grounds together. If the board is powered from USB, keep the two positive supply rails separate. Never connect 5 V to a GPIO. Check polarity and continuity before powering up.
4. Test at low brightness. Select each drawer in Studio and confirm four pixels light per drawer. Route wires clear of the cover and moving drawers, then fit the rear cover. For an extension, add two alignment keys per joint and recalculate power and cable capacity.

The quantities are based on the project drawings and parts sheet. These are prototype fit targets. The full assembly has not been physically validated with every fastener and board variant.

Electrical references — [Adafruit wiring practices](https://learn.adafruit.com/adafruit-neopixel-uberguide/best-practices) and [power budgeting](https://learn.adafruit.com/adafruit-neopixel-uberguide/powering-neopixels).
