---
icon: lucide/radar
---

<p align="center">
<img src="assets/images/openflight-logo.svg" alt="OpenFlight logo" style="width:100%">
</p>

# OpenFlight

![OpenFlight v3 launch monitor](assets/Mathijs_OFlightV3.jpg)

**A golf launch monitor you build yourself.** An OPS243-A Doppler radar measures
ball and club speed; a TI IWR6843 mmWave radar measures launch angle and club
path; a Raspberry Pi ties them together and streams shots to your simulator.

Everything here is open source, and every part is off the shelf.

## What each radar measures

| Metric | Source | Notes |
| --- | --- | --- |
| Ball speed | OPS243-A | Rolling-buffer I/Q, FFT mode extraction |
| Club speed | OPS243-A | Pre-impact window of the same capture |
| Launch angle | IWR6843 | LCMF-v1 over the raw radar cube |
| Launch direction | IWR6843 | Horizontal plane |
| Club path | IWR6843 | Pre-impact frames |
| Spin rate | OPS243-A | **Experimental** — not used for carry by default |
| Carry | Computed | RK4 trajectory with drag and Magnus |

## About this rebuild

The documentation is being rebuilt from scratch. The previous guides —
build steps, setup, simulator connectors, and the full hardware
reference — are still available under **[Legacy](legacy/index.md)** in
the navigation below.
