---
icon: lucide/rocket
---

# Getting Started

OpenFlight is a DIY golf launch monitor: an OPS243-A Doppler radar for ball and
club speed, a TI IWR6843 for launch angle and club path, and a Raspberry Pi that
ties everything together and streams shots to your simulator. Every part is
off the shelf and everything is open source.

A minimal build — Pi (with its active cooler), enclosure, OPS243-A, and screen —
runs **about $530**, rising to **roughly $690** with the IWR6843 angle radar
for launch angle and club path. See the [parts list](parts.md) for the full
bill of materials with vendor links.

## Prerequisites

You'll need a 3D printer (or a print service) for the enclosure, a soldering
iron for a handful of joints, and the [tools and extras](parts.md#tools-and-extras)
listed with the parts.

## Build order

The hardware has real prerequisites — doing these out of order means redoing
work. Until the rebuilt guides exist, each step links to the archived guide.

1. **Order parts** — the [parts list](parts.md) with purchase links.
2. **Assemble the enclosure** — print the cases from the
   [enclosure repository](https://github.com/open-flight/openflight-enclosure),
   fit the heat-set inserts, and mount the modules
   ([enclosure assembly guide](enclosure_assembly.md)).
3. **Set up the Raspberry Pi** — install, configure, and auto-start, through
   the one-time rolling-buffer flash-persist step. Confirm you can capture
   with the OPS243 alone before adding anything else
   ([Pi setup guide](raspberry_pi.md)).
4. **Bench-test everything** — hook up the OPS243, IWR6843, screen, and
   camera bare on the bench; persist the OPS rolling buffer, flash the
   IWR6843, and verify the full shot pipeline before anything goes in the
   case ([bench testing guide](bench_testing.md)).
5. **Connect the OPS243-A to the Pi** on the GPIO UART — required before the
   IWR6843, which needs the USB bus
   ([OPS243 UART guide](../legacy/build/ops243-uart.md)).
6. **Add the IWR6843 angle radar** — wire, flash the firmware, mount, aim,
   and measure the geometry
   ([IWR6843 operator guide](../legacy/iwr6843/index.md)).

## After it's running

- **[Simulator connectors](../legacy/using/simulator/index.md)** — stream
  shots to GSPro, OpenGolfSim, PAR-TEE, and others.
- **[Battery power](../legacy/using/battery.md)** — run on the Geekworm
  UPS HATs.
- **[Cloud sync](../legacy/using/cloud-sync.md)** — push filtered sessions
  to FlightWeb.

!!! note "This site is being rebuilt"

    The links above point at the archived documentation while the new
    guides are written. Each new guide will replace its legacy link as it
    lands.
