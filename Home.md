# Volumio ESP Companion

Now playing, transport, volume and album art on an ESP32 touch panel, talking to a Volumio player over the network. Firmware written in Rust for the family of ESP32 display boards: the pages, the player state and the Volumio client are written once and know nothing of the board; a board contributes its pins, its bring-up and a record of what it has; a controller chip has one driver however many vendors solder it down.

It grows out of [rpi-waveshare28](https://github.com/foonerd/rpi-waveshare28), the Raspberry Pi runtime for the Waveshare 2.8" SPI LCD. Peter of [PIXIS](https://github.com/PIXISREPO/VOLUMIO-4-TOUCH), who tested that runtime on the PIXIS CB-1, asked for the same on the Waveshare ESP32-C5-Touch-LCD-2.8 and sent the first board. Thank you, Peter.

**Where the project stands.** Pre-alpha. The toolchain is proven for the ESP32-C5: the firmware for the Waveshare ESP32-C5-Touch-LCD-2.8 builds std Rust on ESP-IDF v5.5.6 and, on boot, reports the chip, the PSRAM, a dual-band Wi-Fi scan and a connection. Nothing draws on a panel yet. There is nothing to install; there is something to build and flash, and [[Building]] says how.

## Start here

| Page | What it is for |
| --- | --- |
| [[Connections]] | How the panel meets the player: the network, the optional serial cable, the board's headers. |
| [[Boards]] | The boards the project targets, what each carries, the pin map, and where each stands. |
| [[Building]] | The toolchain, the build, the image and the flash command. |

## How it is put together

```mermaid
flowchart LR
    subgraph LAN
        V[Volumio player<br/>REST on :3000, mDNS _Volumio._tcp] <-- Wi-Fi --> B
        subgraph B[ESP32 display board]
            direction TB
            FW[firmware/&lt;vendor&gt;-&lt;model&gt;<br/>pins, bring-up, capabilities] --> RT[runtime<br/>loop, Volumio client, art]
            RT --> C[core<br/>pages, surface, state]
            FW --> D[drivers<br/>touch, expander, codec]
            FW --> P[platform/esp-idf<br/>Wi-Fi, NVS, mDNS, HTTP]
            C -- DrawTarget --> LCD[(panel)]
            D -- hal::Touch --> RT
        end
    end
```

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

```mermaid
flowchart TB
    core[core · no_std · pages, surface, state, protocol types]
    hal[hal · no_std · traits + capabilities]
    drivers[drivers/&lt;chip&gt; · no_std · embedded-hal]
    runtime[runtime · std, portable · the application]
    platform[platform/esp-idf · std + esp-idf-svc]
    firmware[firmware/&lt;vendor&gt;-&lt;model&gt; · the device, the image]
    sim[sim · the runtime on a desktop window]

    core --> hal
    runtime --> core
    runtime --> hal
    drivers --> hal
    platform --> hal
    firmware --> runtime
    firmware --> drivers
    firmware --> platform
    sim --> runtime
```

Arrows read "depends on". Nothing above `runtime` knows ESP-IDF; nothing in `core` or `hal` knows std.

## Talking to the player

![The player and the panel on one network](images/connections/network.png)

The companion is a client of the player over the LAN, as the Volumio apps are: it finds the player by mDNS (`_Volumio._tcp` on port 3000, as the player advertises itself) or by an address you give it, polls the player's state over its REST interface, and sends transport and volume the same way. Nothing is installed on the player. [[Connections]] has the detail and the one cable you might run.
