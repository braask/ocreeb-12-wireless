# zmk-config – Ocreeb-12 Wireless

ZMK-konfiguration för Ocreeb-12 Wireless (nice!nano v2, 12 MX-hotswap, 2 rattar med tryck, LiPo).

* ZMK-version: låst till grenen `v0.3` (`config/west.yml`, `.github/workflows/build.yml`), som använder kortnamnet `nice_nano_v2`.
  ZMK `main` har gått över till Zephyr 4.x och byter kortnamn till `nice_nano//zmk`; uppgradera west.yml, build.yml och build.yaml samtidigt om du byter.
* Shield: `config/boards/shields/ocreeb12w/`
* Keymap: `config/ocreeb12w.keymap` (3 lager: Mac / Media / System). Användarinställningar: `config/ocreeb12w.conf`.

## Bygga
1. Skapa ett eget (privat/publikt) GitHub-repo och pusha innehållet i den här mappen.
2. GitHub Actions bygger automatiskt (`Actions` -> senaste körningen -> `Artifacts` -> `firmware.zip`).
3. Dubbelklicka reset (eller kortslut RST-öarna J2 två gånger snabbt) på nice!nano -> enheten `NICENANO` dyker upp -> kopiera `ocreeb12w-nice_nano_v2-zmk.uf2` dit.
4. `settings_reset-nice_nano_v2-zmk.uf2` rensar sparade Bluetooth-parningar vid behov.

Lokalt med Docker/west: se https://zmk.dev/docs/development/local-toolchain/setup

## Pinout (Pro Micro-numrering, `&pro_micro N`)
| Signal | Pin | nRF52840 |
|---|---|---|
| COL0..3 | 19, 18, 4, 5 | P0.02, P1.15, P0.22, P0.24 |
| ROW0..3 | 6, 7, 8, 9 | P1.00, P0.11, P1.04, P1.06 |
| ENC1 A/B | 21 / 20 | P0.31 / P0.29 |
| ENC2 A/B | 2 / 3 | P0.17 / P0.20 |

ROW3 används enbart av rattarnas tryckfunktion (ENC1 = RC(3,0), ENC2 = RC(3,3)).
Ratternas riktning: byt plats på `a-gpios`/`b-gpios` eller på `inc_dec_kp`-argumenten om vridningen går åt fel håll.
`steps`/`triggers-per-rotation` är satta för Bourns PEC11R-4215F-S0024 (24 pulser). För Alps EC11 med 20 lägen: 80 / 20.

## Lager
**Mac (0):** Cmd+C, Cmd+V, Cmd+Z, Cmd+Shift+Z / Spotlight, Mission Control, skärmdump område, lås skärm / makro "Terminal", ny flik, kopiera+klistra utan formatering, Cmd+Tab.
ENC1: volym (tryck = mute, håll = System-lagret). ENC2: zoom (tryck = växla Media-lagret).

**Media (1):** föregående/play/nästa/mute, Spaces vänster/App-fönster/Spaces höger, göm app, bakåt/framåt, stäng flik, avsluta app. ENC1: ljusstyrka, ENC2: gör om/ångra.

**System (2):** BT-profil 0-2, rensa BT, USB/BLE, växla utgång, nästa BT-profil, sys_reset, bootloader.
