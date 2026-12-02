# Ocreeb-12 Wireless

A wireless remake of [Ocreeb-12](https://github.com/sb-ocr/ocreeb-12) by [sb-ocr](https://github.com/sb-ocr). It keeps the same 12-key layout, two encoders and case outline, but replaces the original wired KB2040 / KMK board with a new PCB: a [nice!nano v2](https://nicekeyboards.com/nice-nano/), [ZMK](https://zmk.dev/) firmware and a LiPo battery.

Designed by Eeric Brask. PCB silkscreen: **Ocreeb-12 W v0.2**.

![Assembled macropad in the printed case, lid shown translucent](images/assembly-cutaway.png)

**Status:** boards have been ordered from JLCPCB with bottom-side SMD assembly. They have not been built or tested yet. The case has been 3D-printed in matte black PLA on a Bambu Lab A1.

## Features

- 81 × 87 mm, 1.6 mm two-layer PCB
- nice!nano v2 (nRF52840) on the underside, USB-C toward the board edge
- ZMK firmware with three layers (Mac, Media, System)
- 12 Kailh [CPG151101S11](https://www.kailhswitch.com/uploads/15927/files/CPG151101S11.pdf) hotswap MX sockets, all rotated the same way so north-facing LED / RGB MX switches line up
- Two rotary encoders with a push switch: Bourns **PEC11R-1215F-S0024** (vertical 7 mm PC pins, 15 mm D-shaft, 24 detents). The original Ocreeb-12 used PEC11R-4215F-S0024, which has the same shaft but a horizontal pin style that does **not** fit this footprint
- JST PH 2-pin battery connector and an MSK12C02 power switch
- No onboard LEDs
- Modified 3D-printed case with a battery shelf under the PCB

The production PCB in this repo is the “rows-matched” revision: sockets in rows 2 and 3 were rotated to match row 1.

![Bottom side before and after rotating rows 2 and 3](images/ocreeb12w-before-after-bottom.png)

## Repository layout

| Path | Contents |
| --- | --- |
| `kicad/` | KiCad 9 project for the rows-matched v0.2 PCB (schematic, board, footprints, 3D models) |
| `production/` | Gerbers, BOM and CPL ready for JLCPCB SMT |
| `case/` | Printable STLs (top, bottom, battery shelf, knobs) and a 3MF fit-check of the rows-matched board in the case |
| `firmware/zmk-config/` | ZMK user config (shield `ocreeb12w`, keymap, build workflow) |
| `images/` | Assembly and case-fit illustrations |

## Bill of materials

### JLCPCB SMT, bottom side only (27 parts)

All of these are on the bottom of the board (`production/ocreeb12w-CPL-jlc.csv`).

| Qty | Part | Designators | LCSC |
| ---: | --- | --- | --- |
| 12 | Kailh MX hotswap socket CPG151101S11 | SW1–SW12 | C41430893 |
| 14 | 1N4148W, SOD-123 | D1–D14 | C81598 |
| 1 | MSK12C02 SPDT power switch | SW13 | C431540 |

### Hand-soldered and off-board

These are not in the JLCPCB BOM.

| Qty | Part | Notes |
| ---: | --- | --- |
| 1 | nice!nano v2 | Underside, component side down, USB-C toward the board edge. A 2.5 mm header spacer matches the case USB opening. |
| 2 | Bourns PEC11R-1215F-S0024 | Top side. 15 mm D-shaft, 24 detents. Do not use the 4215F pin style. |
| 1 | JST PH 2-pin, S2B-PH-K-S (horizontal THT) | Underside, opening toward the battery. Pin 1 = BAT+ (marked `+`), pin 2 = GND (marked `−`). Trim the pins on the top to about 1 mm. |
| 1 | LiPo 3.7 V, 400 mAh, 35 × 25 × 5 mm, JST-PH | Sits in the printed shelf under the keys. Check polarity before connecting. |
| 12 | MX-compatible switches (3-pin or 5-pin) | Push into the hotswap sockets from above, through the case lid. |
| 6 | M2×6 screws, ISO 7380, head max Ø 3.5 mm | From under the board into the blind posts in the lid. A 6 mm length is what the fit-check drawing uses. |
| 1 | Reset at J2 (optional) | Two 2.54 mm pads; short them, or fit a 6×6 tactile switch. |

## Ordering at JLCPCB

1. Start a PCB order and upload `production/ocreeb12w-gerbers.zip`.
2. Set the board to **2 layers** and **1.6 mm** thickness (as in the KiCad project). Other options (colour, surface finish, quantity) are up to you.
3. Enable SMT assembly on the **bottom side only**. Every part in the CPL is on the bottom.
4. Upload `production/ocreeb12w-BOM-jlc.csv` and `production/ocreeb12w-CPL-jlc.csv`.
5. After the boards arrive, hand-solder the parts in the second table.

The KiCad DRC report in `kicad/drc-report.txt` is from this rows-matched board (24 November 2026) and reports 0 violations, 0 unconnected pads and 0 footprint errors.

## Case

Print from the STLs in `case/`:

- `Case Top - ocreeb12w.stl`
- `Case Bottom - ocreeb12w.stl`
- `battery-shelf.stl`
- `Knob.stl` (two copies)

The top and bottom are modified copies of the original Ocreeb-12 case, with a shelf for the battery under the keys and clearance for the nice!nano, USB-C and power switch. `case/ocreeb12w-montering-rows-matched.3mf` is a named-body assembly of the rows-matched board in that case, useful as a fit check. The drawing in `images/ocreeb12w-case-fit-check.png` shows 0.66 mm clearance between the rotated sockets and the shelf, and M2×6 screws in the lid posts.

The board hangs from six M2 posts in the **lid**, not from the bottom. The bottom is a closed tub. Suggested order: put the shelf and battery in the bottom, screw the finished board to the lid, push in the switches from above, close the case, then fit the knobs.

![Rows-matched board checked against the printed case](images/ocreeb12w-case-fit-check.png)

## Firmware (ZMK)

The config lives in `firmware/zmk-config/`. It is locked to ZMK **v0.3** (`config/west.yml` and the GitHub Actions workflow), which still uses the board name `nice_nano_v2`. The shield is `ocreeb12w`.

The pinout in the shield overlay was checked against this rows-matched KiCad PCB and matches it:

| Signal | nice!nano (Pro Micro number) | nRF52840 |
| --- | --- | --- |
| COL0…3 | D19, D18, D4, D5 | P0.02, P1.15, P0.22, P0.24 |
| ROW0…3 | D6, D7, D8, D9 | P1.00, P0.11, P1.04, P1.06 |
| ENC1 A / B | D21 / D20 | P0.31 / P0.29 |
| ENC2 A / B | D2 / D3 | P0.17 / P0.20 |

The matrix is wired col2row. Encoder switches sit on ROW3 (ENC1 = row 3 col 0, ENC2 = row 3 col 3). `steps` and `triggers-per-rotation` are set for a 24-pulse PEC11R. If an encoder turns the wrong way, swap `a-gpios` / `b-gpios` (or the keymap `inc_dec_kp` arguments).

The default keymap is aimed at macOS:

- **Mac (0):** clipboard and window shortcuts; ENC1 is volume (press to mute, hold for the System layer); ENC2 is zoom (press to toggle the Media layer)
- **Media (1):** playback, Spaces, browser and app controls; ENC1 is brightness, ENC2 is redo / undo
- **System (2):** Bluetooth profiles, USB/BLE output, reset and bootloader

### Building and flashing

The workflow file is inside `firmware/zmk-config/.github/`. GitHub Actions will **not** pick it up from this monorepo automatically. To use the official ZMK user-config build:

1. Create a separate GitHub repository and copy the contents of `firmware/zmk-config/` to its root (so that `build.yaml`, `config/` and `.github/workflows/build.yml` sit at the top level).
2. Push. Under **Actions**, download `firmware.zip` from the latest run.
3. Double-tap reset on the nice!nano, or short the J2 pads twice quickly. A `NICENANO` drive should appear.
4. Copy `ocreeb12w-nice_nano_v2-zmk.uf2` to that drive.
5. `settings_reset-nice_nano_v2-zmk.uf2` clears stored Bluetooth bindings if you need a clean pairing.

A local build with West is documented at [ZMK’s toolchain setup](https://zmk.dev/docs/development/local-toolchain/setup).

More detail, including the Swedish-language original notes, is in [`firmware/zmk-config/README.md`](firmware/zmk-config/README.md).

## Credits and license

This project is a derivative of **[Ocreeb-12](https://github.com/sb-ocr/ocreeb-12)** by **sb-ocr**, released under the [GNU General Public License v3.0](LICENSE). The original is a 12-key macropad with two encoders, underglow and KMK on an Adafruit KB2040.

The wireless PCB, ZMK configuration and case modifications are © 2026 Eeric Brask, and are also licensed under GPL-3.0.

The Kailh MX hotswap 3D model comes from [kiswitch/kiswitch](https://github.com/kiswitch/kiswitch) (MIT and CC-BY-SA 4.0; copies in `kicad/3dmodels/licenses/`). Other model sources are listed in [`kicad/3dmodels/SOURCES.md`](kicad/3dmodels/SOURCES.md).
