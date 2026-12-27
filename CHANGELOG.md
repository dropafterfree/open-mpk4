# Changelog

Releases are named by the public version; the firmware version is what the bootloader screen and
`mpk4_flash.py` show (OPEN MPK4 firmware is 40.xx, Akai's own is 01.xx).

## Unreleased

- Stock firmware 01.43 is supported as the base image alongside 01.41 (both pinned; the newest found is used). Akai's
  Studio Instrument Collection installer from 1.3.0.8 no longer contains the firmware: `fetch_stock.py --from-file`
  takes Akai's MPK mini IV Firmware Updater (.dmg or .app) instead, and says so when an installer has none. A `.dmg`
  that is already mounted (for example while Akai's updater runs from it) is reused instead of failing with
  "Resource busy".
- Where the firmware lives: up to Studio Instrument Collection 1.2.0.9 it is the `FirmwareContent.pkg` component of
  the installer (01.41, what the default download reads); from 1.3.0.8 on it is only in the separate firmware updater
  package (01.43 and later).

## v1.0.0 (firmware 40.07)

First public release.

- 8-track looper with patterns and song; per-track MIDI channel and output (USB, DIN, both), mute, solo, polymeter
- Harmony: scales, 53 chord styles, chord pads coloured by function; changes heard at once on held notes
- Nine mod-wheel effects, one per track, picked with SHIFT + wheel: GLIDE, BLOOM, RISE, SHIMMER, SWELL, SPREAD,
  STRUM, DENSITY, STUTTER
- Step edit, arpeggiator, per-track MIDI effects, internal or followed clock with clock out
- Seven screen themes and the boot animation
- Note output rule: no stuck notes, whatever the effects do
- Tools: app packages with no Akai bytes, `fetch_stock.py`, flasher with dry run and `flash stock`

Firmware history before the public release: 40.01 bring-up, 40.02 first playable, 40.03 fixes, 40.04 boot
animation, 40.05 live re-voice, wheel UX, timer clock, 40.06 nine-effect wheel picker, per-track effects, latch on
keys, 40.07 note output rule, per-track sound, GLIDE curve.
