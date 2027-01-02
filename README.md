# Gecko Slide: standalone slideshow firmware for the SES-imagotag V300 tag

Firmware and control page for the SES-imagotag V300 5.9" BWRY GU510, a four-colour (black, white, yellow, red) e-paper shelf tag built around an EFR32FG22. The tag keeps up to 10 pictures in its external flash, shows them as a slideshow and is controlled from a phone or PC over Bluetooth LE with a web page (Web Bluetooth). Fail-safe OTA bootloader, no cloud, no gateway.

> **Links:** [Web Control Page (PWA)](https://steanlab.github.io/gecko-slide/) | [Releases](https://github.com/steanlab/gecko-slide/releases) | [Hackaday.io](https://hackaday.io/project/207941-gecko-slide-open-firmware-for-ses-v300-59-bwry) | [Hackster.io](https://www.hackster.io/steanlab/gecko-slide-open-firmware-for-ses-v300-5-9-bwry-82dd8f)
> Looking for Home Assistant or Zigbee instead of standalone BLE? Check out [thmgpl/imagotag-v300-zigbee](https://github.com/thmgpl/imagotag-v300-zigbee).

<img src="docs/images/gecko-slide-cat.jpg" alt="SES-imagotag V300 (GU510, EDG3-0590A) tag running Gecko Slide firmware" width="100%">

## What it does

- 10 slots of 720 x 256 pixels in the external flash, slideshow with a set interval, order and slot selection, plus panel cleaning cycles every N changes.
- The page converts any picture to the four panel colours (dithering with correction for the panel's dot gain) and uploads it over Bluetooth.
- Own Bluetooth LE link layer on top of Silicon Labs RAIL. The tag advertises as `Gecko-XXXX` only inside an access window (after power-up, after a phone is tapped on the NFC chip, and briefly after a connection). Dangerous commands need a fresh NFC tap.
- NFC: a tap shows the next slide and opens the window. The page can read, back up, write (text, link, Wi-Fi), unlock and restore the NFC chip's memory.
- Fail-safe A/B swap OTA firmware updates directly from the web page with automatic rollback if a trial boot fails.
- Battery monitor (five CR2450 in parallel), panel temperature from the panel's own sensor (chip sensor as fallback) and optional deep sleep (EM2).

https://github.com/user-attachments/assets/186bc194-f564-40d1-857a-5786471e9222

## Related projects

Standalone browser-controlled BWRY e-paper projects for other electronic shelf labels:

| Project | Target tags | SoC | Display | Highlights | Source / Licence |
|---|---|---|---|---|---|
| **gecko-slide** (this repo) | SES-imagotag V300 (`GU510`, `EDG3-0590A`) | Silicon Labs `EFR32FG22` | 5.9" `720 x 256` BWRY | Bare-metal BLE LL on RAIL, 10 slots, A/B OTA, NFC R/W & wake | Open source (`GPL-3.0`) |
| [pin16](https://github.com/steanlab/pin16) | Solum `EL016F5W4C`, `EL016F6W4A`, `EL022F5C4C` | Silicon Labs `EFR32BG22` | 1.6" `200 x 200`, 2.2" `160 x 296` BWRY | Up to 32 compressed slots, OTA, NFC write, OpenDisplay, BTHome | Open source (`GPL-3.0`) |
| [badge437](https://github.com/steanlab/badge437) | Hanshow Nebular Pro `437Q-N` | Telink `TLSR8258` | 4.37" `480 x 176` BWRY | Up to 24 slots, 8-colour dithering, OTA with rollback, OpenDisplay | Binaries & PWA (personal use) |
| [badge154](https://github.com/steanlab/badge154) | Hanshow Nebular `154` (Pro, Plus, `154R-N`) | Telink `TLSR8359` | 1.54" `200 x 200` BWRY | Up to 98 compressed blocks, NFC tap next slide, hardware report | Binaries & `MIT` docs/PWA |

### Other SES-imagotag V300 projects

If you want a smart-home / Home Assistant dashboard over Zigbee instead of a standalone BLE picture frame, take a look at [imagotag-v300-zigbee](https://github.com/thmgpl/imagotag-v300-zigbee) by thmgpl. It runs a Rust Zigbee firmware on the same V300 (GU510) hardware for Zigbee2MQTT and builds on our hardware notes and ZBee437 conventions.

This project also benefited from [imagotag-v300-esp32](https://github.com/thmgpl/imagotag-v300-esp32), an earlier ESP32 adaptation for the RFRTX035B glass whose display SPI pinout notes helped during initial V300 bring-up.

## Repository

| Path | Content |
|---|---|
| `bootloader/sesoid_boot.slcp`, `main.c` | fail-safe A/B swap OTA bootloader (16 KiB at `0x00000`) |
| `firmware/sesoid.slcp`, `main.c`, `app.c` | application project file, start-up, sleep loop, radio set-up (linked at `0x06000`) |
| `ble_ll.c`, `ble_att.c`, `ble_acc.c` | link layer, attribute layer, access window |
| `ble_ctl.c`, `ble_up.c`, `ble_slide.c`, `ble_ota.c` | commands, slot upload and erase, slideshow and settings, OTA staging |
| `ble_panel.c`, `ble_splash.c` | panel driver, boot splash |
| `ble_flash.c`, `ble_nfc.c`, `ble_batt.c`, `ble_sys.c` | external flash, NFC chip, battery, chip helpers |
| `docs/index.html` | the control page (single file, also a PWA) |
| `docs/HARDWARE.md` | everything found out about the tag's hardware: pins, panel protocol, flash map, NFC chip, clocks |
| `docs/FACTORY_TAG.md` | first install on a factory (debug-locked) tag |
| `tools/` | `ble_probe.py` (flash the image and read diagnostics over SWD), `v300_unlock.py` (remove the debug lock), `make_splash.py`, `ll_sim.py` |
| `tests/host/` | host tests of the firmware modules (`acc`, `batt`, `nfc`, `panel`, `slide`, `up`) |
| `.github/workflows/build.yml`, `Dockerfile` | build and release workflow |
| `hardware/` | 3D-printable 5-point pogo-pin fixture for solderless SWD unlocking and flashing |

## Build

GitHub Actions (`.github/workflows/build.yml`) builds with Gecko SDK 4.4.1. Branch pushes publish development artifacts (`v<major>.<minor>.<patch>-dev.<run>`), while version tags (`v*`) create a GitHub Release with `gecko-slide-full-v*.bin` (combined SWD image starting at `0x00000`), `gecko-slide-v*.bin` (OTA application image) and `SHA256SUMS.txt`. No local toolchain is needed.

## Flash

Remove the CR2450 batteries before connecting a 3.3 V CMSIS-DAP debug probe to the SWD pads (either by soldering wires or using the 3D-printable pogo-pin fixture in `hardware/`), then flash the combined image to address `0x00000` with `pyocd`:

    python tools/ble_probe.py --pack ./SiliconLabs.GeckoPlatform_EFR32FG22_DFP.2025.12.1.pack --flash gecko-slide-full-v2.0.0-rc1.bin --watch

For subsequent wireless updates from the control page, use the OTA image `gecko-slide-v*.bin` instead.

A factory tag is debug-locked: follow `docs/FACTORY_TAG.md` first.

## Tests

Host tests in `tests/host/` (`acc_host_test.c`, `batt_host_test.c`, `nfc_host_test.c`, `panel_host_test.cpp`, `slide_host_test.c`, `up_host_test.c`) build and run the firmware modules on a PC, and `tools/ll_sim.py` simulates the BLE link layer under packet loss.

## Status

Slideshow, upload, NFC window, battery and panel update are used on a real tag. The unlock script, fail-safe OTA bootloader and deep sleep (EM2) are release-candidate features being verified on hardware.

## Press & Media

Read more about the Gecko Slide project on [LockerGnome](https://lockergnome.com/gecko-slide-ses-imagotag-v300-bluetooth-epaper-slideshow/) and [Foro 3D](https://foro3d.com/2026/diciembre/siarhei-besarab-convierte-la-etiqueta-ses-imagotag-v300-en-un-marco-de.html)

## Licence

Copyright (c) 2026 Siarhei Besarab (steanlab). Source code, page and documents: GNU GPL version 3 or later, see `LICENSE`. A separate commercial licence is available on request (contact steanlab on GitHub). Builds of this code contain parts of the Silicon Labs Gecko SDK, which keep their own licence (Silicon Labs Master Software License Agreement). The SDK itself is not part of this repository.
