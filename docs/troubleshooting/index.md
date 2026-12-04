---
icon: lucide/wrench
---

# Troubleshooting

Common problems after setup, and a reference for everything
`scripts/setup/setup.sh` configures. For the setup flow itself, see the
[Raspberry Pi Setup Guide](../get-started/raspberry_pi.md).

## What the Setup Script Configures (Reference)

You don't need this section unless something went wrong or you prefer to do
things by hand.

### IWR6843 Angle Radar

The setup script does not configure the IWR6843 — it needs custom firmware
flashed over the ROM bootloader, which requires physically moving a switch on
the board. That is covered end to end in the
**[IWR6843 Operator Guide](../legacy/iwr6843/index.md)**.

Do it in this order, and confirm each step works before starting the next:

1. **Connect the OPS243 to the Pi GPIO UART** —
   [Connecting the OPS243 to the Pi](../legacy/build/ops243-uart.md). The Pi cannot power both radars
   over USB, so the OPS243 has to vacate the USB port. Validate the OPS on its
   own after rewiring, before the TI board is involved at all.
2. **Flash the IWR6843** — operator guide, *Flash The IWR6843 Firmware*. A
   validated prebuilt image is in `firmware/releases/`, so the TI toolchain is
   not required. You only need the
   [firmware developer guide](../legacy/development/firmware.md) to build from source.
3. **Mount, aim, and measure geometry** — operator guide. The geometry values
   are passed on the command line and a wrong one silently biases the launch
   angle instead of erroring, so measure rather than estimate.

Re-flashing is only needed if the image in `firmware/releases/` changes. A
software update alone does not require it — compare the release filename against
what you flashed.

!!! warning "WiFi-equipped OPS243-A cannot use the GPIO UART"

    A **WiFi-equipped OPS243-A cannot use the GPIO UART.** Its WiFi module already
    drives the radar processor's UART receive line, so the Pi cannot send it
    commands, and OpenFlight must be able to reconfigure and rearm the OPS after
    every capture. Use a separately powered USB hub for both radars instead
    (operator guide, Option B).

### Geekworm X1202/X1206 UPS

The optional UPS setup is automated and safe to rerun:

```bash
sudo ./scripts/battery/geekworm/setup.sh
sudo reboot
./scripts/battery/geekworm/setup.sh --verify
```

It enables I2C, native Linux battery and charger devices, the Pi 5 EEPROM power
settings required by Geekworm, and the Raspberry Pi taskbar compatibility
package. It does not install charging control or the low-battery shutdown.
`scripts/setup/setup.sh` offers the
[low-battery shutdown](../legacy/build/battery.md#low-battery-shutdown) right after the
UPS step; on its own, install it with `scripts/battery/install_battery_guard.sh`.

Cell type, board-revision power limits, physical installation, every system
change, and troubleshooting are documented in the
**[Geekworm X1202/X1206 Operator Guide](../legacy/build/battery.md)**.

### RTC Backup Battery

A battery on the Pi 5's **J5 (BAT)** connector keeps the clock running while
unplugged, so logs have the correct time without a network or the phone app.
Charging is off by default; turn it on with:

```bash
./scripts/setup/enable_rtc_battery_charging.sh   # --disable to undo
sudo reboot
```

!!! warning "Rechargeable batteries only"

    Use **rechargeable batteries only**, such as the
    [official Raspberry Pi RTC battery](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#add-a-backup-battery).
    Never charge a CR2032 or other non-rechargeable cell — it can leak or burst.

### K-LD7 Device Names (Deprecated Hardware)

Existing K-LD7 builds need stable `/dev/kld7_vertical` and
`/dev/kld7_horizontal` names because USB adapter numbers can swap after a
reboot. Run the device wizard, then follow the legacy guide:

```bash
./scripts/setup/setup_kld7_devices.sh
./scripts/setup/setup_kld7_devices.sh --show
```

The wizard also installs the required FTDI low-latency rule. See
[Legacy K-LD7 Setup](../legacy/kld7/index.md) for mounting and startup, and
[K-LD7 Troubleshooting](../legacy/kld7/troubleshooting.md) for serial failures.

### Desktop Launcher And Startup Splash

OpenFlight can display component progress immediately after a desktop launch
without opening a terminal window. Install or refresh the user-local wrapper
and desktop entry with:

```bash
cd ~/openflight
scripts/setup/install_desktop_launcher.sh
```

The installer uses checkout-specific launcher and desktop filenames, preserving
multiple OpenFlight installations on the same Pi. Machine-specific device paths
and calibration remain outside Git. See the
[Startup Splash Screen](../legacy/setup/splash-screen.md) guide for configuration, screenshots,
error recovery, updating existing launchers, and rollback.

### Auto-Start on Boot

The setup script installs and enables a systemd service configured for your
username and install path.

<details>
<summary>Manual steps and service management</summary>

```bash
# Install (adjust User= and paths in the file if your username isn't the default)
sudo cp ~/openflight/scripts/setup/openflight.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable openflight
sudo systemctl start openflight
```

Management:

```bash
sudo systemctl status openflight --no-pager   # Check status
journalctl -u openflight -f                   # View logs
sudo systemctl stop openflight                # Stop
sudo systemctl restart openflight             # Restart
sudo systemctl disable openflight             # Disable auto-start
```

To modify the service:

```bash
sudo nano /etc/systemd/system/openflight.service
sudo systemctl daemon-reload
sudo systemctl restart openflight
```

</details>

## After setup: common problems

### Radar Not Detected

```bash
uv run python scripts/hardware-test/diagnose.py

# OPS243 connected through the Pi GPIO UART
uv run python scripts/hardware-test/diagnose.py --ops-port /dev/ttyAMA0
```

### K-LD7 Not Connecting

```bash
# Check the device mapping
./scripts/setup/setup_kld7_devices.sh --show

# Test standalone
uv run python scripts/hardware-test/test_kld7.py
```

If the mapping is missing or points at the wrong radar, re-run the wizard:
`./scripts/setup/setup_kld7_devices.sh`. Look for `[KLD7] Connected on
/dev/ttyUSB...` in the server logs. See [K-LD7 Troubleshooting](../legacy/kld7/troubleshooting.md)
for "Wrong length reply" and other connection issues.

### Kiosk Window Closes Seconds After Loading

If the UI appears and then vanishes with `GPU process launch failed`,
`Failed to send GetTerminationStatus message to zygote`, and finally
`GPU process isn't usable. Goodbye.` in the terminal, something outside the
window killed Electron's helper processes. The usual culprit is a second
copy of `start-kiosk.sh`, typically a failing boot service restarting in a
loop while you launch by hand:

```bash
sudo systemctl status openflight --no-pager   # "activating (auto-restart)" = looping
journalctl -u openflight -n 40 --no-pager     # the recovery hint is printed here
```

Fix whatever the journal reports, or `sudo systemctl disable openflight` if
you launch from the desktop instead. Current launchers refuse to start while
another instance holds `/tmp/openflight-kiosk-<port>.lock` (exit code 3) and
only ever stop the browser they started, so an old unit file is the one thing
left to update: re-copy `scripts/setup/openflight.service` as shown in
[Auto-Start on Boot](#auto-start-on-boot).

### Service Won't Start

```bash
journalctl -u openflight --no-pager -n 50

# If service is masked
sudo systemctl unmask openflight
sudo cp ~/openflight/scripts/setup/openflight.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable openflight
```

### Slow UI Updates

Check for WebSocket instability:
```bash
journalctl -u openflight -f
```

Look for "Client disconnected/connected" messages.

### Display Issues Over SSH

Use `DISPLAY=:0` before commands that need the Pi's display.
