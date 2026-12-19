# HackCard RP2350 documentation

Pick a path below — from first upload to custom sketches and factory test.

## Choose your path

| You are… | Start here | Time |
|----------|------------|------|
| **New owner — first upload** | [RP2350 user guide (MkDocs)](https://auratechkick.github.io/HackCard/rp2350/) or [getting-started.md](getting-started.md) | ~20 min |
| **Checking pins & what is missing vs ESP32** | [hardware.md](hardware.md) | ~10 min read |
| **Understanding serial lab vs web UI** | [architecture.md](architecture.md) | ~15 min read |
| **Writing standalone examples** | [EXAMPLES.md](../library/HackCard_RP2350/EXAMPLES.md) + [CUSTOM_DEVELOPMENT.md](CUSTOM_DEVELOPMENT.md) | Ongoing |
| **Authorized use** | [ethics-and-authorized-use.md](ethics-and-authorized-use.md) | Required reading |

## Documentation map

| Topic | Document |
|-------|----------|
| Board package, tools menu, first `help` | [getting-started.md](getting-started.md) |
| Tools menu (duplicate beside sketch) | [../HackCard_RP2350/docs/ARDUINO_SETUP.md](../HackCard_RP2350/docs/ARDUINO_SETUP.md) |
| Pin map, buses, no Wi‑Fi/BLE | [hardware.md](hardware.md) |
| PCB 3D model (STEP) | [../../hardware/HackCard_RP2350/HackCard_RP2350.step](../../hardware/HackCard_RP2350/HackCard_RP2350.step) · [hardware folder](../../hardware/README.md) |
| Serial lab, config headers, vs ESP32 | [architecture.md](architecture.md) |
| Custom sketches & `#include <HackCardRP2350.h>` | [CUSTOM_DEVELOPMENT.md](CUSTOM_DEVELOPMENT.md) |
| Example catalog (41 sketches, including factory reset) | [../library/HackCard_RP2350/EXAMPLES.md](../library/HackCard_RP2350/EXAMPLES.md) |
| Release checklist | [../HackCard_RP2350/RELEASE.md](../HackCard_RP2350/RELEASE.md) |
| Changelog | [../HackCard_RP2350/CHANGELOG.md](../HackCard_RP2350/CHANGELOG.md) |

## Related product

**HackCard ESP32-S3** — Lab Console, Wi‑Fi/BLE labs, Files page, 73 examples: [../../HackCard_ESP32/docs/README.md](../../HackCard_ESP32/docs/README.md)

Many RP2350 **USB HID** and **NFC→PC** examples have ESP32 ports under `HackCard_ESP32/.../library/HackCard/examples/` (use `#include <HackCardUsb.h>` on ESP32).

## Version

Documentation matches firmware **0.1.0** (`HackCard_RP2350/config/board_config.h`).
