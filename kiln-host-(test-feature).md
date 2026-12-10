# kiln-host (test feature)

kiln-host is Klipper's host program rewritten in Rust. It does the same job as the normal Python Klipper (klippy): it reads your config, plans the moves and talks to the printer's boards. It needs less memory and CPU.

It is a test feature. From v1.3.0-rc2 it is on by default on the AD5X, and off on other printers until their maintainer has tested it. Python Klipper stays on the printer as the fallback. If kiln-host can't run your setup, or it stops, the printer runs Python Klipper and prints as usual.

## Who runs it

- **AD5X on v1.3.0-rc2 or later:** kiln-host runs unless you switched it off. If you switched it off before, it stays off after updates.
- **Other printers:** Python Klipper, until the printer's maintainer has tested kiln-host on it.

If something looks wrong, switch it off and send me a bug report with the files below.

## Switching it on and off

- **On the touch screen:** Settings > System > **Rust Klipper host (test)** (from v1.3.0-rc2). It shows which host runs, and "(default)" when you haven't changed the setting.
- **In the Fluidd or Mainsail console:** `KILN_HOST_ON` switches it on, `KILN_HOST_OFF` goes back to Python Klipper. Klipper restarts each time.
- **To see the state:** `KILN_HOST` says which host runs now and, if Python Klipper runs although kiln-host is switched on, why.

Switching is refused while a print runs or is paused, while an update runs and while the IFS firmware is being switched.

## What the fallback does

- **When Klipper starts**, Kiln OS checks your config and plugins first. If a plugin or a config section can't run on kiln-host yet, Python Klipper starts instead, and printing works as usual. The reason (for example the plugin or the config line) shows on the screen's switch and in `KILN_HOST`. If you switched kiln-host on yourself, Fluidd and Mainsail also show it as a warning.
- **If kiln-host stops** (during startup, or later, for example at a restart with a config it can't run), Python Klipper takes over. The warning says so and points to `/run/ad5x/kiln-host.err`.

When you turn off the plugin that kept kiln-host off, type `KILN_HOST_ON` again (or restart Klipper) and the choice is made again.

## What isn't ported yet

The list changes with each version, so I don't copy it here. Over SSH, `kiln-host --unported` prints what kiln-host can't run today: Klipper modules without a port and sensor types it can't read. The [kiln-host docs](https://github.com/djvalic/kiln-os/blob/development/docs/kiln-host.md) explain the checks.

## Which host printed a job

From v1.3.0-rc2, each print's entry in the print history has a **Klipper host** field: Python Klipper or kiln-host.

## Reporting a bug

Open an issue on [GitHub](https://github.com/djvalic/kiln-os/issues) and attach:

- `klippy.log` (Fluidd or Mainsail: the logs folder in the file list).
- `/run/ad5x/kiln-host.err`, over SSH: `ssh root@<printer-ip> cat /run/ad5x/kiln-host.err`. It is cleared when the printer restarts, so get it first.
- The print's history entry (the **Klipper host** field shows which host it ran on).
- What `KILN_HOST` prints in the console.

## More

- [docs/kiln-host.md](https://github.com/djvalic/kiln-os/blob/development/docs/kiln-host.md): how it works in detail (development branch, as kiln-host is an rc feature).
- [djvalic/kiln-host](https://github.com/djvalic/kiln-host): the Rust source.
