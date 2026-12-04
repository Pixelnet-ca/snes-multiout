PixelNet SNES Multi-Out breakout v1.0 (via-free) - ONE BOARD IN A 1-UP FRAME
=====================================================================

REQUIRED FABRICATION SETTINGS
  Board thickness ......... 1.6 mm
  Gold fingers ............ YES - HARD GOLD on the edge connector
  Hard gold thickness ..... min. 30 u-in (0.76 um)
  Edge connector bevel .... 45 degrees (chamfered edge, finger side only)
  Surface finish (rest) ... ENIG

OTHER SETTINGS
  Layers .................. 2
  Frame size .............. 32.5 x 47 mm (1 board, 20.5 x 25.6 mm, plus breakaway rails)
  Panelization ............ by customer, V-CUT: YES (see -VCUT.GML, 3 straight lines)
                            gaps beside the finger tongue are milled out
  Why a frame ............. PCBWay bevels gold fingers only if the finger edge is
                            >= 30 mm and the other side >= 45 mm
  Vias .................... none
  Holes ................... 1 PLATED, 2.6 mm finished (housing screw)
  Solder mask ............. BLUE (PixelNet colour)
  Silkscreen .............. white

GROUND
  The plated hole has a copper ring on both sides tied to GND (pin 5 top,
  pin 6 bottom), so both grounds are joined on the board. One GND wire is enough.

FILES
  .GTL/.GBL copper  .GTS/.GBS solder mask  .GTO/.GBO silkscreen
  .GKO frame outline  -PTH.DRL plated hole  -VCUT.GML V-score lines

(c) 2026 PixelNet - pixelnet.ca. See NOTICE.md for the licence.

ORDER FORM - fill in exactly like this (PCBWay; JLCPCB needs 50 mm, use the panel there)
  Board type .............. Panel by Customer
  Different design ........ 1
  Size .................... 32.5 x 47 mm (whole frame)
  Quantity ................ 1 frame = 1 board (one frame per board you want)
  Layers .................. 2
  Panel / route process ... V-score
  Thickness ............... 1.6 mm
  Surface finish .......... Immersion gold (ENIG) + gold fingers with HARD GOLD
  Hard gold thickness ..... 30 u-in
  Gold finger beveling .... Yes, 45 degrees
  Solder mask ............. Blue
  Silkscreen .............. White
  Everything else ......... default (no vias on this board)
  For 8 or more boards the 2 x 4 panel zip is cheaper.

SEPARATING
  Snap off the back rail first, then the two side rails.
  Lightly sand the edges so the board slides into the PixelNet housing.
