# SiCK-68 ZMK config (HW-954 / nice!nano v2)

Handwired SiCK-68, 9 rows x 8 columns, COL2ROW diodes. Built against ZMK **v0.3**
(pinned in `config/west.yml` and `.github/workflows/build.yml`).

## Build (GitHub)
Every push builds the firmware. Open the **Actions** tab, pick the latest run, and download the
`firmware` artifact; it contains the `.uf2` for `sick68` on `nice_nano_v2`.

## Build (local)
In your ZMK checkout, match the version first (`git checkout v0.3`, then `west update`), then from `zmk/app`:

    west build -p -b nice_nano_v2 -- -DSHIELD=sick68 -DZMK_CONFIG="/path/to/zmk-config/config" -DZMK_EXTRA_MODULES="/path/to/zmk-config"

The firmware lands in `build/zephyr/zmk.uf2`.

## Flash
1. Bootloader mode: short RST to GND twice quickly, or once ZMK is running press **Fn + \\**.
2. Copy the `.uf2` onto the USB drive that appears (often called NICENANO). The board reboots by itself.

## Files
- `boards/shields/sick68/sick68.overlay`: pins, matrix, physical layout
- `config/sick68.keymap`: base and Fn layers
- `config/sick68.conf`: sleep, battery reporting, NFC pins as GPIO
- `build.yaml`: what GitHub Actions builds

## Fn layer
| Key | With Fn |
|---|---|
| 1 … = | F1 … F12 |
| ~ | Print Screen |
| Del / Home / End | Page Up / Page Down / Insert |
| Q W E R T | Bluetooth profile 0–4 |
| Z | Clear current Bluetooth profile |
| X | Toggle USB / Bluetooth output |
| C | Power LED on/off |
| \\ | Bootloader (for flashing) |
| ] | Reset |
| Space / M | Play-pause / Mute |
| ↑ ↓ ← → | Volume up / down, previous / next track |
