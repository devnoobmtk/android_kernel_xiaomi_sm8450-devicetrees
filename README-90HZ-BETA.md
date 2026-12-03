# Experimental 90 Hz mode for ingres (BETA)

**Branch:** `beta/90hz` — based on `lineage-24.0` (the normal kernel branch, **not** the
6.6 beta kernel).

This branch adds a third display timing (`timing@2`) to the `l10-42-02-0a` AMOLED panel
used by the POCO F4 GT / Redmi K50 Gaming. The stock tree only exposes 60 Hz and
120 Hz.

## What changed

- `qcom/display/display/dsi-panel-l10-42-02-0a-dsc-cmd.dtsi`
  - new `timing@2` with `qcom,mdss-dsi-panel-framerate = <90>`
  - frame-rate switch sequence: `2F 03`, `6F 0A`, `C0 01` (plus the same page/CC/CE
    sequence used by the 120 Hz mode)
  - matching `nolp` command sequence and vendor (`mi,`) timing block
- `qcom/display/display/ingres-sde-display-mtp.dtsi`
  - new `timing@2` with the same PHY timings as the existing modes

The frame-rate register values were taken from sibling `42-02-0a` panels that ship a
real 90 Hz mode, where `2F 03` = 90 Hz, `2F 02` = 120 Hz and `2F 01` = 60 Hz.

## Status: BETA — not hardware-validated

This is an incremental experiment. It has **not** been tested on a device. Possible
symptoms if the panel rejects the command sequence: blank screen, flicker, wrong
colors after a refresh-rate switch, or AOD/flat-mode glitches. The vendor (`mi,`)
flat-mode and HBM commands for the new mode are inherited from the 120 Hz timing and
still need validation.

## How to try it safely

1. Keep a known-good boot image and use `fastboot boot` (temporary, never flash) for
   the first test. Know the Power + Volume Down recovery combo.
2. Point `device/xiaomi/sm8450-common` display configuration at this branch (see the
   beta local manifest in the device tree fork) and build.
3. After boot, check:
   - `adb shell dumpsys display | grep -i refresh`
   - Settings → Display → refresh rate list should offer 60 / 90 / 120 Hz
   - switch between all three modes, check AOD, flat mode and HBM
4. If anything looks wrong, go back to `lineage-24.0` — no partition is rewritten by
   `fastboot boot`.

## Rollback

Use the `lineage-24.0` branch of this repository. The beta is opt-in only.

## Credits

Device tree and panel configuration originate from kingD2N's ingres tree and
upstream LineageOS/Ingres-Centre work. This fork only adds the experimental timing.
