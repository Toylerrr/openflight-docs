---
icon: lucide/battery
---

# Geekworm UPS HAT

For battery-powered builds, a Geekworm X1202 or X1206 UPS HAT drives the Pi 5
from four 18650/21700 cells and reports battery telemetry through OpenFlight.

## At a glance

| Spec | Value |
|------|-------|
| Boards | [X1202](https://geekworm.com/products/x1202) ~$51 · [X1206](https://geekworm.com/products/x1206) ~$52 — choose **one**, not both |
| Cells | 4 × 18650 or 21700 (bought separately) |
| Telemetry | Native Linux battery + charger devices; OpenFlight reads battery state and external-power status over I2C |
| Extras | DC power plug, barrel jack, and 12 mm **momentary** power button panel-mount into the shell |

## In the build

- **Decide early**: adding a UPS later may require disassembling the case.
- Each board has its own enclosure shell —
  `Shell-x1202.stl` / `Shell-x1206.stl`
  ([enclosure assembly](../get-started/enclosure_assembly.md#1-pick-your-printed-parts)).
- The setup script automates I2C, EEPROM power settings, and the taskbar
  compatibility package; the [low-battery shutdown](../legacy/build/battery.md#low-battery-shutdown)
  is offered alongside.

## Where to go next

- The archived
  [Geekworm X1202/X1206 operator guide](../legacy/build/battery.md) covers
  cell choices, board-revision power limits, installation, and warnings.
- Battery states and UI behavior:
  [battery monitoring overview](../legacy/using/battery.md).
