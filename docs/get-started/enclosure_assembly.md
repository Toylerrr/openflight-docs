---
icon: lucide/box
---

# Enclosure Assembly

OpenFlight lives in a printed case: a rear shell, a radar front, a camera
front, a screen bezel, and feet. Print one of each (plus a small adapter when
you skip the UPS), fit heat-set inserts, mount every module to its printed
part, close the case — then attach feet.

All printed parts, CAD models, and drawings live in the
**[OpenFlight Enclosure repository](https://github.com/open-flight/openflight-enclosure)**.
This page is the assembly path for a standard build; the repo's docs cover
every variant and rear-I/O opening in depth.

## 1. Pick your printed parts

You need **one shell, one screen bezel, one radar front, one camera front +
retainer, one set of feet**, and an adapter only in the table-cases below.
Print from each part's **`stls/<part>/v1/`** folder — not `experimental/`, and
`eol/` files are withdrawn designs.

| Part | Choose | STL |
|------|--------|-----|
| Shell | Match your power board | `stls/shell/v1/Shell-x1202.stl` (X1202 UPS **or no UPS**), `Shell-x1206.stl` (X1206), `Shell-x12-a1.stl` (**x1209 only**) |
| Pi adapter | No UPS: yes — recommended. X1209: required | `stls/adapters/v1/x1202 Pi Adapater.stl` / `stls/adapters/v1/x1209 PI Adapater.stl` (filenames keep the original "Adapater" spelling) |
| Screen bezel | Match your panel | Hosyond 7" (1024×600) → `stls/screen/v1/Screen-1024x600.stl`; Raspberry Pi Touch Display 2 (7") → `stls/screen/v1/Screen-RPI-Display-2.stl` |
| Radar front | No-fill (current) | `stls/radar/v1/Front-Radar-No-Fill.stl` — open in front of the radars (RF-friendly, flashable after mounting) |
| Camera front | Sound-detector strip (current) | `stls/camera/v1/Front-Camera-Sound-Detector.stl` **and** `stls/camera/v1/Sound-Detector-Retainer.stl` |
| Feet | Solid for a flat desk; adjustable to level or tilt | `stls/feet/v1/Feet-Solid.stl` / `stls/feet/v1/Feet-Adjustable.stl` |

!!! warning

    Never print `Shell-x12-a1` without the x1209 adapter — that shell has no
    Pi mount of its own. And with the X1202 UPS board, print `Shell-x1202`
    alone; the UPS fills the shell, no adapter.

**A typical parts-list build** — Pi 5, Hosyond 7" screen, X1206 UPS, solid
feet:

- `stls/shell/v1/Shell-x1206.stl`
- `stls/radar/v1/Front-Radar-No-Fill.stl`
- `stls/camera/v1/Front-Camera-Sound-Detector.stl` + `Sound-Detector-Retainer.stl`
- `stls/screen/v1/Screen-1024x600.stl`
- `stls/feet/v1/Feet-Solid.stl`

For the full decision tree, compatibility matrix, and screen-variant tables,
see [Choosing a variant](https://github.com/open-flight/openflight-enclosure/blob/main/docs/choosing-a-variant.md).

!!! note "The sound-detector pocket"

    The current camera front includes a pocket for the SEN-14262 sound
    detector and its retainer. If your build doesn't use the sound trigger,
    print both parts anyway and simply leave the pocket empty — it changes
    nothing else in the assembly.

## 2. Print

Minimum bed: **220 × 190 mm** (the shell is the largest part).

| Setting | Starting point |
|---------|----------------|
| Material | PETG or ASA |
| Layer height | 0.2 mm |
| Nozzle | 0.4 mm |
| Walls | 3–4 |
| Infill | 15–20% |
| Supports | Tree — shell, camera strip, and radar front all need them |

**Orientation:**

| Part | Print orientation |
|------|-------------------|
| Shell | Flat on its back (rear of the enclosure on the bed); supports required, tree recommended |
| Radar front | On its back; **tree supports required** |
| Camera strip and screen bezel | Face on the build plate (cosmetic face down); camera strip needs tree supports |
| Sound-detector retainer | Flat, the 2.5 mm plate on the bed; no supports |

These settings are a starting point, not a validated profile — check
orientation against the CAD stills in the
[assembly docs](https://github.com/open-flight/openflight-enclosure/blob/main/docs/assembly.md)
before committing filament.

## 3. Fit the heat-set inserts

Install inserts with a soldering iron, pressed square to the boss and flush
with the plastic. Never drive a screw into bare plastic in a hole meant for
an insert. You need **M3 × 4 mm**, **M2.5 × 4 mm**, and **M2 × 4 mm** short
knurled brass inserts (see the
[Required hardware](https://github.com/open-flight/openflight-enclosure/blob/main/docs/hardware.md)
page for counts per part).

**In the shell:**

| Location | Insert | What mounts there |
|----------|--------|-------------------|
| Rear wall of the cavity (4 bosses) | **M2.5** | UPS / Pi (or the Pi adapter) |
| Floor corner bosses (4) | **M3** | Adjustable feet only — skip all four with solid feet |
| Three floor bays (2 per populated bay) | **M2.5** | Adafruit modules — skip empty bays |
| Around the rim | **None — through-holes** | The ten case screws pass through into insert holes in the fronts |

**In the printed fronts:**

| Part | Inserts |
|------|---------|
| Radar front | **12 × M3** — 4 OPS, 4 IWR, 4 case mounting |
| Camera front | **2 × M3** (case) + **4 × M2** (2 OV9281 camera, 2 sound-detector retainer) |
| Screen bezel | **4 × M3** (case), plus **4 more** for the panel on the 1024×600 bezel |
| Feet | None — adjustable feet screw into the shell's floor-corner inserts |

Fit the inserts **before** stacking boards. The Ethernet coupler and DC jack
clamp with the nuts they ship with; only the Ethernet flange needs two M3
screws (or self-tappers) into the rear Ø4.0 mm clearance holes.

## 4. Mount modules to their printed parts

Do this on the bench — not inside the closed case.

| Module | Mounts to |
|--------|-----------|
| Raspberry Pi, the UPS board (or the x1202/no-UPS adapter) | Shell |
| Adafruit modules | Shell floor bays |
| OPS243-A and IWR6843 | Radar front — the no-fill front leaves the radar faces open, so the IWR can also be flashed after mounting |
| OV9281 camera and (optionally) the sound detector | Camera front — camera screws in on its M2 inserts, sound board sits in the pocket and the printed retainer screws over it |
| Display | Screen bezel — 1024×600 panels use their four extra M3 inserts |

## 5. Cables to the Pi — before the fronts go on

With the board stack in the shell and the fronts still off, mate **every**
cable that must reach the Pi:

- Power — UPS, or the Pi adapter's feed
- Rear I/O — DC jack wiring, Ethernet coupler, and the rear power button (a **momentary** 12 mm push button; the power boards read how long it's held)
- Display — DSI cable to the Pi
- Camera — CSI ribbon to the Pi
- Radars — OPS (UART or USB as your build dictates) and IWR
- Sound detector, if fitted

You will not have room to mate these once the fronts are on.

!!! note "Camera ribbon cable — take care"

    On the current camera front the camera sits in line with the IWR, so the
    CSI ribbon routes around the radar module. Bend ribbon cables in smooth
    curves — never crease or sharply fold them — and don't force the cable
    when fitting the camera front. A damaged ribbon usually shows up as the
    camera not being detected: reseat both ends first, then replace the cable.

## 6. Close the case

Use the **10 case screws (M3×8, M3×10, or M3×12 — start with M3×10)** and a
**2.5 mm ball-end hex key with at least 90 mm of reach**; the heads sit deep
in the shell and a short driver won't reach. Tighten nothing fully until all
four pieces sit without pinch.

Close in this order:

1. **Radar front**
2. **Camera front** (sits over the radar front)
3. **Screen bezel** last

## 7. Feet

Fit feet last. Adjustable feet screw into the shell's four floor M3 inserts
and take the load — set them so the unit sits level and doesn't rock.

## Final checks

- All Pi cables seated and routed before the fronts were closed
- Fronts went on radar → camera → screen; case screws aren't pinching anything
- Display sits square in the bezel
- Camera and radar windows unobstructed
- Camera ribbon uncreased and the camera detected after closing
- Power connector doesn't stress the UPS board
- Unit sits level; adjustable feet (if used) carry the weight, not the shell corners
- IWR6843 flashed — the no-fill front allows flashing after mounting; see the
  [IWR6843 firmware steps on the Troubleshooting reference](../troubleshooting/index.md#iwr6843-angle-radar)

The printed parts are from the
[OpenFlight Enclosure repository](https://github.com/open-flight/openflight-enclosure)
— for the full per-part docs, rear-I/O opening dimensions, and CAD drawings,
start at its
[docs folder](https://github.com/open-flight/openflight-enclosure/tree/main/docs).
