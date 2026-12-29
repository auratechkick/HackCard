# HackCard Arduino Setup

HackCard ESP32-S3 uses **ESP32-S3FH4R2**: **4 MB Quad SPI flash** and **2 MB Quad SPI (QSPI) PSRAM**.

In Arduino IDE, set **Tools → PSRAM → QSPI PSRAM**.  
**OPI PSRAM** is for 8 MB octal-PSRAM chips and will boot-loop this board.

## Board settings

Open **Arduino IDE → Tools** and use:

| Setting | Value |
|---|---|
| Board | ESP32S3 Dev Module |
| USB CDC On Boot | **Enabled** (composite serial + HID; use web terminal if serial is quiet) |
| USB Mode | **USB-OTG (TinyUSB)** — required for HID keyboard |
| CPU Frequency | 240MHz |
| Flash Mode | QIO 80MHz (use **DIO 80MHz** if boot stays unstable) |
| Flash Size | 4MB (32Mb) |
| PSRAM | **QSPI PSRAM** |
| Partition Scheme | Custom partition table |
| Upload Speed | 921600 |

Open this sketch from the repo:

```text
HackCard_ESP32/HackCard_ESP32/HackCard_ESP32.ino
```

## Custom partition table

This project includes `partitions.csv` in the sketch folder:

- ~3 MB application firmware (Huge APP)
- ~960 KB LittleFS for no-SD fallback

In Arduino IDE 2.x:

1. Open the `HackCard_ESP32` sketch folder
2. Set **Partition Scheme** to **Custom partition table**
3. Arduino should pick up `partitions.csv` automatically from the sketch directory

If your core version names the option differently, choose the closest **Huge APP (3MB No OTA / 1MB LittleFS)** scheme.

## Libraries

Install via **Tools → Manage Libraries**:

| Library | Purpose |
|---|---|
| Adafruit NeoPixel | 12-LED ring + WiFi RGB |
| ArduinoJson | Config load/save |
| Adafruit PN532 | NFC tag reading |
| Adafruit BusIO | Required by PN532 library |

## NFC pins (already set in firmware)

You do **not** need to probe the board for I2C pins. Official firmware and the HackCard library use:

| Signal | GPIO / value |
|---|---|
| PN532 SDA | **8** |
| PN532 SCL | **18** |
| PN532 IRQ | **17** |
| I2C address | **0x24** |

Firmware starts I2C with `Wire.begin(8, 18)`.  
A generic PN532 example often uses the ESP32-S3 default **SCL = GPIO 9**, so the reader will not be detected.

Pin map: [`config/board_config.h`](../config/board_config.h) · [`library/HackCard/src/HackCard_Pins.h`](../library/HackCard/src/HackCard_Pins.h)

## Personal info

Edit `config/user_config.h`:

- Your name, email, website
- AP SSID and password
- Buzzer and LED defaults

No SD card is required for Phase 0.

## Upload

1. Connect HackCard by USB-C
2. Select the correct COM port
3. Upload
4. Open Serial Monitor at **115200 baud**
5. Press RESET if needed

Healthy NFC boot line:

```text
[nfc] Ready — PN532 ...
```

## Flash vs Full Mode

| Mode | When | Storage |
|---|---|---|
| Flash Mode | No SD inserted | LittleFS + compiled defaults |
| Full Mode | SD inserted | SD preferred, auto folder setup |

## Troubleshooting

### Board uploads, then reboots in a loop

1. Set **PSRAM → QSPI PSRAM**
2. Keep **Flash Size → 4MB (32Mb)**
3. If it still loops, set **Flash Mode → DIO 80MHz** and upload again
4. Confirm the board is **ESP32S3 Dev Module**, not a classic ESP32 board

Wrong PSRAM type is the usual cause. **OPI PSRAM** does not match ESP32-S3FH4R2.

### PN532 not detected / NFC read-write does nothing

1. Flash official HackCard firmware or a HackCard NFC example, not a generic PN532 sketch
2. Confirm **Adafruit PN532** and **Adafruit BusIO** are installed
3. Serial Monitor **115200**: look for `[nfc] Ready` or `[nfc] ERROR: PN532 not detected`
4. Lab Console **Terminal** shows the same boot log
5. Hold the tag on the **NFC coil on the back** of the board

PN532 is a **reader/writer**. A phone cannot tap HackCard as if the board were a contactless card.

### Wrong LED colors

In `config/board_config.h`, change:

```cpp
#define RGB_USE_GRB  1   // try 0 if red/green are swapped
```

### SD not detected

- Check SD is FAT32
- Open Lab Console **Files** to see whether the card mounted
- Verify GPIO 10/11/12/13 (CS/MOSI/CLK/MISO)

### Web page not loading

- Connect to AP from `user_config.h`
- Open `http://192.168.4.1`
- Check serial log for `Status dashboard online`

### Upload fails

- Hold BOOT, press RESET, release RESET, release BOOT (download mode)
- Lower upload speed to 115200

More: [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
