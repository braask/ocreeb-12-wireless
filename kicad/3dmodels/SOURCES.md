# 3D models for Ocreeb-12 Wireless

## Real models

- `SW_Hotswap_Kailh_MX.step` — Kailh CPG151101S11 / MX hot-swap socket.
  Source: [kiswitch/kiswitch](https://github.com/kiswitch/kiswitch)
  (`library/3dmodels/3d-library.3dshapes/SW_Hotswap_Kailh_MX.stp`).
  Licence: dual MIT and CC-BY-SA 4.0 (copies in `licenses/`).
  Official body height 1.85 ± 0.1 mm and length 14.50 ± 0.15 mm:
  [Kailh CPG151101S11 product specification](https://www.kailhswitch.com/uploads/15927/files/CPG151101S11.pdf).

- 1N4148W (SOD-123), JST PH S2B-PH-K (horizontal 2-pin), and the 1x02
  2.54 mm pin header use the official KiCad 9 3D library
  (`${KICAD9_3DMODEL_DIR}/…`), CC-BY-SA 4.0 with the KiCad library exception.

- `RotaryEncoder_PEC11R-1215F-S0024.step` — detailed Bourns PEC11R, part
  PEC11R-1215F-S0024 (vertical 7 mm PC pins, 24 detents, 15 mm D-shaft,
  push switch, 24 ppr). Built with cadquery from the Bourns PEC11R
  datasheet: https://www.bourns.com/docs/Product-Datasheets/PEC11R.pdf
  Body 12.5 × 13.4 × 7.0 mm, mounting tabs to 14.0 mm overall, bushing
  Ø 7.0 × 5.0 mm (M7 × 0.75 thread not modelled; length from vendor
  specs for this series), shaft Ø 6.00 mm with a 4.50 mm D-flat on −X
  for the last 5 mm (LB), 0.5 mm tip chamfer. L = 15 mm is measured from
  the top of the body to the tip, so the physical tip is 22.0 mm above
  the PCB and the published 21.5 mm product height is to the start of
  the chamfer. Pins match this board's vertical footprint (A/C/B at
  y = −7.5, S1/S2 at y = +7.3, MP at x = ±6.15).
  The shaft is sized to the existing Knob.stl D-bore (Ø 6.10 × 4.60 mm).
  Do not use L = 20 mm (the shaft would go through the knob cap).
  The original Ocreeb-12 BOM listed PEC11R-4215F-S0024, which has the
  same shaft but a “4” (horizontal / rear-facing) pin style that does
  not match this wireless footprint.
  Also exported as `../../3d/encoder.step`.
  Regenerate with `python3 scripts/make_encoder_model.py` (cadquery).

## Placeholders (boxes / cylinders, cited dimensions only)

- `nice_nano_v2_placeholder.step` — 18.0 × 33.3 × 3.2 mm board plus a 9.0 × 1.0 mm
  USB-C overhang. XY from this project's `nice_nano_v2` F.Fab outline.
  Thickness 3.2 mm from Nice Keyboards ("Super Thin… only 3.2mm thick",
  mid-mount USB-C): https://nicekeyboards.com/nice-nano/
  No openly licensed detailed STEP was found. If the MCU is socketed rather
  than soldered flush, add the header height; this model is flush to the
  underside of the macropad PCB.

- `RotaryEncoder_EC11_placeholder.step` — superseded. Body 12.5 × 13.4 × 7.0 mm
  with a plain Ø 6 mm shaft ending 20 mm above the PCB (wrong L datum: L is
  measured from the body top, not the PCB). Footprints now use
  `RotaryEncoder_PEC11R-1215F-S0024.step`. Kept only for reference.

- `SW_MSK12C02_placeholder.step` — body 6.6 × 2.85 × 1.4 mm plus the
  1.30 × 1.60 mm side actuator from this project's F.Fab (EasyEDA/LCSC
  geometry). Height 1.4 mm from the LCSC C431540 catalogue
  (SHOU HAN MSK12C02, “Switch Height 1.4mm”, SMD 8×2.8 mm including tabs):
  https://www.lcsc.com/product-detail/C431540.html
  Actuator height is not listed separately, so 1.4 mm is used for both.

Mounting holes have no 3D body (they are holes in the board).
Regenerate non-encoder placeholders with `python3 scripts/make_3d_placeholders.py`
(requires cadquery).
