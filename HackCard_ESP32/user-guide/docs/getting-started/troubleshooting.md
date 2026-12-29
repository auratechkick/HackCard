# Troubleshooting

Use this page if flash, boot, or NFC does not match the getting-started steps. Official firmware already contains the HackCard pin map.

---

## Correct Arduino settings

HackCard ESP32-S3 uses **ESP32-S3FH4R2**: **4 MB Quad flash** and **2 MB QSPI PSRAM**.

| Setting | Value |
|---------|--------|
| Board | **ESP32S3 Dev Module** |
| USB CDC On Boot | **Enabled** |
| USB Mode | **USB-OTG (TinyUSB)** |
| CPU Frequency | 240MHz |
| Flash Mode | QIO 80MHz |
| Flash Size | **4MB (32Mb)** |
| PSRAM | **QSPI PSRAM** |
| Partition Scheme | **Custom partition table** |
| Upload Speed | 921600 (or 115200 if upload is unstable) |

!!! warning "Use QSPI PSRAM"
    **Tools → PSRAM → QSPI PSRAM**.  
    **OPI PSRAM** is for 8 MB octal-PSRAM chips. On this board it commonly causes a boot loop after upload.

Full first-upload steps: [Install tools & connect USB](first-setup.md).

---

## NFC pins (no probing needed)

| Signal | GPIO / value |
|--------|----------------|
| PN532 SDA | **8** |
| PN532 SCL | **18** |
| PN532 IRQ | **17** |
| I2C address | **0x24** |

Firmware starts I2C on GPIO **8 / 18**. A generic PN532 example often uses default ESP32-S3 SCL **GPIO 9**, so the reader is not detected.

Pin map: [Pin mapping](../hardware/pin-mapping.md).

---

## Boot loop after upload

Upload finishes, then the board keeps restarting. The HackCard Wi-Fi network never appears.

1. Set **PSRAM → QSPI PSRAM**
2. Set **Flash Size → 4MB (32Mb)**
3. Confirm **Board → ESP32S3 Dev Module**
4. Upload again
5. If the loop continues, set **Flash Mode → DIO 80MHz** and upload again

---

## PN532 not detected

Firmware is running, but NFC read/write does nothing. Serial Monitor at **115200** shows:

```text
[nfc] ERROR: PN532 not detected
```

1. Flash official `HackCard_ESP32.ino`, or a **HackCard → 02_NFC** example
2. Install **Adafruit PN532** and **Adafruit BusIO**
3. Keep SDA **8** / SCL **18**
4. Check Serial Monitor or Lab Console **Terminal**
5. Healthy line: `[nfc] Ready — PN532 ...`

Hold the tag on the NFC coil on the **back** of the board.

HackCard is a **reader/writer**. A phone cannot tap the board as if it were a contactless card.

---

## Other quick checks

| Symptom | Check |
|---------|--------|
| No COM port | Data cable; driver; **USB CDC On Boot: Enabled** |
| Upload fails | Hold **BOOT**, tap **RESET**, release BOOT; lower upload speed |
| Wi-Fi SSID missing | 2.4 GHz scan; read SSID from Serial banner |
| Old UI after update | Reflash firmware — UI is embedded, not on SD |
| HID does nothing | **USB-OTG TinyUSB**; cable to PC; text field focused |
| Export buttons grey | Insert FAT32 SD; wait for **Full Mode** on dashboard |

---

## Next step

→ [Flash firmware](first-program.md)  
→ [Pin mapping](../hardware/pin-mapping.md)
