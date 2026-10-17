# Building

Two toolchains, because two kinds of crate.

The host workspace (`core`, `hal`, the drivers as they come) is ordinary Rust on stable, pinned by the root `rust-toolchain.toml`. It builds, tests and documents on any machine with rustup.

Each firmware crate under `firmware/` is a workspace of its own on an ESP-IDF std target. Those targets need nightly Rust with `rust-src` (the standard library is built for the target), the `ldproxy` linker shim, and python3 with esptool 5 for the image. Each crate pins its own channel in its `rust-toolchain.toml`; the first build fetches ESP-IDF and the chip's C toolchain into the crate's `.embuild/`, which takes several minutes and a few gigabytes.

## Prerequisites

```sh
rustup toolchain install 1.98.1                  # the host workspace
rustup toolchain install nightly-2026-10-17 -c rust-src   # the C5 firmware, as its rust-toolchain.toml pins
cargo install ldproxy
pip install esptool
```

## The check

```sh
scripts/check.sh
```

Format, clippy with warnings denied, tests and docs on the host workspace; the scripts under shellcheck; then every firmware crate formatted and built for its device. On a machine without `ldproxy` the check stops at the firmware step and says so; it does not report a pass that never built the product.

## The firmware

```sh
cd firmware/waveshare-esp32-c5-touch-lcd-28
cargo build --release
```

To have the firmware join your network and report its address, give it the credentials at build time; they are compiled into the image:

```sh
WIFI_SSID=yournet WIFI_PASS=yourpass cargo build --release
```

## The image

From the repository root:

```sh
scripts/image.sh firmware/waveshare-esp32-c5-touch-lcd-28
```

Writes into `dist/`: the merged image to flash at 0x0, its three parts (bootloader, partition table, application) and a `SHA256SUMS`. The offsets and flash settings come from the `flasher_args.json` ESP-IDF wrote for that build, so they follow the crate's `sdkconfig.defaults`.

## Flash and watch

```sh
esptool --chip esp32c5 --port /dev/ttyACM0 write-flash 0x0 dist/volumio-esp-companion-waveshare-esp32-c5-touch-lcd-28-0.1.0.bin
```

Then read the log at 115200 on the same port. What the C5 firmware prints today, in order: the chip model and revision as the ROM reports them; the PSRAM detected and the heap sizes; the Wi-Fi band mode set to both bands and read back; a scan with every access point's band, channel, strength and auth (any access point on a channel above 14 is 5 GHz); the connection and address if credentials were built in; then a heartbeat every five seconds with the free heap.

## What each firmware crate's README adds

The stack it was last built with (crate versions, ESP-IDF version, nightly), the board's parts, and the known gaps of that build.
