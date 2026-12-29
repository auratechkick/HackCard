---
name: ESP32-S3 setup help
about: Boot loop, NFC not detected, upload, or first-flash questions
title: "[ESP32-S3] "
labels: []
---

Please fill this in so we can help without asking you to probe the board.

## Board

- Board: HackCard ESP32-S3
- Firmware / repo version:
- Arduino IDE version:
- ESP32 core version:

## Arduino Tools settings used

- Board:
- USB CDC On Boot:
- USB Mode:
- Flash Size:
- Flash Mode:
- PSRAM: (must be **QSPI PSRAM** on HackCard ESP32-S3)
- Partition Scheme:

## What happened

- [ ] Upload failed
- [ ] Upload succeeded, then boot loop
- [ ] Firmware runs, PN532 not detected
- [ ] NFC chip ready, tag not reading
- [ ] Other

## Serial log

Paste Serial Monitor output at **115200** baud, including the first boot lines and any `[nfc]` line.

```text

```

## Already checked

Correct settings and NFC pins: https://github.com/auratechkick/HackCard/blob/main/HackCard_ESP32/HackCard_ESP32/docs/TROUBLESHOOTING.md

- PN532 SDA = GPIO 8
- PN532 SCL = GPIO 18
- PN532 IRQ = GPIO 17
- I2C address = 0x24
