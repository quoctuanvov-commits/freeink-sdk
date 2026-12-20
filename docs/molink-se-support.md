# MoLink SE Dual Screen Board Support

## Overview

This document describes the FreeInk SDK board support profile for the **MoLink SE Dual Screen** (`墨龄 SE 双屏版`, `FREEINK_DEVICE_MOLINK_SE`), used by [crosspoint-reader-for-MoLink-SE-Dual-Screen](https://github.com/quoctuanvov-commits/crosspoint-reader-for-MoLink-SE-Dual-Screen).

> **Important compatibility note:** This profile targets **only** the **MoLink SE Dual Screen** (`ESP32-S3-N16R8` + `4.26"` `SSD1677` + `256×64` `SSD1362` OLED). Do **not** build or flash it for **MoLink Standard** (single-screen without OLED) or other board revisions.

## Hardware Specifications (`BoardConfig::MOLINK_SE`)

| Subsystem | Specification / Pinout |
|---|---|
| **SoC / Memory** | `ESP32-S3-N16R8`, 16 MB Quad Flash, 8 MB OPI PSRAM (`dio_opi`, `BOARD_HAS_PSRAM`) |
| **Main E-Ink Panel** | `4.26"` `800×480`, `SSD1677` controller, B/W + 4-table balanced 1-pass text AA (`TextPagePolicy`, `kTextSsd1677*`) |
| **Main Display SPI** | `SCLK=GPIO11`, `MOSI=GPIO12`, `CS=GPIO10`, `DC=GPIO9`, `RST=GPIO8`, `BUSY=GPIO7` @ `20 MHz` |
| **Secondary OLED** | `256×64` `SSD1362` (`OledController::Ssd1362`): `SCLK=GPIO14`, `MOSI=GPIO13`, `CS=GPIO17`, `DC=GPIO15`, `RST=GPIO16` |
| **MicroSD Card** | 4-bit native SDMMC (`FREEINK_SD_SDMMC`): `CLK=GPIO41`, `CMD=GPIO40`, `D0=GPIO48`, `D1=GPIO47`, `D2=GPIO38`, `D3=GPIO39`, `TF_PWR=GPIO42` (**active-LOW**) |
| **Buttons** | Active-LOW (`InputStyle::DigitalConfirmDoubleBack`): `UP=GPIO2`, `MID/CONFIRM=GPIO0`, `DOWN=GPIO1`, `POWER=GPIO4` |
| **I²C Bus** | `SDA=GPIO5`, `SCL=GPIO6` (`400 kHz`):<br>• `BQ25890` charger/PMIC (`0x6A`), charge status `CHRG_OK_H=GPIO18` (active-HIGH)<br>• `PCF8563`/`HT8563` RTC (`0x51`)<br>• `LIS2DH12` 3-axis accelerometer (`0x18`, used for 180° opposite-hand portrait flip)<br>• `FUSB302B` USB-C CC controller (`0x22`) |
| **Unsupported Peripherals** | `NO_TOUCH`, `NO_FRONTLIGHT`, `NO_AUDIO`, `NO_MIC`, `NO_LEDS` |

## SDK & Driver Notes

- **SD Card Power Rail (`GPIO42` active-LOW)**: MicroSD power is enabled when `GPIO42` is driven LOW. `SdmmcBlockDevice` resets `GPIO42`, briefly drains the switched rail (`GPIO42=HIGH` with SD lines LOW for 80 ms), then drives it LOW before mounting 4-bit SDMMC.
- **Main Panel Text AA (`Ssd1677Driver`)**: `ssd1677MolinkSeConfig()` enables the 4-table balanced one-pass text AA pipeline (`Normal` / `First` / `Periodic` / `Clean` via `TextPagePolicy`, 19 frames, `+18 / +4 / 0 / -18` net drive) for faster turns, cleaner whites, and crisp anti-aliased edges without two-pass white-erase pitting.
- **Secondary OLED (`OledConfig`)**: `BoardConfig::MOLINK_SE` configures `OledController::Ssd1362` (`256×64`), using `0xA4` for normal RAM display (`0xA6` disables pixel output on `SSD1362`).

## Required Build Flags

```ini
board = esp32-s3-devkitc1-n16r8
board_build.mcu = esp32s3
board_build.arduino.memory_type = dio_opi
build_flags =
  -DFREEINK_DEVICE_MOLINK_SE=1
  -DFREEINK_CAP_USB_MSC=1
  -DBOARD_HAS_PSRAM
  -DUSE_BLOCK_DEVICE_INTERFACE=1
```

> **Disclaimer:** Unofficial community hardware profile; not affiliated with or endorsed by MoLink (MoLing) Project.
