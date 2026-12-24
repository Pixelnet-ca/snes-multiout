PixelNet Multi-Out Housing v1.1 - NES front loader
Original PixelNet design (c) 2026 PixelNet - pixelnet.ca - CC BY 4.0 (see NOTICE.md)
For the PixelNet SNES Multi-Out v1.1 PCB.

FILES
  PixelNet-MultiOut-Housing-v1.1-NES.stl the housing (3.3 mm space for the ~3.0 mm NES wall)
  PixelNet-MultiOut-Cut-Template.stl      lay on the case, trace the window
  PixelNet-MultiOut-Hole-Gauge.stl        file the hole until this just slides through

HOLE IN THE NES REAR WALL
  27.0 x 14.0 mm, corners rounded ~2.25 mm (same hole as other NES front-loader
  multi-out mods, so already-cut consoles fit too). The key notch of the opening goes UP.
  Cut inside the traced line, then file until the gauge slides through snugly.

ASSEMBLY
  1. Push the housing in from the outside until the 4 hooks click behind the wall.
  2. Slide the PCB in from the inside, TOP side up, until its shoulders touch the back.
  3. One screw from the top: M2.5 x 10 self-tapping pan head for plastic, head 4.8 mm
     max. It goes through the PCB's plated hole (also ties GND 5 + 6).
     Not a #2 (too thin for the 2.0 mm pilot), not M2.6 (the plated hole is 2.6 mm).

STRENGTH
  - 4 hooks, each one is part of the plug opening's wall: with a cable plugged in the
    plug sits right behind them, so a pull on the cable can't unhook them.
  - Catch faces lean back 5 deg: pulling locks them tighter. Each grips 1.0 mm of wall.
  - Hooks are 10 mm long with rounded roots, so they bend gently when snapped in.
  - Test before shipping: plug a cable, hang ~5 kg from it for 10 s, plug/unplug 50x,
    check for white stress marks at the hook roots.

ORDER (PixelNet standard)
  PCBWay SLA in Somos Taurus (about 24 % elongation at break), natural colour, no paint.
  Backup: SLS nylon PA12. Avoid UTR Imagine Black (6-9 % elongation, painted,
  HDT 46 C: brittle hooks and too soft in a warm NES). Parts as-is, no sanding.
  Print the template and gauge on any FDM printer (or add them to the order once).

PRINT IT YOURSELF (FDM): use PETG
  Why: tough enough for the snap hooks (PLA cracks), strong layer bonding (the hooks
  bend across layers), holds its shape in a warm NES (PLA softens ~55-60 C and loosens).
  Front face down, no supports, 0.12-0.2 mm layers, 4 walls, 40 %+ infill, nozzle on the
  hot side of the spool's range. PLA only for test fits; ABS/ASA ok if you print them well.
