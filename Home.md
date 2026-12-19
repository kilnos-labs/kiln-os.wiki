![Kiln OS: open firmware for 3D printers](images/kiln-lockup-dark.png)

# Kiln OS

*Free, open firmware for 3D printers.*

Kiln OS is a free replacement for the firmware that comes on a 3D printer. It is open: anyone can read how it works, and its parts are built from open software such as Klipper, Moonraker, Fluidd and HelixScreen. It runs the printer from a web page (Fluidd) and from the touch screen, and includes a recovery system that can bring the printer back if an update or start-up goes wrong. Installing it replaces the printer's firmware, so read the install page for your printer first and back up your files.

Kiln OS is not made by or endorsed by Flashforge, Elegoo or any other printer maker. Their names and their printers' names are their trademarks.

## Printers

- **Flashforge Adventurer 5X (AD5X)**: stable.
- **Flashforge Creator 5 / Creator 5 Pro**: experimental, no install files yet.
- **Elegoo Neptune 4 Max**: experimental, no install files yet.

Experimental means not for a printer you rely on. The full list, with who maintains each printer and where its documents are, is on the [project page](https://github.com/kilnos-labs/kiln-os#printers).

## Pages

These pages describe the AD5X.

- [[Install]]: how to install Kiln OS on an AD5X, and how to go back to stock.
- [[Quick-Setup]]: the first hour after installing: the setup wizard step by step, and what to check afterwards.
- [[Settings-Guide]]: every setting, where to find it, and what it does for your printer.
- [[Fine-Tuning]]: what to tune after setup for the best prints, in order.
- [[Updates]]: how to update Kiln OS from the Fluidd update button.
- [[IFS-Filament-Unit]]: what the AD5X's four-colour IFS does, and how to load, unload and swap filament.
- [[Kiln-Fire]]: slice and print from your phone with the Kiln Fire plugin.
- [[Troubleshooting]]: common problems and what to try first.
- [[Changelog-Highlights]]: the main changes in the last three releases.
- [[Hall-of-Bugs-ame]]: thank you to the people who report bugs.
- [[Sponsoring]]: how to sponsor Kiln OS, and what sponsoring does and doesn't mean.

## Found a bug?

Please report it on the GitHub Issues page: https://github.com/kilnos-labs/kiln-os/issues

A good report says which printer you have, what you were doing, what you expected, and what happened instead. If you can, add the log files from Fluidd (the Klipper log, and `wifi.log` for Wi-Fi problems). Do not post passwords or Wi-Fi keys in a report.

## Questions and chat

The Kiln OS Discord is for questions, prints, macros and mods: https://discord.gg/nyAj7VY9Eh

Bugs and feature requests still go on the GitHub Issues page above. That is where fixes are tracked, and a bug mentioned on Discord also gets a GitHub issue.

## Sponsoring

Kiln OS is a hobby project I work on for fun. If you'd like to say thanks, you can sponsor it at https://github.com/sponsors/djvalic. Sponsoring is a thank-you and always optional: it doesn't make issues or requests go any faster, and nothing is held back for sponsors. More on the [[Sponsoring]] page.
