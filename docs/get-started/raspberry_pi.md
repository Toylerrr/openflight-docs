---
icon: lucide/cpu
---

# Raspberry Pi Initial Setup Guide

Complete guide for the initial setup of OpenFlight on a Raspberry Pi 5 with the 7" touchscreen display. The day-to-day rundown — running the kiosk, streaming to a simulator — is covered separately.

## Prerequisites

Make sure you have all the hardware. See the **[Parts List](parts.md)** for what to buy.

### Required

| Part | Notes |
|------|-------|
| Raspberry Pi 5 (4GB+) | Main computer |
| Raspberry Pi Active Cooler | Clip-on heatsink + fan — recommended, a passively cooled Pi 5 throttles under sustained load ([parts list](parts.md#components)) |
| Raspberry Pi Touch Display 2 (7") | Or the cheaper Hosyond 7" DSI display — [see the parts list](parts.md#components) |
| MicroSD Card (32GB+) | Stores the OS and OpenFlight software |
| 27W USB-C Power Supply | Official Pi 5 PSU recommended |
| OPS243-A-CW-RP Doppler Radar | Plus its USB cable |

### Optional

| Part | Notes |
|------|-------|
| TI IWR6843LEVM | Measured launch angle and experimental club path; its micro-USB cable comes in the kit — [IWR6843 Operator Guide](../legacy/iwr6843/index.md) |
| Geekworm X1202 or X1206 UPS HAT | Portable Pi 5 power using four separately purchased 18650 or 21700 cells — [battery monitoring overview](../legacy/using/battery.md) and [Geekworm operator guide](../legacy/build/battery.md) |
| InnoMaker OV9281 global-shutter camera (~$30) | Experimental vision work — [Camera and YOLO Experiments](../legacy/development/camera-yolo.md) |

## Setup

### 1. Install Raspberry Pi OS and Dependencies

Use Raspberry Pi Imager to flash **Raspberry Pi OS (64-bit)** to your SD card.

!!! tip "Enable SSH and VNC while the card is out of the case"

    In Raspberry Pi Imager, open **Edit Settings** (gear icon) before writing the card:

    - **Services → Enable SSH** — pick password authentication, or add your
      public key if you have one.
    - **Hostname** — set a memorable name (e.g. `openflight`), so you can reach
      it later as `openflight.local` over ssh and VNC.

    After the first boot, enable VNC with
    `sudo raspi-config` → **Interface Options → VNC → Enable** (or from the
    desktop: **Menu → Preferences → Raspberry Pi Configuration → Interfaces**).

    With SSH you can run the setup commands below from your computer
    (`ssh <username>@openflight.local`); with VNC you can see and use the
    kiosk display remotely — useful for verifying the UI before the screen is
    mounted in the case.

<details markdown="1">
<summary>Tip: no microSD card reader? Flash through the Pi itself</summary>

Raspberry Pi's [usbboot](https://github.com/raspberrypi/usbboot) (`rpiboot`)
can make the Pi 5 show up on your computer as a USB drive, with the
microSD card in its slot. Raspberry Pi Imager then writes to it like any
card reader.

1. Install `rpiboot` on your computer. Windows has an installer
   (`rpiboot_setup.exe` on the
   [releases page](https://github.com/raspberrypi/usbboot/releases)). On
   Linux and macOS, build it as described in the repository README.
2. Insert the microSD card into the Pi and remove its power completely.
3. Hold the Pi's power button, then connect a USB-C data cable from your
   computer to the Pi's USB-C power port.
4. Run `sudo rpiboot -d mass-storage-gadget` on Linux and macOS. On
   Windows, use the **rpiboot - Mass Storage Gadget** Start menu shortcut.
5. When the card appears as a drive, flash it with Raspberry Pi Imager as
   usual. Then disconnect the cable and power the Pi normally.

If the Pi does not appear, the computer's USB port may not supply enough
power. Remove any HATs or connect through a powered USB hub.

</details>

On the first boot, before cloning OpenFlight, you'll likely need a few dependencies to run the setup.sh script.

Run the following command:

```bash
sudo apt update && sudo apt install -y swig liblgpio-dev python3-dev
```

The UI/Electron kiosk shell needs **Node.js 22.12 or newer** to *install*
Electron. Raspberry Pi OS `apt` Node is often 18 or 20 and will print
`EBADENGINE` (or fail) for `electron@44`. A Pi that already has `ui/dist` can
still start: `start-kiosk.sh` falls back to system Chromium until Node is
upgraded and `npm install` in `ui/` succeeds. Install Node 22 LTS before a
first UI build or to actually run the Electron shell:

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs
node -v   # should report v22.12.0 or later
```

If `./scripts/setup/setup.sh --deps-only` updates `~/.bashrc`, you may need to run `source ~/.bashrc` (or open a new terminal) so your current shell picks up the new environment variables immediately without needing to reboot or re-login.

### 2. Run the setup script

Plug in the OPS243-A (and the K-LD7 adapters if you have them), then:

```bash
cd ~
git clone https://github.com/open-flight/openflight.git
cd openflight
./scripts/setup/setup.sh --deps-only    # Dependencies only
```

The `--deps-only` flag installs the Python environment and dependencies, builds
the UI, and runs a test pass, then stops — it does not touch hardware
configuration or any optional extras. What the full setup run configures, and
the manual equivalent for each part, is documented in the
[reference on the Troubleshooting page](../troubleshooting/index.md#what-the-setup-script-configures-reference).
