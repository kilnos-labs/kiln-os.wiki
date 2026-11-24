# Changelog Highlights

*The main changes, in plain words.*

The full list is in the project's CHANGELOG.md.

## v1.0.0

- The first stable release. Every 1.x release keeps plugins, slicer profiles, your config files and the update path working.
- After you join a Wi-Fi network on the touch screen, its name and address show at once. A wrong password now says "Wrong password?".
- The setup wizard stays on screen when you put filament back into the IFS, and its IFS tuning copes with a filament that comes out.

## New since v0.0.61 (the release candidates)

- A fresh install starts with the touch calibration. If taps land in the wrong place, hold a finger still on the screen for 10 seconds to calibrate.
- **Settings > System > Return to Flashforge firmware** puts the stock firmware back, and can remove Kiln OS's settings too.
- NetworkManager runs Ethernet and Wi-Fi, and a saved network joins the first time.
- Kiln OS uses 252 MB of memory by default. On printers with 512 MB, **Settings > System > Extended memory** turns the rest on.
- Bed screw levelling: `BED_LEVEL_SCREWS_TUNE`.
- The IFS buttons home the printer first.
- A hung printer restarts by itself.
- Plugins: Happy Hare in the catalog, and plugins can bring Klipper modules and git submodules.
- Kiln's own boot loader, opt-in, from the recovery screen on known boards.
- A test channel for release candidates.
