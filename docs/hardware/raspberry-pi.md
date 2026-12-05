---
icon: lucide/cpu
---

# Raspberry Pi 5

The main computer. It runs the OpenFlight server (Flask + WebSocket), the
kiosk UI, the radar capture pipeline, and all signal processing.

## At a glance

| Spec | Value |
|------|-------|
| Model | Raspberry Pi 5, **4 GB** minimum |
| Storage | MicroSD card, 32 GB+ |
| Power | Official 27 W USB-C PSU (or a Geekworm UPS) |
| Cooling | **Raspberry Pi Active Cooler** — recommended; the kiosk runs the UI, radar capture, and FFT processing continuously, and an uncooled Pi 5 throttles under sustained load |
| OS | Raspberry Pi OS (64-bit) |

## In the build

- Wired to: the OPS243-A (GPIO UART), the IWR6843 (USB), the display and camera (DSI/CSI ribbon connectors on the Pi 5's two CAM/DISP ports), and any UPS board (I2C).
- Runs: the OpenFlight server, launched by `scripts/start-kiosk.sh`, optionally auto-started as a systemd service.

## Where to go next

- **[Raspberry Pi Initial Setup Guide](../get-started/raspberry_pi.md)** — OS install, `setup.sh --deps-only`, SSH and VNC.
- **[Bench Testing](../get-started/bench_testing.md)** — connecting the rest of the hardware to the Pi.
- Archived setup reference, for details not yet rebuilt:
  [legacy Raspberry Pi Setup](../legacy/setup/raspberry-pi.md).
