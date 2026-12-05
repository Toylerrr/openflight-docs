---
icon: lucide/monitor
---

# Display

The kiosk touchscreen. OpenFlight runs fullscreen on it, driven over DSI
directly from the Pi 5 — no HDMI in the chain.

## Supported panels

| Panel | Price | Bezel (`stls/screen/v1/`) |
|-------|-------|---------------------------|
| **Raspberry Pi Touch Display 2 (7", 720 × 1280)** | $60 — [raspberrypi.com](https://www.raspberrypi.com/products/touch-display-2/) | `Screen-RPI-Display-2.stl` |
| **Hosyond 7" (1024 × 600)** | $46 — [Amazon](https://www.amazon.com/dp/B0D3QB7X4Z) | `Screen-1024x600.stl` |

The 1024×600 bezel needs four extra M3 inserts for the panel
([enclosure assembly](../get-started/enclosure_assembly.md#3-fit-the-heat-set-inserts)).

## In the build

- Ribbon: a **200 mm shielded DSI cable** connects the panel to the Pi 5's
  22-way FPC `CAM/DISP 0` port — [official cable](https://www.raspberrypi.com/products/display-cable/), ~$5.
- Detected automatically by Raspberry Pi OS (official panel); generic panels
  may need a vendor config tweak.
- The 10 case screws hold the bezel to the shell — it's fitted **last** when
  closing the case.

## Where to go next

- Screen orientation and print notes:
  [enclosure assembly](../get-started/enclosure_assembly.md).
- Kiosk display behavior (touch conventions, TV display mode) is documented in
  the archived [display guide](../legacy/using/display.md).
