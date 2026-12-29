# HackCard ESP32-S3 troubleshooting

Use this page after the board arrives. Official firmware already contains the pin map. You should not need to reverse-engineer I2C pins.

## Required Arduino settings

| Setting | Value |
|---|---|
| Board | **ESP32S3 Dev Module** |
| USB CDC On Boot | **Enabled** |
| USB Mode | **USB-OTG (TinyUSB)** |
| CPU Frequency | 240MHz |
| Flash Mode | QIO 80MHz |
| Flash Size | **4MB (32Mb)** |
| PSRAM | **QSPI PSRAM** |
| Partition Scheme | **Custom partition table** |
| Upload Speed | 921600 |

Chip: **ESP32-S3FH4R2** — 4 MB Quad flash, 2 MB **QSPI** PSRAM.

Full table: [ARDUINO_SETUP.md](ARDUINO_SETUP.md)

## NFC pin map

| Signal | Value |
|---|---|
| SDA | GPIO **8** |
| SCL | GPIO **18** |
| IRQ | GPIO **17** |
| Address | **0x24** |

These values are in `config/board_config.h` and `library/HackCard/src/HackCard_Pins.h`. Official firmware calls `Wire.begin(8, 18)`.

## Boot loop after upload

**Symptom:** Upload succeeds, then the board keeps restarting. Serial may show a reset loop. Wi-Fi AP never appears.

**Fix:**

1. **Tools → PSRAM → QSPI PSRAM**
2. **Tools → Flash Size → 4MB (32Mb)**
3. Upload again
4. If needed, set **Flash Mode → DIO 80MHz**

**OPI PSRAM** is the wrong type for this chip and commonly causes this loop.

## PN532 not detected

**Symptom:** Firmware runs, but NFC read/write fails. Serial shows:

```text
[nfc] ERROR: PN532 not detected
```

**Fix:**

1. Use official HackCard firmware or **File → Examples → HackCard → 02_NFC**
2. Install **Adafruit PN532** and **Adafruit BusIO**
3. Keep the pin map above — do not switch to default ESP32-S3 I2C pins (SCL 9)
4. Open Serial Monitor at **115200**, or Lab Console **Terminal**
5. Healthy line: `[nfc] Ready — PN532 ...`

Hold the tag on the coil on the **back** of the card. HackCard reads and writes external tags. It does not emulate a card to a phone.

## Other first-boot checks

| Symptom | Check |
|---|---|
| No COM port | Data-capable USB-C cable; **USB CDC On Boot: Enabled** |
| Upload fails | Hold BOOT, tap RESET, release BOOT; lower upload speed to 115200 |
| No Wi-Fi SSID | 2.4 GHz scan; read SSID from Serial boot banner |
| Lab Console missing | Join HackCard AP, open `http://192.168.4.1/` |
| HID does nothing | **USB-OTG TinyUSB**; cable to PC; text field focused |

Wi-Fi details: [WIFI_TROUBLESHOOTING.md](WIFI_TROUBLESHOOTING.md)  
Serial details: [SERIAL_AND_LOGGING.md](SERIAL_AND_LOGGING.md)
