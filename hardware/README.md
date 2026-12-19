# HackCard PCB 3D models (STEP)

Mechanical CAD for both HackCard boards. Open these files in FreeCAD, Fusion 360, SolidWorks, KiCad 3D viewer, or any STEP-capable CAD tool.

| Board | STEP file | Download |
|-------|-----------|----------|
| **HackCard ESP32-S3** | [`HackCard_ESP32/HackCard_ESP32.step`](HackCard_ESP32/HackCard_ESP32.step) | [Download ESP32 STEP](https://github.com/auratechkick/HackCard/raw/main/hardware/HackCard_ESP32/HackCard_ESP32.step) |
| **HackCard RP2350** | [`HackCard_RP2350/HackCard_RP2350.step`](HackCard_RP2350/HackCard_RP2350.step) | [Download RP2350 STEP](https://github.com/auratechkick/HackCard/raw/main/hardware/HackCard_RP2350/HackCard_RP2350.step) |

Both models were exported from **EasyEDA Pro** (Open CASCADE STEP).

## How to open

1. Clone or download this repository, or use the download links above.
2. Import the `.step` file into your CAD or enclosure design tool.
3. Use the pin maps when placing connectors and keep-outs:
   - ESP32: [pin mapping](https://auratechkick.github.io/HackCard/esp32/hardware/pin-mapping/) · [hardware.md](../HackCard_ESP32/docs/hardware.md)
   - RP2350: [pin mapping](https://auratechkick.github.io/HackCard/rp2350/hardware/pin-mapping/) · [hardware.md](../HackCard_RP2350/docs/hardware.md)

These files describe the **PCB assembly outline and components**. They are not firmware.

## License

Firmware and documentation in this repository are MIT. Hardware CAD is published here so makers can design enclosures, stands, and fixtures. Check with the board vendor if you need manufacturing rights beyond personal or educational use.
