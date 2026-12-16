# FreeInk SDK Documentation

Hardware profile and integration reference for the **MoLink SE Dual Screen** (`molink-se-custom` branch).

## Target Hardware

- **[MoLink SE Dual Screen](molink-se-support.md)** — `ESP32-S3-N16R8`, `4.26"` `800×480` `SSD1677` + `256×64` `SSD1362` OLED (`FREEINK_DEVICE_MOLINK_SE`).

## SDK Integration Guides

| Guide | Covers |
|---|---|
| [FreeInkUI](freeink-ui.md) | Immediate-mode UI runtime, components, themes, and input adapters |
| [FreeInkBook](freeink-book.md) | EPUB parsing, layout, fonts, dithering, and caches |
| [ESP-IDF](esp-idf.md) | Using FreeInk display/UI components under ESP-IDF |
| [BLE keyboard host](ble-keyboard-host.md) | Enabling and using BLE HID page-turner remotes |
| [Grayscale capabilities](grayscale-capabilities.md) | Anti-aliasing overlays and LUT behavior |
| [Deferred refresh migration](deferred-refresh-migration.md) | Split refresh interface |
| [MCU portability](consumer-mcu-portability.md) | ESP32-S3 deep sleep, wakeup, and GPIO details |
| [Testing](testing.md) | Local host test suites |

## Provenance & License

- [Display driver reference coverage](display-driver-references.md)
- [Attribution](../NOTICE) and [MIT License](../LICENSE)
