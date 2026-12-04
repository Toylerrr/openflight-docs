# Raspberry Pi Setup Guide

Complete guide for setting up OpenFlight on a Raspberry Pi 5 with the 7" touchscreen display.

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

If `./scripts/setup/setup.sh` updates `~/.bashrc`, you may need to run `source ~/.bashrc` (or open a new terminal) so your current shell picks up the new environment variables immediately without needing to reboot or re-login.

### 2. Run the setup script

Plug in the OPS243-A (and the K-LD7 adapters if you have them), then:

```bash
cd ~
git clone https://github.com/open-flight/openflight.git
cd openflight
./scripts/setup/setup.sh
```

The script installs everything, then walks you through the one-time hardware
configuration with prompts:

1. **Dependencies** — Python venv, packages, UI build, test run
2. **OPS243-A radar** — saves rolling buffer mode to the radar's flash
   (you'll be asked to unplug/replug the radar once)
3. **K-LD7 radars** (deprecated; if you have them) — identifies each radar by
   plugging them in one at a time, so OpenFlight always knows which is which
4. **Geekworm UPS** (optional) — enables native X1202/X1206 battery and
   external-power telemetry, Pi power settings, and desktop battery support
5. **RTC battery charging** (optional, rechargeable battery only) — keeps the
   clock running while unplugged; see [RTC Backup Battery](../troubleshooting/index.md#rtc-backup-battery)
6. **Auto-start on boot** — optional systemd service
7. **Desktop shortcut** — optional
8. **FlightWeb cloud sync** — optional uploader and device linking

Every step can be skipped and the script is **safe to re-run** any time —
it picks up where you left off.

### 3. Start hitting balls

```bash
./scripts/start-kiosk.sh        # Default: rolling buffer capture
./scripts/start-kiosk.sh --mock # Mock mode (no hardware)
```

Then open `http://localhost:8080` or use the touchscreen.

For the current IWR6843 angle radar, use the measured startup command in the
[IWR6843 Operator Guide](../legacy/iwr6843/verify.md#start-openflight). Existing K-LD7
builds use `--kld7 --kld7-mount-tilt <measured-degrees>`; see
[Legacy K-LD7 Setup](../legacy/kld7/index.md).

### 4. (Optional) Stream to a golf simulator

To send shots to GSPro, OpenGolfSim, or another supported sim, copy the
example config and enable your simulator:

```bash
cp config/sim.example.json config/sim.json   # then edit host/port + "enabled": true
```

See **[Simulator Connectors](../legacy/using/simulator/index.md)** for the full guide.

---

## What the Setup Script Configures

Everything `scripts/setup/setup.sh` sets up — the manual equivalent for
each part — is documented in the
**[Troubleshooting guide](../troubleshooting/index.md)**, together with fixes for
common problems after setup (radar detection, kiosk, services).

## Running OpenFlight

### Kiosk Mode (Fullscreen — Recommended)

```bash
./scripts/start-kiosk.sh        # Default: rolling buffer capture
./scripts/start-kiosk.sh --mock # Mock mode (no hardware needed)
```

Use the [IWR6843 startup steps](../legacy/iwr6843/verify.md#start-openflight) or
[Legacy K-LD7 Setup](../legacy/kld7/index.md) for angle-radar startup commands.

### Manual Start

```bash
openflight-server                # With radar
openflight-server --mock         # No hardware
```

Then open `http://localhost:8080`.

### Running Over SSH

```bash
DISPLAY=:0 ./scripts/start-kiosk.sh
```

## Observability (Grafana Cloud)

OpenFlight can ship session logs to Grafana Cloud for long-term analysis.

```bash
sudo ./scripts/setup/setup_alloy.sh
sudo vim /etc/alloy/credentials.env
```

See [observability.md](../legacy/using/observability.md) for full setup and LogQL queries.

## Useful Commands

```bash
./scripts/setup/setup.sh --deps-only                              # Dependencies only
./scripts/start-kiosk.sh --port 3000                              # Custom web port
uv run python scripts/hardware-test/test_rolling_buffer_persist.py --test
uv run pytest tests/ -v
```
