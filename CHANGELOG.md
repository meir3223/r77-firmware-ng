# Changelog

## 7.0.1

 * Fix RetroN 77 native DB9 paddle midpoint stop & jump regression introduced in 6.6.0 (`lib/sdl2/paddle-deadzone-fix.patch`: set `absinfo.flat = 0;` in `SDL_sysjoystick.c` instead of `absinfo.minimum + (absinfo.maximum - absinfo.minimum) / 100`, which produced a negative `-32113` flat value on R77's signed `-32768..32767` axes). Confirmed working on both original Atari 2600 paddles and Hyperkin Ranger.
 * Recommended paddle tuning (Options → Advanced Settings → Input → Devices & Ports): Sensitivity `146%`, Dejitter `2 / 2` for original paddles (or `0 / 0` for Hyperkin Ranger).

# 6.6.0

 * Keep multiple dump files when dumping to SD.
 * Add opt-out for overclocking
 * Update Stella
 * Remove deadzone from joystick
 * Switch to GCC10

## 6.1.2

 * Update Stella to 6.1.2
 * Create directory "games" on the SD card if it is missing

## 6.1.1

 * Update Stella to 6.1.1

## 6.1.0

 * Update Stella to 6.1.0

## 6.1-beta2

Second beta release of Stella 6 on the R77. Major changes:

 * R77 mini settings UI for easy access to the most common settings
 * Quick in-game command menu by pressing "4:3 / 16:9"
 * Menus can now be navigated by both joysticks and the console buttons
   (see the [documentation](https://github.com/stella-emu/stella/blob/master/docs/R77_readme.txt)
   in Stella for details)
 * 16:9 mode is now available again (via the command menu)
 * All changes to the settings are now saved immediatelly.
 * Paddles connected to the 9 pin port of the R77 now work without additional mappings
 * "Dejitter" filter for cleaning paddle input (enabled by default)

## 6.1-beta1

Initial release of Stella 6 on the R77
