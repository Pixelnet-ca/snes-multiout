# PixelNet SNES Multi-Out — BETA v3 (untested)

Original PixelNet design: a via-free SNES multi-out PCB and a one-piece snap-in housing for
the NES front loader. **Beta: not yet printed or tested — test before selling.**

## What's here

| Path | What it is |
|---|---|
| `pcb/PixelNet-SNES-MultiOut-beta-v3-panel-2x4-gerbers.zip` | **Order this** — 8 boards on a V-scored panel (PCBWay / JLCPCB) |
| `pcb/PixelNet-SNES-MultiOut-beta-v3-gerbers.zip` | Single board (fabs need ≥ 50 mm for gold fingers, so use the panel) |
| `pcb/README-FAB.txt` | Fab settings + order form, field by field |
| `housing/PixelNet-MultiOut-Housing-beta-v3-PRINT-PACKAGE.zip` | **Send this to the printer** — STLs + one-page print order |
| `housing/PixelNet-MultiOut-Housing-beta-v3-STL.zip` | Full housing package (STLs, cut template, hole gauge, assembly notes) |
| `pcb/*.png`, `housing/*.png` | Renders made from the production files (`-render-blue.png` = the ordered look) |

## PCB
- 6 gold fingers per side (2.54 mm pitch), each routed **on its own side** to a 4.5 × 2.2 mm pad: no vias.
- Top = odd pins (1 RED, 3 CSYNC, 5 GND, 7 Y, 9 CVBS, 11 L), bottom = even (2 GRN, 4 BLU, 6 GND, 8 C, 10 +5V, 12 R). Pin 1 is on the right with the fingers toward you, top side up.
- One plated 2.6 mm hole takes the housing screw and ties GND pin 5 (top) to pin 6 (bottom). Ring under mask; finger ends masked so a screw head can't short anything.
- Fab: 1.6 mm, hard gold fingers (≥ 30 µin), 45° bevel, ENIG, **blue** mask, **white** silk — see `pcb/README-FAB.txt`.

### Order form (PCBWay — JLCPCB uses the same values)
| Field | Value |
|---|---|
| Board type | Panel by Customer |
| X-out allowance | Not Accept |
| Different design | 1 |
| Size (sets) | 82 × 70.2 mm (whole panel) |
| Quantity | 1 set = 8 boards |
| Layers | 2 |
| Panel / route | V-score |
| Thickness | 1.6 mm |
| Surface finish | Immersion gold (ENIG) + gold fingers, hard gold 30 µin |
| Gold finger beveling | Yes, 45° |
| Solder mask / silkscreen | Blue / White |
| Everything else | default (no vias on this board) |

![Blue / white render](pcb/PixelNet-SNES-MultiOut-beta-v3-render-blue.png)

## Housing (NES front loader)
- Fits a **27.0 × 14.0 mm** hole (corners r 2.25) in the NES rear wall (**2.5 mm**); same hole as other front-loader multi-out mods.
- 4 snap hooks (2 top, 2 bottom). Each hook is part of the plug opening's wall, so a plugged-in cable backs it up; catch faces lean 5°.
- PCB slides in from the back; one #2 × 3/8" (or M2.5 × 10) self-tapping screw.
- Order in **tough/engineering resin** (JLC3DP or PCBWay SLA).

## Tests before v1.0
1. Cable plug fits snugly, key works, fingers make contact (RGB + audio on a scaler).
2. Hang ~5 kg from a plugged-in cable for 10 s; plug/unplug 50×.
3. Snap the housing in/out twice: no white stress marks at the hook roots.

## Sources of the dimensions
Nintendo's multi-out plug interface (opening size/shape, finger recess) and the NES rear wall
(2.5 mm, 27 × 14 mm cut) were **measured** from a third-party reference part only to get those
facts; nothing else was copied. Every shape, the routing are PixelNet's own.

## Licence
CC BY 4.0 — make, modify and sell with credit to PixelNet (pixelnet.ca). See `NOTICE.md`.
