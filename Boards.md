# Boards

The boards the project targets, what each carries, and where each stands. Facts are from the vendors' pages, read on 17 October 2026; sources at the end.

## The Waveshare 2.8" siblings

Three boards share one panel, one touch controller and one shape, and differ in the chip behind them. From Waveshare's ESP32 LCD comparison table:

| Board | SoC | PSRAM | Flash | Display | Touch | IMU | RTC | TF | Speaker | Mic | Battery | Standing |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ESP32-C5-Touch-LCD-2.8 | ESP32-C5HR8, RISC-V | 8 MB | 32 MB | ST7789, SPI, 240x320 | CST3530 | yes | yes | yes | yes | yes | yes | Firmware boots and reports; the board is on the bench. |
| ESP32-C6-Touch-LCD-2.8 | ESP32-C6, RISC-V | none | 16 MB | ST7789, SPI, 240x320 | CST3530 | yes | yes | yes | yes | yes | yes | Planned. |
| ESP32-S3-Touch-LCD-2.8 | ESP32-S3R8, Xtensa | 8 MB | 16 MB | ST7789, SPI, 240x320 | CST3530 | yes | yes | yes | yes | no | yes | Planned. |

All three list I2C, UART and an SH1.0 12-pin header as peripheral interfaces.

What the differences mean for the companion:

- The C5 has 2.4 and 5 GHz Wi-Fi; the C6 is 2.4 GHz only.
- The C6 has no PSRAM, so album art is decoded differently there, or not at all: the capabilities record says which.
- The S3 has no microphone, so voice features cannot exist on it.
- The S3 is Xtensa where the C5 and C6 are RISC-V: a different Rust target and toolchain, which is why each firmware crate pins its own.

## Waveshare ESP32-C5-Touch-LCD-2.8

The first board, from Waveshare's product page:

| Part | What |
| --- | --- |
| Module | ESP32-C5-WROOM-1: RISC-V 32-bit up to 240 MHz, 384 KB SRAM, 8 MB PSRAM, 32 MB flash |
| Radio | 2.4 and 5 GHz Wi-Fi, Bluetooth 5 (LE), IEEE 802.15.4 |
| Display | 2.8" IPS, 240x320, 262K colours, 4-wire SPI, ST7789 |
| Touch | Capacitive, CST3530, I2C with interrupt |
| Audio | ES8311 codec, NS4150B amplifier, onboard microphone, MX1.25 speaker header; an 8 ohm 2 W speaker is in the box |
| Sensors | QMI8658 six-axis IMU, SHTC3 temperature and humidity |
| RTC | PCF85063, SH1.0 RTC battery header |
| Power | ETA6098 charger, MX1.25 3.7 V Li battery header, power on/off chip, BAT power button |
| IO expander | CH32V003 |
| Storage | TF slot, up to 64 GB |
| Connectors | UART header, I2C header, SH1.0 12-pin, expansion IO pads, USB-C (full-speed USB) |
| Buttons | RESET, BOOT (usable as a general-purpose button) |
| In the box | SH1.0 12-pin cable, two SH1.0 4-pin cables, the speaker, optionally a 1000 mAh battery |

The pin map, the role of the CH32V003 on the display and touch lines, and the bus the external I2C header shares are taken from the schematic as the bring-up reaches each; this page gains them then.

## The Raspberry Pi panel it descends from

Waveshare SKU 27579, the panel rpi-waveshare28 drives on a Raspberry Pi: ST7789V (ST7789T3) over 4-wire SPI, 240(H) x 320(V) native portrait; Hynitron CST328 capacitive touch over I2C at 0x1A; no MISO on either connector. The same display controller family as the ESP32 boards; a different touch controller, which is why the CST3530 gets a driver of its own.

## Other boards

Any vendor's ESP32 display board is in scope after the three siblings, SPI panels before QSPI, RGB and MIPI. A board joins as one crate under `firmware/`; a controller chip it carries that the project has not met joins as one crate under `drivers/`. The repository's `firmware/README.md` and `drivers/README.md` say what each crate must contain.

## Sources

- Waveshare, ESP32-C5-Touch-LCD-2.8 product page: https://www.waveshare.com/product/esp32-related/displays/lcd-spi-qspi/esp32-c5-touch-lcd-2.8.htm
- Waveshare wiki, ESP32-C5-Touch-LCD-2.8: http://docs.waveshare.com/ESP32-C5-Touch-LCD-2.8
- Espressif, ESP32-C6 product page (2.4 GHz Wi-Fi 6): https://www.espressif.com/en/products/socs/esp32-c6
- rpi-waveshare28, Hardware: https://github.com/foonerd/rpi-waveshare28
