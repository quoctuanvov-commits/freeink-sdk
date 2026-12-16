# FreeInk SDK — MoLink SE Dual Screen

Hardware SDK fork (`molink-se-custom` branch) providing the board profile, bus/panel drivers, and hardware abstraction layer for **[CrossPoint Reader — MoLink SE Dual Screen](https://github.com/quoctuanvov-commits/crosspoint-reader-for-MoLink-SE-Dual-Screen)**.

> [!CAUTION]
> **Targets ONLY the MoLink SE Dual Screen (`墨龄 SE 双屏版`).**
> Do **not** build or flash this profile for **MoLink Standard** (single-screen without OLED) or any other e-reader revision.

---

## Hardware Architecture & Schematic Overview

```mermaid
flowchart LR
    MCU["ESP32-S3-N16R8<br/>16 MB Flash · 8 MB OPI PSRAM"]

    subgraph Displays["Dual Displays"]
        EPD["4.26-inch E-Ink (800×480)<br/>SSD1677 · SPI 20 MHz<br/>SCLK=11 MOSI=12 CS=10<br/>DC=9 RST=8 BUSY=7"]
        OLED["Secondary OLED (256×64)<br/>SSD1362 · SPI<br/>SCLK=14 MOSI=13 CS=17<br/>DC=15 RST=16"]
    end

    subgraph Storage["microSD (4-bit SDMMC)"]
        SD["CLK=41 CMD=40<br/>D0=48 D1=47 D2=38 D3=39<br/>TF_PWR=GPIO42 (active-LOW)"]
    end

    subgraph I2CBus["I²C Bus (SDA=5, SCL=6 · 400 kHz)"]
        BQ["BQ25890 (0x6A)<br/>PMIC / Charger<br/>CHRG_OK_H=GPIO18"]
        RTC["PCF8563 / HT8563 (0x51)<br/>Real-Time Clock"]
        IMU["LIS2DH12 (0x18)<br/>Accelerometer (180° flip)"]
        CC["FUSB302B (0x22)<br/>USB-C CC Controller"]
    end

    subgraph Controls["Buttons & USB-C"]
        BTN["Side Keys (active-LOW):<br/>UP=2 · MID/CONFIRM=0 · DOWN=1<br/>POWER=4"]
        USB["USB-C CDC / JTAG<br/>USB Mass Storage (MSC)"]
    end

    MCU --> EPD
    MCU --> OLED
    MCU --> SD
    MCU <--> BQ
    MCU <--> RTC
    MCU <--> IMU
    MCU <--> CC
    BTN --> MCU
    USB <--> MCU
```

### SDK Driver Stack

```text
CrossPoint Firmware ─calls─▶ EInkDisplay (FreeInkDisplay facade)
                                │ owns framebuffer (8 MB PSRAM) + geometry
                                ▼
                          Ssd1677Driver (4.26" 800×480 SSD1677 + lut_metalio_text AA)
                                │
                                ▼
                             EpdBus (SPI 20 MHz, BUSY=7, RST=8, DC=9, CS=10)

  Peripheral HALs wired from BoardConfig::MOLINK_SE:
  ├── SDCardManager ──▶ SdmmcBlockDevice (4-bit SDMMC + GPIO42 active-LOW rail)
  ├── BatteryMonitor ─▶ BQ25890 ADC + GPIO18 CHRG_OK_H
  ├── Rtc / Imu ──────▶ PCF8563 (0x51) + LIS2DH12 (0x18) on I²C (SDA=5, SCL=6)
  ├── InputManager ───▶ UP=2, MID/CONFIRM=0, DOWN=1, POWER=4 (DigitalConfirmDoubleBack)
  ├── PowerManager ───▶ ESP32-S3 deep sleep & GPIO4 wake
  ├── UsbMassStorage ─▶ USB-C microSD drive access
  └── BleKeyboardHost / SecureNet ─▶ BLE HID remotes + wolfSSL TLS 1.3
```

---

## Verified Pinout & Hardware Profile (`BoardConfig::MOLINK_SE`)

| Subsystem | Specification & Verified Pinout |
| :--- | :--- |
| **SoC / Memory** | `ESP32-S3-N16R8`, 16 MB Quad Flash, 8 MB OPI PSRAM (`dio_opi`, `BOARD_HAS_PSRAM`) |
| **Main E-Ink Panel** | `4.26"` `800×480` `SSD1677` (`SCLK=11, MOSI=12, CS=10, DC=9, RST=8, BUSY=7` @ `20 MHz`), 1-pass 4-level text AA (`lut_metalio_text`) |
| **Secondary OLED** | `256×64` `SSD1362` (`OledController::Ssd1362`: `SCLK=14, MOSI=13, CS=17, DC=15, RST=16`) |
| **Buttons** | Active-LOW w/ 10k pull-ups: `UP=GPIO2`, `MID/CONFIRM=GPIO0`, `DOWN=GPIO1`, `POWER=GPIO4` |
| **MicroSD Storage** | 4-bit SDMMC (`FREEINK_SD_SDMMC`): `CLK=41, CMD=40, D0=48, D1=47, D2=38, D3=39, TF_PWR=42` (**active-LOW**) |
| **I²C Bus (`SDA=5, SCL=6`)** | `BQ25890` (`0x6A`, `CHRG_OK_H=GPIO18`), `PCF8563`/`HT8563` (`0x51`), `LIS2DH12` (`0x18`), `FUSB302B` (`0x22`) |
| **Not Present** | `NO_TOUCH`, `NO_FRONTLIGHT`, `NO_AUDIO`, `NO_MIC`, `NO_LEDS` |

See [docs/molink-se-support.md](docs/molink-se-support.md) for detailed bring-up notes (`GPIO42` SD rail reset sequence, `SSD1362` notes, and `Ssd1677Driver` text AA LUTs).

---

## Build Configuration & Capabilities (`molink_se`)

### PlatformIO Config

```ini
board = esp32-s3-devkitc1-n16r8
board_build.mcu = esp32s3
board_build.arduino.memory_type = dio_opi
build_flags =
  -DFREEINK_DEVICE_MOLINK_SE=1
  -DFREEINK_CAP_USB_MSC=1
  -DBOARD_HAS_PSRAM
  -DUSE_BLOCK_DEVICE_INTERFACE=1
  -DEINK_DISPLAY_SINGLE_BUFFER_MODE=1
  -DFREEINK_NET_WOLFSSL=1
```

### Derived Capability Flags

`BoardConfig` derives the following capabilities automatically when `-DFREEINK_DEVICE_MOLINK_SE=1` and `-DBOARD_HAS_PSRAM` are set:

| Flag | Purpose on MoLink SE Dual Screen | State |
| :--- | :--- | :--- |
| `FREEINK_SD_SDMMC` | Native 4-bit SDMMC storage + `GPIO42` active-LOW rail control | **On** |
| `FREEINK_BATTERY_I2C_GAUGE` | `BQ25890` I²C PMIC telemetry + `GPIO18` charge detect | **On** |
| `FREEINK_CAP_RTC` | `PCF8563` / `HT8563` real-time clock over I²C (`0x51`) | **On** |
| `FREEINK_CAP_IMU` | `LIS2DH12` accelerometer (`0x18`) for 180° opposite-hand flip | **On** |
| `FREEINK_FB_PSRAM` | Places main display framebuffer in 8 MB PSRAM (`MALLOC_CAP_SPIRAM`) | **On** |
| `FREEINK_NET_WOLFSSL` | wolfSSL TLS 1.3 stack (`SecureNet`) for HTTPS / Wi-Fi OTA / KOReader sync | **Opt-in (On in `molink_se`)** |
| `FREEINK_CAP_TOUCH` / `FRONTLIGHT` / `AUDIO` | Excluded from binary (`NO_TOUCH`, `NO_FRONTLIGHT`, `NO_AUDIO`) | **Off** |

---

## Key SDK Modules

- **`FreeInkDisplay` (`libs/display/FreeInkDisplay/`)**: Display facade, `Ssd1677Driver`, and `ssd1677MolinkSeConfig()` (`lut_metalio_text` 4-level text AA).
- **`BoardConfig` (`libs/hardware/BoardConfig/`)**: Compile-time `MOLINK_SE` pinout profile and `OledConfig` (`SSD1362` `256×64`).
- **`FreeInkBook` (`libs/book/FreeInkBook/`)**: Freestanding EPUB parser, CSS, hyphenation, justification, and TTF fallback engine (see [docs/freeink-book.md](docs/freeink-book.md)).
- **`FreeInkUI` (`libs/ui/FreeInkUI/`)** & **`Icons` (`libs/assets/Icons/`)**: E-paper UI primitives and 1-bpp Lucide icon tooling (see [docs/freeink-ui.md](docs/freeink-ui.md)).
- **`SecureNet` (`libs/network/SecureNet/`)** & **`BleKeyboardHost` (`libs/network/BleKeyboardHost/`)**: wolfSSL TLS 1.3 HTTP shim and BLE HID page-turner host.
- **`MemoryManager` (`libs/hardware/MemoryManager/`)**: On-demand cache reclaim and internal DRAM / PSRAM heap monitoring.

---

## Repository Layout

```text
libs/
  assets/Icons/              freeink::Icon format + Lucide SVGs
  book/FreeInkBook/          EPUB parser, layout engine, TTF fallback renderer
  display/FreeInkDisplay/    Display facade + SSD1677 driver & MoLink SE LUT config
  hardware/BoardConfig/      MOLINK_SE profile, pinout, and capability gates
  hardware/BatteryMonitor/   BQ25890 fuel gauge & USB charge telemetry
  hardware/Imu/              LIS2DH12 accelerometer (180° opposite-hand flip)
  hardware/InputManager/     Side-key & Power button handling
  hardware/PowerManager/     ESP32-S3 deep sleep & wakeup management
  hardware/Rtc/              PCF8563/HT8563 I²C real-time clock
  hardware/SDCardManager/    4-bit SDMMC storage + active-LOW TF_PWR rail reset
  hardware/UsbMassStorage/   USB-C MSC drive support
  network/BleKeyboardHost/   BLE HID page-turner host
  network/SecureNet/         wolfSSL TLS 1.3 client & HTTP shim
  ui/FreeInkUI/              Optional immediate-mode e-paper UI primitives
```

---

## Credits & License

- Forked from **[Free-Ink/freeink-sdk](https://github.com/Free-Ink/freeink-sdk)**, derived from the **OpenX4 E-Paper Community SDK** (`open-x4-epaper/community-sdk`).
- Distributed under the **MIT License** ([LICENSE](LICENSE)); upstream attributions are preserved in [NOTICE](NOTICE).
- **Unofficial community project** — not affiliated with or endorsed by MoLink (MoLing) Project.
