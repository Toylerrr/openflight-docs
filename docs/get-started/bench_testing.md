---
icon: lucide/activity
---

# Bench Testing

Before anything goes into the case, hook everything up on the bench: the
OPS243-A wired to the Pi's GPIO UART, the IWR6843 on USB, the display, and the
camera. On the bench you can work with covers off and do the steps that are
painful inside an assembled unit:

- **Persist the OPS243-A rolling buffer** to its flash (one-time, needs a power cycle)
- **Flash the IWR6843** with OpenFlight's firmware
- **Confirm the screen and camera** come up on the Pi
- **Run OpenFlight end to end** and verify the shot pipeline with a test capture

Work through the checks in order — each one catches a problem that would
otherwise hide inside the enclosure.

## 1. Hook everything up

Connect on the bench, with the Pi **powered off** while you fit the ribbon
cables:

| Component | Connect | Verify |
|-----------|---------|--------|
| Display | DSI cable into the Pi's **CAM/DISP 0** connector (the one further from the USB ports) | Desktop appears on boot; touch responds |
| OV9281 camera | Camera ribbon into **CAM/DISP 1** (nearer the USB ports), contacts oriented correctly | `rpicam-hello --list-cameras` lists the camera |
| OPS243-A | Wired to the Pi's GPIO UART header and 5 V rail — follow the [OPS243 UART wiring guide](../legacy/build/ops243-uart.md) (four connections: 5 V, ground, and the crossed UART pair); power comes from the Pi, not USB | `ls /dev/ttyAMA0` is present, and the radar pulls the line low on boot |
| IWR6843 | USB cable (its micro-USB cable ships in the kit) | `ls /dev/ttyUSB*` shows the TI port |

The official Touch Display 2 is detected automatically by Raspberry Pi OS. A
generic third-party 7" DSI panel may need a config tweak from its vendor.

![OPS243 UART wiring: 5 V from J3 pin 9 to Pi pin 4, ground on J3 pin 10 to Pi pin 6, and a crossed UART pair on J3 pins 7 and 6 to Pi pins 10 and 8.](../assets/ops243-uart-wiring.svg)

!!! note

    Ribbon cables are fragile. Fit them in smooth curves — never creased or
    sharply folded — and seat both ends fully before applying power. If the
    camera is missing after boot, power off, reseat both ends of the ribbon,
    and retry.

## 2. Persist the OPS243-A rolling buffer (one-time)

OpenFlight captures raw I/Q from a rolling buffer on the OPS243-A, so the
buffer mode must be saved to the radar's flash — an OPS243 firmware bug
switches the HOST_INT pin mode when reconfiguring at runtime, which breaks
hardware triggers unless the mode persists through power-up.

```bash
uv run python scripts/hardware-test/test_rolling_buffer_persist.py --setup \
  --port /dev/ttyAMA0
# Power cycle the radar by cutting its 5 V at OPS J3 pin 9 — do not rely on
# rebooting the Pi, which does not necessarily drop the header rail
```


This is a one-time configuration: the OPS243-A needs rolling-buffer mode
saved to flash before anything can trigger reliably, and every future boot
starts with it already armed.

## 3. Flash the IWR6843

The stock TI demo does not expose the raw radar cube OpenFlight needs. A
validated prebuilt image ships in `firmware/releases/` in the OpenFlight
checkout — no TI toolchain required.

1. **Stop serial users** — close OpenFlight, then check nothing still owns the
   TI port:

   ```bash
   pgrep -af 'openflight|calibrate|shot_test'
   sudo fuser -v /dev/ttyUSB0
   ```

2. **Enter flash mode** — set the board's S1 DIP switch to
   `S1.1 ON, S1.2 OFF, S1.3 ON, S1.4 ON, S1.5 OFF` (a lever pushed toward the
   silkscreen's `ON` mark is on; only S1.1 moves between flashing and normal
   use). See
   [the archived flash guide](../legacy/iwr6843/flashing.md) for the switch
   photos and the full walkthrough.

3. **Probe the ROM bootloader** and follow its `READY` → **RESET** → wait →
   `PROBE` prompts:

   ```bash
   uv run python firmware/flash_iwr6843.py --probe --port /dev/ttyUSB0
   ```

   Expected: `IWR6843 ROM bootloader handshake: PASS`.

4. **Flash the image** — follow the same RESET sequence the script prints:

   ```bash
   uv run python firmware/flash_iwr6843.py \
     firmware/releases/l3_dump_configurable_capture_20260818.bin \
     --port /dev/ttyUSB0
   ```

   Expected ending: `Flash verified by the IWR6843 ROM bootloader.` Don't
   disconnect, reset, or cut power during the erase or write — an erase can
   take over ten seconds.

5. **Return to functional mode** — set
   `S1.1 OFF, S1.2 OFF, S1.3 ON, S1.4 ON, S1.5 OFF`, then press RESET.

## 4. Run OpenFlight on the bench

Start with the OPS243-A on its GPIO UART path (as wired above) and debug
capture on:

```bash
scripts/start-kiosk.sh --debug \
  --radar-port /dev/ttyAMA0 \
  --iwr6843 \
  --iwr6843-port /dev/ttyUSB0 \
  --iwr6843-config config/iwr6843_l3dump_wide_24f3ms_53bin_iq16.cfg \
  --iwr6843-tee-m 1.575 \
  --iwr6843-net-m 4.6 \
  --iwr6843-tilt-deg 10.4 \
  --iwr6843-radar-height-m 0.1524 \
  --iwr6843-ball-height-m 0.040 \
  --session-location home
```

The IWR geometry values are placeholders for the bench — final unit gets
measured values once the radar is mounted and aimed
([IWR6843 operator guide](../legacy/iwr6843/index.md)). Healthy startup logs:

```text
[IWR6843] Configured on BCM17 using /dev/ttyUSB0 (..., waiting for OPS)
[IWR6843] Armed on BCM17
[SERVER] IWR6843 initialized (... firmware boundary freeze)
```

## 5. Verify the pipeline with a capture

One test trigger is enough to exercise the shared trigger and dump transfer —
whatever edge source your build uses for the impact signal, pulse it once. A
trigger from something that isn't a golf ball is expected to log as
`rejected_by_ball_tracker`; the point is a complete capture:

```text
[IWR6843] Trigger #1: dumping firmware-frozen L3 ring
[IWR6843] Capture #1 complete: 732812 bytes
```

Firmware health should show an active sensor with no RF faults
(`active=1 ... rf_faults=0`). Then hit a ball off a tee: a trusted result logs
`Angle source: radar`.

In debug mode the session log gains `iwr6843_capture` entries, a
`temperature_report`, and a `capture_path` to the saved `.l3dump` file —
evidence the whole chain (trigger → OPS capture → IWR dump) works.

## 6. Check the camera end to end

Confirm the camera is picked up outside OpenFlight first:

```bash
rpicam-hello --list-cameras   # expect an ov9281 entry
```

Then enable capture in OpenFlight with `--camera-capture` added to the bench
run command (pass
`--camera-capture-lateral-offset-m` if your mounting has the camera offset
from the radar's vertical centerline; see the
[archived camera guide](../legacy/camera/README.md)). A test shot should
produce a `camera_capture` session-log entry and a viewable impact clip.

## Bench checklist

- [ ] Display live, touch working
- [ ] Camera listed by `rpicam-hello --list-cameras`
- [ ] OPS243-A detected on `/dev/ttyAMA0`
- [ ] Rolling buffer mode saved to flash (`A!` confirmed by the setup script) and the radar power-cycled afterwards
- [ ] IWR6843 flashed and back in functional mode (`rf_faults=0` at startup)
- [ ] A test trigger produces a complete IWR capture; OPS capture completes alongside
- [ ] Camera capture produces a session entry
- [ ] No unexpected process holds the TI serial port before flashing

Once everything passes on the bench, you're ready to move the electronics
into its case: the radar geometry gets measured on the assembled unit, and
OpenFlight is aimed at a real net.

