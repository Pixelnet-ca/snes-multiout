PixelNet SNES Multi-Out breakout beta v3 (via-free) - PANEL 2 x 4 (8 boards)
=====================================================================

REQUIRED FABRICATION SETTINGS
  Board thickness ......... 1.6 mm
  Gold fingers ............ YES - HARD GOLD on the edge connector
  Hard gold thickness ..... min. 30 u-in (0.76 um)
  Edge connector bevel .... 45 degrees on BOTH long panel edges (fingers face out)
  Surface finish (rest) ... ENIG

OTHER SETTINGS
  Layers .................. 2
  Panel size .............. 82.0 x 70.20 mm (8 boards, 20.5 x 25.6 mm each)
  Panelization ............ by customer, V-CUT: YES (see -VCUT.GML, 5 straight lines)
                            19 mm breakaway rail between the two rows
                            gaps between the finger tongues are milled out
  Order number (JLCPCB) ... 'Specify a location': placeholder JLCJLCJLCJLC on the
                            bottom of the breakaway rail, not on any board
  Vias .................... none
  Holes ................... 8 PLATED (1 per board), 2.6 mm finished (housing screw)
  Solder mask ............. BLUE (PixelNet colour)
  Silkscreen .............. white

GROUND
  The plated hole has a copper ring on both sides tied to GND (pin 5 top,
  pin 6 bottom), so both grounds are joined on the board. One GND wire is enough.

FILES
  .GTL/.GBL copper  .GTS/.GBS solder mask  .GTO/.GBO silkscreen
  .GKO panel outline  -PTH.DRL plated screw holes  -VCUT.GML V-score lines

(c) 2026 PixelNet - pixelnet.ca. See NOTICE.md for the licence.

ORDER FORM - fill in exactly like this (PCBWay; JLCPCB uses the same values)
  Board type .............. Panel by Customer
  X-out allowance ......... Not Accept
  Different design ........ 1
  Size (sets) ............. 82 x 70.2 mm (whole panel)
  Quantity (sets) ......... 1 set = 8 boards (5 sets = 40 boards)
  Layers .................. 2
  Panel / route process ... V-score
  Thickness ............... 1.6 mm
  Surface finish .......... Immersion gold (ENIG) + gold fingers with HARD GOLD
  Hard gold thickness ..... 30 u-in
  Gold finger beveling .... Yes, 45 degrees
  Solder mask ............. Blue
  Silkscreen .............. White
  Vias .................... none on this board (via option doesn't matter)
  Order number (JLCPCB) ... 'Specify a location' (placeholder on the breakaway rail)
  Everything else ......... default
  Look: PixelNet-SNES-MultiOut-beta-v3-render-blue.png

SEPARATING
  Snap the rail off first, then snap between the columns.
  Lightly sand the edges so the board slides into the PixelNet housing.
