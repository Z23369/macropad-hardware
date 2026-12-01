# Macropad hardware

A two-layer KiCad PCB for a six-key macropad built around a Raspberry Pi Pico 2 WH. It has six Cherry MX switches, a rotary encoder with a push switch, and a 128 × 32 OLED. The v1.0 PCB was fabricated, assembled by hand, and tested.

![Assembled Macropad v1.0 with six off-white keycap bases, a rotary knob, and a powered OLED](docs/images/macropad-v1-powered.webp)

[KiCad project](hardware/board/) · [Schematic](docs/pcb-schematic.svg) · [Fabrication Gerbers](hardware/Board_v1.0_Gerbers.zip) · [Bill of materials](#bill-of-materials)

## Design files

Clone or download the repository and open `hardware/board/board.kicad_pro` in KiCad 10. The encoder symbol and footprint are included alongside the project. Install KiCad’s standard libraries for the remaining symbols and footprints. Use the [Gerber and drill archive](hardware/Board_v1.0_Gerbers.zip) to order the v1.0 PCB.

![KiCad layout of the Macropad PCB showing the Pico footprint on the left and the OLED header, encoder, and switch footprints on the right](docs/images/pcb-layout.png)

From left to right, the top row is **SW1, SW3, SW5** and the bottom row is **SW2, SW4, SW6**. The OLED connector is **J1** and the rotary encoder is **S1**. [3D PCB render](docs/images/pcb-3d.webp)

## Bill of materials

Quantities are for one assembled v1.0 board.

| Qty | Part | Assembly details |
| ---: | --- | --- |
| 1 | Custom Macropad v1.0 PCB | Two-layer board. [Fabrication Gerbers](hardware/Board_v1.0_Gerbers.zip) |
| 1 | Raspberry Pi Pico 2 WH, `SC1634` | Pico 2 W with pre-soldered headers, installed at `A1`. |
| 2 | 1 × 20 female socket headers, 2.54 mm | One [Adafruit 5583 kit](https://www.adafruit.com/product/5583) provides both strips for the removable Pico. |
| 6 | Cherry MX2A Brown, `MX2A-G1NW` | Mechanical switches `SW1`–`SW6`. |
| 6 | Off-white keycap bases from [Adafruit 5039](https://www.adafruit.com/product/5039) | The kit includes removable clear tops for paper labels. The photo shows the six installed bases with the tops removed. |
| 1 | Bourns `PEC11R-4215F-S0024` | Rotary encoder with push switch at `S1`. [Datasheet](https://www.bourns.com/docs/Product-Datasheets/PEC11R.pdf) |
| 1 | [Adafruit 5093](https://www.adafruit.com/product/5093) | Slim rubber knob for the encoder. |
| 1 | [Adafruit 4440](https://www.adafruit.com/product/4440) | 0.91-inch 128 × 32 I²C OLED breakout. |
| 1 | [Adafruit 4209](https://www.adafruit.com/product/4209) | Four-pin STEMMA QT cable with male leads for the OLED. |
| 1 | Sullins `PPPC041LFBN-RC` | 1 × 4 female socket, 2.54 mm pitch, at `J1`. |
| 4 sets | 15 mm OLED standoffs and matching screws | Use hardware that fits the OLED and the PCB’s 2.5 mm clearance holes. |

## Wiring and assembly

![Pico 2 WH wiring overview showing the switch, encoder, and OLED signals](docs/macropad-wiring-overview.svg)

| Function | Pico GPIO |
| --- | --- |
| SW1–SW6 | GP0–GP5, respectively |
| Encoder A / B | GP6 / GP7 |
| Encoder push button | GP8 |
| OLED SDA / SCL | GP16 / GP17 |

The OLED socket `J1` carries **GND, 3V3, SDA, SCL** on pins 1–4. Check the display pin labels and cable wiring before powering the board. Route the cable so the display and its standoffs clear the header and wires.

Solder the Pico socket strips, OLED socket, switches, and encoder. Check the solder joints and test for a short between 3V3 and GND before installing and powering the Pico. [Assembly photo with the OLED off](docs/images/macropad-v1.webp)

## License

The original hardware design and fabrication files are available under [CERN-OHL-P-2.0](LICENSE). The included Digi-Key library files retain their upstream terms. [Hardware notice and third-party attribution](NOTICE.md)
