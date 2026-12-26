# PixelNet SNES Multi-Out — v1.1

Original PixelNet design: a via-free SNES multi-out PCB and a one-piece snap-in housing for
the NES front loader.

> **Front-loading NES only, for now.** The housing is made for the original front-loading NES. Other models, like the top loader, still have to be tested and may need a different housing.

## What changed in v1.1
- **Housing:** the space for the NES rear wall goes from 2.5 mm to **3.3 mm**. On a real NES the wall is about 3.0 mm thick, so the v1.0 hooks could not clip behind it.
- **Housing:** the two bottom hooks now reach 1.0 mm past the hole edge like the top ones (they reached 2.1 mm in v1.0).
- **PCB:** only the printed version text changed. v1.0 boards are electrically identical and fit the v1.1 housing.
- **Status:** v1.1 is checked in the 3D model; a test print in a real NES is still to come. If you printed a v1.0 housing, use the v1.1 file instead.

## What's here

| Path | What it is |
|---|---|
| `pcb/PixelNet-SNES-MultiOut-v1.1-1up-gerbers.zip` | **Single board in a 1-up frame** (32.5 × 47 mm) — order just the boards you need |
| `pcb/PixelNet-SNES-MultiOut-v1.1-gerbers.zip` | Bare single board (20.5 × 25.6 mm), for fabs that panelize it themselves |
| `pcb/PixelNet-SNES-MultiOut-v1.1-panel-2x4-gerbers.zip` | **Panel of 8** on V-score snap lines — cheaper per board |
| `pcb/README-FAB-1up.txt`, `pcb/README-FAB-panel.txt`, `pcb/README-FAB-single.txt` | Fab settings + order form, field by field |
| `housing/PixelNet-MultiOut-Housing-v1.1-PRINT-PACKAGE.zip` | **Send this to the printer** — STLs + one-page print order |
| `housing/PixelNet-MultiOut-Housing-v1.1-STL.zip` | Full housing package (STLs, cut template, hole gauge, assembly notes) |
| `pcb/*.png`, `housing/*.png` | Renders made from the production files (`-render-blue.png` = the ordered look) |

## PCB
- 6 gold fingers per side (2.54 mm pitch), each routed **on its own side** to a 4.5 × 2.2 mm pad: no vias.
- Top = odd pins (1 RED, 3 CSYNC, 5 GND, 7 Y, 9 CVBS, 11 L), bottom = even (2 GRN, 4 BLU, 6 GND, 8 C, 10 +5V, 12 R). Pin 1 is on the right with the fingers toward you, top side up.
- One plated 2.6 mm hole takes the housing screw and ties GND pin 5 (top) to pin 6 (bottom). Ring under mask; finger ends masked so a screw head can't short anything.
- Fab: 1.6 mm, hard gold fingers (≥ 30 µin), 45° bevel, ENIG, **blue** mask, **white** silk — see `pcb/README-FAB-1up.txt` / `pcb/README-FAB-panel.txt`.

### Order form (PCBWay — JLCPCB uses the same values)
| Field | Single board (1-up frame) | Panel of 8 |
|---|---|---|
| Board type | Panel by Customer | Panel by Customer |
| X-out allowance | — | Not Accept |
| Different design | 1 | 1 |
| Size | 32.5 × 47 mm (whole frame) | 82 × 93 mm (whole panel) |
| Quantity | 1 frame = 1 board | 1 set = 8 boards |
| Panel / route | V-score | V-score |
| Layers / thickness | 2 / 1.6 mm | 2 / 1.6 mm |
| Surface finish | ENIG + hard gold fingers 30 µin | ENIG + hard gold fingers 30 µin |
| Gold finger beveling | Yes, 45° | Yes, 45° |
| Solder mask / silkscreen | Blue / White | Blue / White |
| Everything else | default | default |

Why the frames: PCBWay only bevels gold fingers when the finger edge is at least 30 mm
and the other side at least 45 mm (JLCPCB wants 50 mm). The board itself is 20.5 × 25.6 mm,
so it ships in a breakaway frame (1-up) or a panel (each half 46.5 mm deep); snap the rails off.

![Blue / white render](pcb/PixelNet-SNES-MultiOut-v1.1-render-blue.png)

## Housing (NES front loader)
- Fits a **27.0 × 14.0 mm** hole (corners r 2.25) in the NES rear wall (about 3.0 mm thick; the hooks leave **3.3 mm**, v1.0 left 2.5 mm and did not clip on a real NES); same hole as other front-loader multi-out mods.
- 4 snap hooks (2 top, 2 bottom). Each hook is part of the plug opening's wall, so a plugged-in cable backs it up; catch faces lean 5°.
- PCB slides in from the back; one **M2.5 × 10** self-tapping pan-head screw for plastic (head ≤ 4.8 mm). Not #2 (too thin for the 2.0 mm pilot), not M2.6 (the plated hole is 2.6 mm).
- Order in **Somos Taurus** (PCBWay SLA, ~24 % elongation, no paint); backup **SLS nylon PA12**. Avoid UTR Imagine Black (6–9 % elongation, painted, HDT 46 °C).

## Tests before selling (first batch)
1. Cable plug fits snugly, key works, fingers make contact (RGB + audio on a scaler).
2. Hang ~5 kg from a plugged-in cable for 10 s; plug/unplug 50×.
3. Snap the housing in/out twice: no white stress marks at the hook roots.

## Sources of the dimensions
Nintendo's multi-out plug interface (opening size/shape, finger recess) and the NES rear wall
(27 × 14 mm cut) were **measured** from a third-party reference part only to get those
facts; nothing else was copied. Every shape, the routing are PixelNet's own.

## Licence
CC BY 4.0 — make, modify and sell with credit to PixelNet (pixelnet.ca). See `NOTICE.md`.
