# Volumio ESP Companion

Now playing, transport, volume and album art on an ESP32 touch panel, talking to a Volumio player over the network. Firmware written in Rust for the family of ESP32 display boards: the pages, the player state and the Volumio client are written once and know nothing of the board; a board contributes its pins, its bring-up and a record of what it has; a controller chip has one driver however many vendors solder it down.

It grows out of [rpi-waveshare28](https://github.com/foonerd/rpi-waveshare28), the Raspberry Pi runtime for the Waveshare 2.8" SPI LCD. Peter of [PIXIS](https://github.com/PIXISREPO/VOLUMIO-4-TOUCH), who tested that runtime on the PIXIS CB-1, asked for the same on the Waveshare ESP32-C5-Touch-LCD-2.8 and sent the first board. Thank you, Peter.

**Where the project stands.** Pre-alpha. The toolchain is proven for the ESP32-C5: the firmware for the Waveshare ESP32-C5-Touch-LCD-2.8 builds std Rust on ESP-IDF v5.5.6 and, on boot, reports the chip, the PSRAM, a dual-band Wi-Fi scan and a connection. Nothing draws on a panel yet. There is nothing to install; there is something to build and flash, and [[Building]] says how.

## Start here

| Page | What it is for |
| --- | --- |
| [[Boards]] | The boards the project targets, what each carries, and where each stands. |
| [[Building]] | The toolchain, the build, the image and the flash command. |

## How it is put together

| Layer | Where | Holds |
| --- | --- | --- |
| core | `core/` | The pages, the drawing surface, the player state model and the Volumio protocol types. No operating system, no chip, no vendor. |
| hal | `hal/` | The contract between the shared code and a device: the traits the core and the runtime talk to, and the capabilities record a firmware fills in. |
| drivers | `drivers/<chip>/` | One crate per controller chip, over embedded-hal, used by every board that carries the chip. |
| runtime | `runtime/` | The application: the loop that ties touch, state, pages and display together, the Volumio client, the art. Portable; it runs on a desktop too. |
| platform | `platform/esp-idf/` | What every ESP board shares: Wi-Fi and provisioning, the configuration store, finding the player on the network, the HTTP client. |
| firmware | `firmware/<vendor>-<model>/` | The device. One crate per board, with its own target, toolchain and chip configuration; its build is the image you flash. |
| sim | `sim/` | The runtime on a desktop window, talking to a real player. |

Today `core/` and `hal/` exist as contracts and `firmware/waveshare-esp32-c5-touch-lcd-28/` boots its board; the rest arrives with the port, in the order drivers, runtime, platform, sim.

## Talking to the player

The companion is a client of the player over the LAN, as the Volumio apps are: it finds the player by mDNS (`_Volumio._tcp` on port 3000, as the player advertises itself) or by an address you give it, polls the player's state over its REST interface, and sends transport and volume the same way. Nothing is installed on the player.
