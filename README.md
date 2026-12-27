**Language / Język / Sprache:** [Polski](README.pl.md) · **English** · [Deutsch](README.de.md)

# CamTrigger

**Remote control of an action camera from a web panel and an FPV transmitter — over Bluetooth.**
The CamTrigger module connects to the camera over Bluetooth and lets you
control it without touching the camera: start/stop recording, change mode,
sleep and wake. Since v1.5.0 the module also shows the camera status in the
Betaflight OSD (MSP), and since v1.6.0 it records automatically when the
drone is armed and controls the camera from the transmitter. Since v1.7.14
you can also change the camera settings from the panel.

An **OZtronic** brand product.

## Supported boards

The same firmware runs on two boards — the panel shows the board next to
the version (e.g. `FW 1.7.31-C3`), and updates are board-aware: a module
only ever sees and installs the file for **its own** board.

| Board | Status | Update file (panel / OTA) | First flash (USB) |
|---|---|---|---|
| **ESP32-C3 Super Mini** | main board, fully tested | `camtrigger-ota-<version>.bin` | web flasher or `firmware/esptool/camtrigger-full-0x0-<version>.bin` |
| **ESP32-WROOM DevKit** (original ESP32) | port, tested live on 2026-12-26 | `camtrigger-wroom-ota-<version>.bin` | web flasher (WROOM button) or `firmware/esptool/camtrigger-wroom-full-0x0-<version>.bin` |

Key differences:

| | ESP32-C3 Super Mini | ESP32-WROOM DevKit |
|---|---|---|
| MSP wiring | TX = GPIO4, RX = GPIO5 | TX = GPIO16, RX = GPIO17 |
| BOOT button (panel) | GPIO9 | GPIO0 |
| Status LED | RGB LED on the board — states shown in colour | built-in single LED — the same states as blink / pulse patterns |
| Bluetooth | BLE 5.0 | BLE 4.2 |
| USB | native USB | USB-UART bridge chip on the board |

⚠️ **Always download the file for YOUR board.** A build for the other
board will not start on yours. The panel's built-in updater protects you
(it only offers your board's file), but a manual upload of the wrong
file means re-flashing over USB.

## What it does (v1.7.31)

- pairing with the camera from the web panel (bonding — the pairing is stored permanently),
- finds the camera by itself and connects to it after every power-up
  and after a dropped connection; it also wakes a sleeping camera,
- web panel (PL / EN / DE) with a live camera screen: mode, REC,
  battery (including charging), card — free space and number of files,
  remaining recording time, camera clock and the recording format
  (resolution, frame rate, lens and stabilization) read live from the camera,
- camera clock synchronization on every connection — files from the camera
  always have the correct date and time,
- signal strength indicator (RSSI) of the connection with the camera on the camera screen,
- adjustable Bluetooth power in 8 steps (from -12 dBm to MAX +9 dBm)
  — quieter for the onboard electronics (RC receiver, GPS), stronger
  only when the camera is far away; the setting is stored in the module,
- buttons: Start / Stop, Video / Photo / Multi modes, Sleep / Wake up,
  connection self-test,
- changing the camera settings from the panel: resolution, frame rate,
  lens and HyperSmooth stabilization — the panel always shows the value
  read back from the camera, and the selection lists contain only
  combinations the camera accepts (compatibility matrix),
- home WiFi network support — the panel is also available on the home network,
- the WiFi panel turns on only on request (the BOOT button on the module;
  the module's network is named CamTrigger-XXXX, where XXXX is the end of
  the module's MAC address) and turns off after the set idle time —
  day to day the radio works only for the camera; exception: after
  a firmware update the panel turns on by itself once,
- an RGB LED that "talks" to the user: flashing yellow = pair me,
  yellow = waiting for the camera, blue = connecting / command accepted,
  green = connected, red = recording,
- camera status in the Betaflight 2025.12+ OSD (MSP, Custom Message 1–4 fields):
  REC and recording time, format data (e.g. "2.7K60 LIN WYS"), battery,
  remaining video time — connected with two signal wires (module TX
  to the RX of a free UART on the flight controller, module RX to
  its TX), configuration in the
  Betaflight tab,
- recording on arming and stop on disarming with an adjustable
  delay (2–60 s), plus control from the transmitter: a 2- or 3-position
  mode switch (with a direction reverse option) and a shutter button,
- firmware updates through the web panel (OTA), no cable — also
  straight from GitHub: the panel checks for new versions by itself and installs them.

## How the panel looks

![Live camera screen — Camera tab](screenshots/panel-kamera.png)

| | |
|---|---|
| ![WiFi tab](screenshots/panel-wifi.png) | ![Firmware update](screenshots/panel-aktualizacja.png) |
| ![Module information](screenshots/panel-info.png) | ![FAQ](screenshots/panel-faq.png) |
| ![Log out tab](screenshots/panel-wyloguj.png) | |

## Updates

Updating takes **one file**: `camtrigger-ota-1.7.31.bin`
from the `firmware/` directory of this repository (the number in the file
name is the firmware version). Download it and upload it in the module's
panel (the "Update" tab) — the pairing with the camera is preserved.
You will find the changelog in the **Releases** tab.

From v1.7.23 the update file is named per board: `camtrigger-ota-<version>.bin`
for the ESP32-C3 or `camtrigger-wroom-ota-<version>.bin` for the
ESP32-WROOM — see **Supported boards** above and always pick the file
for **your** board.

📄 Step-by-step guide: [instrukcja-ota.pdf](docs/instrukcja-ota.pdf)

Do not upload the `camtrigger-webflasher` file with esptool — it is
intended only for updating through the panel.

**First installation (recommended):** flash the module straight from your
browser with the [CamTrigger Web Flasher](https://oztronic.github.io/camtrigger/webflasher/) —
connect the module by USB, open the page in Chrome, Edge or Opera on a
computer and click "Install". No downloads, nothing to install.

Exception for advanced users: the first installation of a blank module, or
a module that does not respond. The full image for esptool is kept
separately, in the `firmware/esptool/` directory
(`camtrigger-full-0x0-1.7.31.bin`, address 0x0). Note: the full image
erases the module's memory, including the pairing with the camera.
This file is not needed day to day.

📄 Step-by-step guide: [instrukcja-esptool.pdf](docs/instrukcja-esptool.pdf)

## Betaflight integration (MSP)

The module can be wired to the flight controller (4 wires: 5 V, GND, TX, RX)
to get the camera status in the OSD (Custom Message 1–4), recording on
arming, stop on disarming with a 2–60 s delay, and control from the
transmitter (a 2- or 3-position mode switch with a direction reverse
option, shutter button). On the Betaflight side you only set the port
(MSP) and the OSD fields — the rest of the configuration is in the
module's panel, including finding free AUX channels in the Receiver tab.

📄 Step-by-step guide: [instrukcja-msp.pdf](docs/instrukcja-msp.pdf)

## When the camera does not respond to commands

> ### ⚠️ CAMERA NOT RESPONDING TO COMMANDS?
> **1.** In the module's panel, click **"Clear pairings"**.
> **2.** In the camera: **Preferences → Connections → Reset connections**.
> **3.** In the panel, click **"Scan and connect"** and pair again.
>
> Both sides must forget the pairing at the same time — this is the most
> common cause of the camera not reacting despite an established connection.
>
> Note: after uploading the full image over USB (address 0x0), the module's
> memory — including the pairing — is erased and the pairing has to be
> repeated. Updates through the panel (OTA) do not erase the pairing.

## Live tests: CamTrigger vs ELRS

The module works on a drone in a dense radio environment, so on the bench
we checked how the Bluetooth link to the camera copes with a working
ELRS 2.4 GHz transmitter:

- transmitter switched on at a normal distance — no effect whatsoever
  on the link to the camera,
- module about 1 m from the camera, transmitter brought to about 40 cm
  from the camera — lags, and even closer, a dropped connection,
- module 7–10 cm from the camera — the transmitter brought right up to
  the camera makes no difference, the link holds stable.

Conclusion: the module should be mounted close to the camera — that is
how it is designed (about 3 cm by design). The module's signal at the
camera is then strong enough that interference from the transmitter
does not matter. The Bluetooth power can additionally be lowered in the
panel (Radio tab), so that the module itself interferes as little as
possible with the rest of the onboard electronics (RC receiver, GPS).

## Compatibility

- Cameras with the Open GoPro interface: HERO9 Black, HERO10 Black,
  HERO11 Black, HERO11 Black Mini, HERO12 Black, HERO13 Black.
  **Confirmed live: GoPro HERO10 Black** — all functions tested with
  this camera. The other models work to the same specification, but
  have not been tested yet.
  HERO8 and older do not have the Open GoPro interface and do not work
  with the module.
- Module hardware: ESP32-C3.

## Good to know

- **The CHG marker next to the battery disappears while recording** — this is
  the camera's behavior, not the module's: GoPro pauses charging during
  recording (high current draw and heating), so during a long recording
  on a USB cable the battery percentage may slowly drop. When recording
  stops, charging resumes and CHG appears again.

## Firmware model and license

You can download the CamTrigger firmware **for free** and flash it to your own ESP32-C3 board — the instructions are in this repository, and afterwards the module downloads further updates by itself from the panel. If you prefer a ready-made solution, you can buy an **OZtronic kit**: an assembled board, case, cable and support. Both paths are welcome with us — we don't fight DIY builders, we grew out of that ourselves.

The project is a hobby effort and the firmware is and will stay free. If you'd like to chip in for the next prototypes: Ko-fi (card/PayPal): ko-fi.com/fpvtaxi · BuyCoffee (BLIK, Poland): buycoffee.to/fpv-taxi

Terms of use for the firmware (full text: [FIRMWARE-LICENSE.md](FIRMWARE-LICENSE.md)):

- the source code **is not published** and remains the property of OZtronic;
- the firmware may be downloaded and used **for personal use**;
- you may **not** sell the firmware (alone or as part of third-party products, including boards with the firmware flashed) or modify it.

Ready-made kits are sold exclusively by OZtronic.

## Legal information

CamTrigger is an independent OZtronic product. The camera names listed
in the Compatibility section are trademarks of their owners. This product
is not affiliated with them or endorsed by them; the names serve
only to describe compatibility.

The module's software is proprietary (© OZtronic) and uses
open source components under the Apache-2.0 and LGPL-2.1 licenses
(including ESP-IDF/Arduino-ESP32, NimBLE) — their sources and license
texts are available in the `third-party/` directory of this repository.
