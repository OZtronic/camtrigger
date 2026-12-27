**Language / Język / Sprache:** [Polski](README.md) · **English** · [Deutsch](README.de.md)

# CamTrigger

**Remote control of an action camera from a web panel and your FPV transmitter — over Bluetooth.**
The CamTrigger module connects to the camera over Bluetooth and lets you
control it without touching it: start/stop recording, mode changes, format
settings, sleep and wake-up. On top of that: camera status in the Betaflight
OSD, recording on arming, transmitter control and camera setting presets —
including presets assigned to Betaflight rate profiles.

An **OZtronic** product. Current firmware version: **1.7.37** — the only
version published in this repository.

📄 **Full step-by-step manual:** [instrukcja-krok-po-kroku.pdf](docs/instrukcja-krok-po-kroku.pdf) — from flashing, through camera pairing and Betaflight, to the first flight (in Polish).

🌐 **The same manual as a web page:** [oztronic.github.io/camtrigger/start](https://oztronic.github.io/camtrigger/start/) — numbered step cards with highlighted screenshots and the wiring diagram.

## Supported boards

The same firmware runs on two boards — the panel shows the board next to
the version (e.g. `FW 1.7.37-C3`), and updates are board-aware: a module
sees and installs only the file for **its own** board.

| Board | Status | Update file (panel / OTA) | First flash (USB) |
|---|---|---|---|
| **ESP32-C3 Super Mini** | main board, fully tested | `camtrigger-ota-<version>.bin` | web flasher or `firmware/esptool/camtrigger-full-0x0-<version>.bin` |
| **ESP32-WROOM DevKit** (classic ESP32) | port, live-tested | `camtrigger-wroom-ota-<version>.bin` | web flasher (board picker) or `firmware/esptool/camtrigger-wroom-full-0x0-<version>.bin` |

Key differences:

| | ESP32-C3 Super Mini | ESP32-WROOM DevKit |
|---|---|---|
| MSP wiring | TX = GPIO4, RX = GPIO5 | TX = GPIO16, RX = GPIO17 |
| BOOT button (panel) | GPIO9 | GPIO0 |
| Status LED | on-board RGB LED — states shown as colours | built-in single-colour LED — the same states as blink/pulse rhythms |
| Bluetooth | BLE 5.0 | BLE 4.2 |
| USB | native USB | on-board USB-UART bridge |

⚠️ **Always download the file for YOUR board.** A build for the other
board will not boot on yours. The built-in panel updater protects you
(it only shows your board's file), but flashing the wrong file manually
means flashing again over USB.

## What it does

- pairing with the camera from the web panel (bonding — the pairing is
  stored permanently),
- finds the camera by itself and reconnects after power-up and after
  a dropped link; it also wakes a sleeping camera,
- web panel (PL / EN / DE) with a live camera display: camera model and
  firmware, mode, REC, battery (including charging), card — free space
  and file count, remaining recording time, camera clock and the
  recording format (resolution, frame rate, lens and stabilisation)
  read live from the camera,
- camera clock sync on every connection — files from the camera always
  carry the correct date and time,
- link signal strength indicator (RSSI) on the camera display,
- adjustable Bluetooth power in 8 steps (from -12 dBm to MAX +9 dBm)
  — quieter for the onboard electronics (RC receiver, GPS), stronger
  only when the camera is far away; the setting is stored in the module,
- buttons: Start / Stop, Video / Photo / Multi modes, Sleep / Wake,
  connection self-test,
- changing camera settings from the panel: resolution, frame rate,
  lens and HyperSmooth stabilisation — the panel always shows the value
  read back from the camera, and the pickers only offer combinations
  the camera accepts (compatibility matrix),
- **camera setting presets:** Preset 1 mirrors the current settings of
  the Camera tab — a change in one place changes the other right away,
  and a manual format change on the camera itself is also written into
  Preset 1. Preset 2 is a separate set of settings; edits save by
  themselves, and with a camera connected the module applies it at
  once. Presets survive power loss,
- **presets by Betaflight profile:** assign a preset (or "none") to
  each rate profile (1–4) and the module sets the camera by itself when
  you switch the profile on your transmitter — only with a connected
  camera and never while recording,
- home WiFi network support — the panel is also reachable on your home
  network; in the field, when the saved network is not around, after
  about 15 s the module switches to its own clean AP (the saved network
  stays in memory),
- the WiFi panel turns on only on demand (the BOOT button on the module;
  the module network is named CamTrigger-XXXX, where XXXX is the end of
  the module's MAC address) and turns off after a set idle time — day to
  day the radio works only for the camera; exception: after a firmware
  update the panel turns on by itself once,
- Radio tab: the module's WiFi power (useful when two modules work side
  by side) and your own password for the module network (default
  `camtrigger`),
- a status LED that "talks" to the user: blinking yellow = pair me,
  yellow = waiting for the camera, blue = connecting / command accepted,
  green = connected, red = recording,
- camera status in the Betaflight 2025.12+ OSD (MSP, Custom Message
  1–4 fields): REC and recording time, format data (e.g. "2.7K60 LIN
  WYS"), battery, remaining video time — wired with two signal leads
  (module TX to the RX of a free UART on the flight controller, module
  RX to its TX), configured in the Betaflight tab,
- recording on arming and stop on disarming with an adjustable delay
  (2–60 s), optional camera sleep after the stop, and transmitter
  control: a 2- or 3-position mode switch (with direction invert) and
  a shutter button,
- firmware updates through the web panel (OTA), no cable — also
  straight from GitHub: the panel checks for new versions and installs
  them itself (see Updates).

## Camera status in your goggles

![CamTrigger status in the Betaflight OSD — goggles photo](screenshots/osd-gogle.jpg)

This is what the CamTrigger status looks like in the Betaflight OSD:
REC and recording time, format, battery and remaining video time —
live, without taking your goggles off.

## Updates

The module handles updates by itself: in the panel, on the "Update"
tab, click **"Check for updates"** and **"Install"** — the module
downloads the file from this repository and flashes it on its own, and
the camera pairing is kept. The module shows and installs only the file
for its own board. If a download fails, the module retries by itself,
and the install run is recorded in the log (Camera tab).

Manual update: a single file from the `firmware/` folder of this
repository (or from the release's Assets section):
`camtrigger-ota-1.7.37.bin` for the ESP32-C3 or
`camtrigger-wroom-ota-1.7.37.bin` for the ESP32-WROOM. Download it and
upload it in the module panel ("Update" tab, "Choose file").

📄 Step-by-step guide: [instrukcja-ota.pdf](docs/instrukcja-ota.pdf)

**First install (recommended):** flash the firmware straight from your
browser with the [CamTrigger Web Flasher](https://oztronic.github.io/camtrigger/webflasher/) —
connect the module over USB, open the page in Chrome, Edge or Opera on
a computer, pick your board from the list and click "Install". Nothing
to download or install.

For advanced users only: first install of a blank module, or a module
that does not respond. The full esptool image lives separately, in the
`firmware/esptool/` folder (`camtrigger-full-0x0-1.7.37.bin` for the C3,
`camtrigger-wroom-full-0x0-1.7.37.bin` for the WROOM, address 0x0).
Note: a full image erases the module's memory, including the camera
pairing. You do not need this file day to day.

📄 Step-by-step guide: [instrukcja-esptool.pdf](docs/instrukcja-esptool.pdf)

## Betaflight integration (MSP)

You can wire the module to the flight controller (4 leads: 5 V, GND,
TX, RX) and get camera status in the OSD (Custom Message 1–4),
recording on arming, stop on disarming with a 2–60 s delay,
transmitter control (2- or 3-position mode switch with direction
invert, shutter button) and camera presets by rate profile. On the
Betaflight side you only set the port (MSP) and the OSD fields — the
rest is configured in the module panel, including finding free AUX
channels in the Receiver tab. The automation itself — recording on
arming, stop on disarming and camera sleep — runs purely on the
Betaflight arming state and needs no free AUX channel and no switches
on the transmitter; the mode switch and shutter button are an
optional extra, so the automation works in full even on a
six-channel transmitter with no spare switches.

📄 Step-by-step guide: [instrukcja-msp.pdf](docs/instrukcja-msp.pdf)

## When the camera does not respond to commands

> ### ⚠️ CAMERA NOT RESPONDING TO COMMANDS?
> **1.** In the module panel, click **"Clear pairings"**.
> **2.** In the camera: **Preferences → Connections → Reset connections**.
> **3.** In the panel, click **"Scan & connect"** and pair again.
>
> Both sides must forget the pairing at the same time — this is the
> most common cause of a camera not reacting despite a live connection.
>
> Note: flashing a full image over USB (address 0x0) erases the
> module's memory — including the pairing — and pairing has to be
> repeated. Updates through the panel (OTA) do not erase the pairing.

## Live tests: CamTrigger vs ELRS

The module works on a drone in a dense radio environment, so we
bench-tested how the Bluetooth link to the camera copes with a working
ELRS 2.4 GHz transmitter:

- transmitter on at a normal distance — no effect on the camera link
  at all,
- module about 1 m from the camera, transmitter brought to about
  40 cm from the camera — lag, and even closer, a dropped link,
- module 7–10 cm from the camera — the transmitter held right next to
  the camera makes no difference, the link holds steady.

Conclusion: mount the module close to the camera — that is how it is
designed (about 3 cm target). Its signal at the camera is then strong
enough that interference from the transmitter does not matter. You can
also lower the Bluetooth power in the panel (Radio tab) so the module
itself disturbs the rest of the onboard electronics (RC receiver, GPS)
as little as possible.

## Compatibility

- Cameras with the Open GoPro interface: HERO9 Black, HERO10 Black,
  HERO11 Black, HERO11 Black Mini, HERO12 Black, HERO13 Black.
  **Confirmed live: GoPro HERO10 Black** — all functions tested with
  this camera. The other models follow the same specification but have
  not been tested yet. HERO8 and older do not have the Open GoPro
  interface and do not work with the module.
- Module hardware: ESP32-C3 Super Mini or ESP32-WROOM DevKit
  (see Supported boards).

## Good to know

- **The CHG marker next to the battery disappears while recording** —
  that is the camera's behaviour, not the module's: a GoPro pauses
  charging while recording (high power draw and heat), so during a long
  recording on USB power the battery percentage may slowly drop. When
  you stop recording, charging resumes and CHG comes back.

## Firmware model and license

You can download the CamTrigger firmware **for free** and flash it to your own ESP32 board — the instructions are in this repository, and later updates are then fetched by the module itself from the panel. If you prefer a ready-made solution, you can buy an **OZtronic kit**: an assembled board, a case, a cable and support. Both ways are welcome here — we do not fight DIY builders, we come from the same place.

The project is a hobby build; the firmware is and will stay free. If you want to chip in towards the next prototypes: Ko-fi (card/PayPal): ko-fi.com/fpvtaxi · BuyCoffee (BLIK): buycoffee.to/fpv-taxi

Firmware terms of use (full text: [FIRMWARE-LICENSE.md](FIRMWARE-LICENSE.md)):

- the source code **is not published** and remains the property of OZtronic;
- the firmware may be downloaded and used **for personal use**;
- you may **not** sell the firmware (alone or as part of third-party products, including boards with the firmware flashed) or modify it.

## Other OZtronic products

- **[FCbridge](https://github.com/OZtronic/fcbridge)** — an ESP32 module that brings full Betaflight configuration to WiFi: the panel and the Betaflight app connect to the flight controller with no USB cable, also out in the field.

## Legal information

CamTrigger is an independent OZtronic product. The camera names listed
in the Compatibility section are trademarks of their owners. This
product is not affiliated with or endorsed by them; the names serve
only to describe compatibility.

The module software is proprietary (© OZtronic) and uses open source
components under the Apache-2.0 and LGPL-2.1 licenses (including
ESP-IDF/Arduino-ESP32, NimBLE) — their sources and license texts are
available in the `third-party/` folder of this repository.
