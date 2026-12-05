---
icon: lucide/camera
---

# OV9281 Camera

The InnoMaker OV9281 is a monochrome **global-shutter** camera. OpenFlight
uses it for a short, synchronized movie around impact — clubhead approach
and early ball flight — as a visual record and for experimental vision work.

## At a glance

| Spec | Value |
|------|-------|
| Module | [InnoMaker OV9281](https://www.amazon.com/dp/B09WTP5GZH), ~$30 |
| Sensor | OV9281 monochrome global shutter, 1280 × 800 |
| Connection | CSI ribbon into the Pi 5's `CAM/DISP 1` port (nearer the USB ports) |
| Capture | High-speed mode around impact (~320 × 200), generated only when a shot is replayed |

## In the build

- Camera capture is **optional** — the launch monitor works without it.
- Enabled with `--camera-capture` at startup; the camera sits on the
  enclosure's camera front with its lens inline with the IWR6843.
- Camera position relative to the radar center is measured geometry that ends
  up in the camera models — pass it with
  `--camera-capture-lateral-offset-m`.

## Where to go next

- Camera fit and ribbon routing:
  [enclosure assembly](../get-started/enclosure_assembly.md#4-mount-modules-to-their-printed-parts).
- The archived [Camera and YOLO experiments](../legacy/development/camera-yolo.md)
  and [OV9281 high-speed camera guide](../legacy/camera/README.md) cover the
  capture pipeline, sensor offsets, and validation status.
