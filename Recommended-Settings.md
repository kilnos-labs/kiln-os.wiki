# Recommended settings

These are the settings I use on my own AD5X every day. A new install starts with both off; turning them on is your choice.

## Klipper firmware on the IFS: on

The IFS normally keeps Flashforge's firmware. With Klipper's firmware, Klipper drives the IFS directly, and plugins that drive the IFS (Happy Hare, AFC) need it.

1. Allow the switch once, over SSH as root (`ssh root@<printer-ip>`): `touch /data/ad5x/ifs-switch.enable`
2. On the touch screen, turn on Settings > Advanced settings.
3. Settings > Devices > IFS firmware: switch to Klipper. Don't start a print during the switch. If the screen asks, unplug the IFS cable and plug it back in.

To go back, use the same screen and switch to stock.

## kiln-host: on

kiln-host is Klipper's host rewritten in Rust (still a test feature). Type `KILN_HOST_ON` in the console (Fluidd, Mainsail or the touch screen), and Klipper restarts on it. `KILN_HOST_OFF` goes back to the normal Python Klipper.

If a plugin you use can't run on kiln-host yet (Happy Hare and AFC, for example), Klipper starts on Python Klipper by itself. Nothing breaks.
