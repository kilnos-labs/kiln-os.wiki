# Settings Guide

Every setting in Kiln OS, where to find it, and what it does for your printer. It's a long page: use your browser's find (Ctrl+F) or the contents below, and skip what you don't need.

New to Kiln OS? Start with [[Quick Setup|Quick-Setup]], then come back here when you want to change something.

**Contents**

- [Touch screen settings](#touch-screen-settings)
  - [Display](#display) · [Appearance](#appearance) · [Touch & Input](#touch--input) · [Sound](#sound)
  - [Printer group: Kiln OS settings](#printer-group-kiln-os-settings)
  - [Printing](#printing) · [Devices](#devices) · [Safety & Alerts](#safety--alerts) · [Connection](#connection)
  - [Language & Time](#language--time) · [System](#system) · [Updates and Help](#updates-and-help)
  - [Settings on other screens](#settings-on-other-screens)
- [Settings in config files (`local.cfg`)](#settings-in-config-files)
  - [Print start](#print-start) · [Prime line](#prime-line) · [IFS and colour changes](#ifs-and-colour-changes) · [End of print and idle](#end-of-print-and-idle) · [Other options](#other-options)
- [Commands](#commands)
- [Plugins](#plugins)
- [Fluidd and updates](#fluidd-and-updates)
- [Advanced: SSH-only switches](#advanced-ssh-only-switches)

---

# Touch screen settings

Open **Settings** from the touch screen's navigation bar. The settings are grouped under three headings: SCREEN, PRINTER and HELIXSCREEN. Defaults below are Kiln OS's.

## Display

| Setting | What it does | Default |
|---|---|---|
| Screen Rotation | Turns the picture to match how the screen is mounted. Applies after a restart. | Normal |
| UI Scale | Makes everything bigger (easier to hit) or smaller (fits more). Applies after a restart. | Automatic |
| Screensaver after | Starts the screensaver after this long without a touch, so the panel doesn't show one still picture for hours. | 10 minutes |
| Display Sleep | Turns the screen off after this long without a touch. Saves power and panel life. | 20 minutes |
| Screensaver | Which animation runs while idle. Only the ones this board draws smoothly are listed. **Test Screensaver** shows it now. | Flip Clock |
| Sleep While Printing | Lets the screen sleep during a print. Turn off to watch progress from across the room. | On |
| Chamber light off when the screen sleeps | **Kiln OS:** the chamber light goes off with the screen, but stays on during a print. Good for a printer in a living room or bedroom. | Off |

The AD5X backlight is only on or off, so there's no brightness or dimming setting.

## Appearance

| Setting | What it does | Default |
|---|---|---|
| Dark Mode | Light or dark colours. | On |
| Theme Colors | Pick a colour theme (18 to choose from) and preview it; **Edit** changes single colours. | helixscreen |
| Animations | Screen transitions. Off makes the screen feel faster on this board. | Off |
| Widget Labels | Text under the icon-only tiles on the home screen. | Off |
| Toolhead Style | Which toolhead drawing the screen uses. | Auto |
| G-code Preview | How print files are previewed: 2D layers or thumbnail only. | Auto |
| Z Movement | Whether the screen draws the bed or the nozzle moving in Z. The AD5X bed moves. | Auto |
| Bed Mesh Render | Bed mesh drawn in 3D or as a 2D heat map. | Auto |

## Touch & Input

| Setting | What it does | Default |
|---|---|---|
| Touch Calibration | Tap the targets so taps land where you press. If the screen is so far off you can't reach this, **hold a finger still anywhere for 10 seconds** and the calibration opens. | — |
| Show Touch Points | Draws a ripple where each touch lands. Helps to see an offset. | Off |
| Scroll Engage Distance | How far a finger moves before a press becomes a scroll. Higher makes taps on lists safer. | 10 px |
| Long Press Time | How long to hold for a long press. Raise it if long presses fire by accident. | 500 ms |
| Allow Home Screen Editing | Long-press the home screen to move, add or remove tiles. **Kiln OS:** off, so the home screen can't be changed by accident. | Off |
| Number Pad Layout | Phone (1 2 3 on top) or Calculator (7 8 9 on top). | Phone |
| Scroll Guard | Ignores the tap that can fire when you lift your finger after scrolling. | Off |
| Scroll Buttons | Up/down buttons beside long lists, so you can page without dragging. **Kiln OS:** on. | On |
| Hardware Keyboard | Hides the on-screen keyboard while a USB keyboard is plugged in. Only shown then. | Off |

## Sound

Two parts: the screen's own sounds (taps and alerts), and Kiln OS's printer sounds played on the printer's speaker.

| Setting | What it does | Default |
|---|---|---|
| Sounds | The screen's own sounds, on or off. Volume, UI Sounds (taps), Sound Theme and Preview appear when it's on. | Off |
| Printer Sounds | **Kiln OS:** sounds for print events, played by the printer. | On |
| Printer Volume | **Kiln OS:** volume of the printer sounds. | 70 |
| Power On, Print Started, Print Finished, Print Failed, Print Cancelled, Print Paused, Filament Auto-Refill | **Kiln OS:** one row per event: pick a sound or Off; the play button plays it. Put your own MIDI files in the `midi` folder of the printer config (create it in Fluidd) and they show up here. | Power On and Print Cancelled: Off; the rest have a sound |

## Printer group: Kiln OS settings

The PRINTER group holds the printer's own settings. These rows are Kiln OS's:

| Setting | What it does | Default |
|---|---|---|
| Run Setup Wizard | Runs the time zone, nozzle size and printer setup steps again (self-check, PID, bed mesh, vibration, filament, IFS tuning, purge box, Z offset, bed soak, save). Use it after a nozzle change, moving the printer or new parts. See [[Quick Setup|Quick-Setup]]. | — |
| Nozzle Size | The nozzle fitted: 0.2, 0.25, 0.4, 0.6, 0.8 or 1.0 mm. The prime line, purge lengths and first-layer test follow it. Klipper restarts, then the screen offers the nozzle PID, the Z offset test and Save. | 0.4 |
| Purge Box | Moves the nozzle over the purge box at the back. If it misses, use the arrows until it's over the box, then **Accept**. | — |
| Bed Heat Soak | **Bed heat soak before the Z check:** after a cold start the bed keeps moving for minutes once it's hot; with this on, each print waits the measured time first, for a more even first layer. **Calibrate** measures that time for a bed temperature (60-110 °C, from a cold, empty bed, 15-35 minutes). The calibrated times are listed. | On |
| Filament Auto-Refill | **Auto-refill:** when a spool runs out mid-print, the printer switches to a slot with the same material and colour and carries on. **Colour match:** Exact, Similar or Any colour. **Tool to slot:** *Slot per file* uses the slot the file asks for; *Auto colour* uses whichever loaded slot has the same material and nearest colour, so older files still print with what's loaded. Slots need material and colour set. | Off; Similar; Slot per file |
| Plugins | Turn printer plugins on or off, update, remove or install them. Each change asks first and restarts Klipper. Not during a print. See [Plugins](#plugins). | — |

The other rows in this group, **Printer**, **Printing**, **Devices**, **Safety & Alerts** and **Connection**, are below.

**Printer** (the Printer Manager) lets you rename the printer as the screen shows it, pick its picture, and set the model (FlashForge Adventurer 5X).

## Printing

| Setting | What it does | Default |
|---|---|---|
| Machine Limits | Live speed and acceleration limits (max velocity, acceleration, square corner velocity) and the extrude speed for load/unload. Changes last until the printer restarts, except the extrude speed. | from Klipper |
| Motion | The Jog screen: layout, jog speeds (XY 100 mm/s, Z 10 mm/s), the distance per tap for each ring, and how high the nozzle lifts before moves from the bed map. | — |
| Retraction Settings | The printer's own retraction, used only when the slicer has "use firmware retraction" on (zMod and Bambufy profiles do). Lasts until Klipper restarts; for a lasting change see [Other options](#other-options). | 0.7 mm at 35 mm/s |
| Enclosure | Whether the printer is enclosed. The AD5X counts as enclosed. | Auto |
| Multi-Filament System Management | The IFS settings and actions: see [Settings on other screens](#settings-on-other-screens). | — |
| Material Temperatures | Edit the preheat presets for each material: nozzle and bed temperature, and an optional preheat macro. | per material |
| Allow cold load/unload | Load and unload even with a cold nozzle, for macros that heat it themselves. | Off |
| Cool nozzle after filament ops | Turns the nozzle heater off after a load or unload. | On |
| Edit filament on insert | Opens the slot editor when you put in a new spool, so you set its material and colour (auto-refill and colour matching need them). **Kiln OS:** on. | On |
| Number slots from 0 | Counts slots and tools from 0 (like T0 in G-code) instead of 1. | Off |
| Timelapse | Timelapse settings (frame rate, mode, auto-render). Only shown with the timelapse plugin installed. | — |
| Macro Buttons | Which macro each quick button and standard action runs (load, unload, purge, clean nozzle, bed level, heat soak, park...). Empty turns that action off. | Kiln OS's macros |

## Devices

| Setting | What it does | Default |
|---|---|---|
| Hardware Health | Lists hardware the screen expected but didn't find, or found new. **Ignore** or **Save** each one. | — |
| Camera | Live camera view. Only with a camera plugged in. | — |
| Print photos | Saves a camera photo after layer 2 and at the end of each print, shown in print history. Only with a camera. | — |
| Fans | Lists the fans; tap one to rename it. | — |
| Sensors | Every sensor and its role. The toolhead filament sensor is set as the runout sensor. **Enable Monitoring** turns runout detection on or off. | Monitoring on |
| LED Settings | Chamber light: on at start, start brightness, and automatic colour by printer state (where the light supports it). | Off |
| Chamber light fitted | Hides all light controls if no light is wired. | On |
| IFS firmware | **Kiln OS:** which firmware the IFS runs, Flashforge's or Klipper's, with a switch button. Only needed for plugins such as Happy Hare. Hidden until turned on over SSH (see [Advanced](#advanced-ssh-only-switches)). | Hidden |
| Power Devices | Smart plugs and relays set up in Moonraker. Only shown when there are some. | — |
| Spoolman | Connects the screen to a Spoolman server. For IFS slots linked to Spoolman spools, Kiln OS's Spoolman plugin is the tested route: see [Plugins](#plugins). | — |

## Safety & Alerts

| Setting | What it does | Default |
|---|---|---|
| E-Stop Confirmation | Asks before an emergency stop. | On |
| Cancel Escalation | Turns a cancel that doesn't respond into an emergency stop, after the **Escalation Timeout** (15-120 s). | Off (30 s) |
| Confirm before running macros | Asks before a tapped macro runs. | On |
| Print Completion Alert | What happens when a print ends: Off, a notification, or an alert. | Alert |
| On-screen Alerts | Which messages pop up: all, warnings and errors, or errors only. | All |

## Connection

| Setting | What it does | Default |
|---|---|---|
| Network Settings | Wi-Fi on/off, join a network, forget one, test the connection, add a hidden network; Ethernet status. If you turn Wi-Fi off, it stays off after a restart. | Wi-Fi on |
| Printers | Printer switcher and adding printers. Not needed for a single AD5X. | — |
| Host | The address the screen talks to. **Leave it as it is**: changing it disconnects the screen from its own printer. | 127.0.0.1:7125 |
| API Key | A Moonraker API key. Not needed on Kiln OS. | none |

## Language & Time

| Setting | What it does | Default |
|---|---|---|
| Language | Screen language: English, 中文, 日本語, Deutsch, Español, Italiano, Русский, Português, Türkçe. | English (or what you picked in the wizard) |
| Timezone | Your time zone, for clocks and print times. | set in the wizard |
| Time Format | 12- or 24-hour clock. | 12 Hour |

## System

| Setting | What it does | Default |
|---|---|---|
| Security | A 4-6 digit PIN for the screen, and **Auto-lock** after the idle time. Stops others from using the printer. | No PIN |
| Performance | Live CPU, memory and board load (view only). | — |
| Storage | What fills the printer's storage, with **Clean up** buttons. | — |
| Share Usage Data | Sends anonymous usage data to the HelixScreen project. | Off |
| Log detail | **Kiln OS:** how much the logs keep. *Short* is enough day to day. Switch to *Extended* before you reproduce a problem for a bug report; logs fill faster. | Short |
| Restart HelixScreen | Restarts the touch screen program only. | — |
| Boot into recovery | **Kiln OS:** restarts into the recovery system, which installs an update from a USB stick or from its web page (port 8080). Not during a print. | — |
| Return to Flashforge firmware | **Kiln OS:** restarts into the recovery system, which offers to put Flashforge's firmware back. Nothing changes until you confirm there. | — |
| Extended memory | **Kiln OS:** lets the system use all 512 MB from the next start, on boards that have it (256 MB is used by default). Not needed for normal use. If a start with it fails, it switches itself off again. | Off |
| Factory Reset | Resets all touch screen settings and starts the setup wizard again. | — |

## Updates and Help

- **Updates:** shows "Managed by your firmware". The touch screen is updated together with Kiln OS, from Fluidd: see [[Updates]].
- **Help & About:** the welcome tour, Discord link, guides, and **About** (versions, eMMC and processor details). **Upload Debug Bundle** is turned off in Kiln OS; attach logs to a GitHub issue instead.

## Settings on other screens

**Filament screen > IFS > Settings**

| Setting | What it does |
|---|---|
| Auto-Refill, Colour match, Tool to slot | The same settings as under **Settings > Filament Auto-Refill**. |
| Tune IFS | Tunes the IFS feed speed and the load and unload distances, then shows the results ("Not tuned" means the stock values). Homes first. Not during a print. See [[Fine Tuning|Fine-Tuning]]. |
| Pre-feed slot 1-4 | Feeds a spool up to the toolhead ahead of time, for faster first loads. |
| Home, Recover, Abort | IFS actions. |

**Print screen > Tune** (during a print)
- Print speed and flow rate, live for this print, with a reset to 100%. Tap the readout to switch between % and mm/s.
- **Z offset** arrows (0.005-0.05 mm): the arrows follow the nozzle, and every change is saved for the next print.
- The print preview can be switched to the live camera.

**Home screen**
- With **Allow Home Screen Editing** on, long-press to move, add or remove tiles. Some tiles have their own options in edit mode: for example which macro a button runs, or a camera tile's rotation and flip.

**Console** (Advanced > Console): options to hide temperature reports and firmware noise.

---

# Settings in config files

Some settings live in the printer's config files, which you edit in **Fluidd > Configuration**. The rule is simple:

- **Put your changes in `local.cfg`.** It's read last, so it wins over everything, and updates never touch it.
- After saving, send `RESTART` in the console.
- Don't edit the files in `macros/` to change a value: an update that changes one of them replaces it. Your edited copy is kept as a `.bak` file, and the screen tells you (`CONFIG_BACKUPS` lists them).

To change a macro's variable, give its section and the variable in `local.cfg`, for example:

```
[gcode_macro PRINT_START]
variable_mesh_every_print: 0
```

**Other files you'll see:**

| File | What it is | Edit it? |
|---|---|---|
| `local.cfg` | Your own settings | **Yes** |
| `printer.cfg` | Includes, and the saved bed mesh | Rarely |
| `ad5x-tuning.cfg` | PID and vibration results from the wizard | Delete a section to undo it |
| `variables.cfg` | Saved values: Z offset, IFS tuning, purge box, sounds, soak... | No: change these with commands |
| `nozzle.cfg` | Nozzle size | No: use **Settings > Nozzle Size** |
| `unit.cfg` | Your printer's own values, copied once from stock | No |
| `plugins.cfg` | Which plugins are on | Use **Settings > Plugins** |
| `moonraker.conf` | Moonraker settings, such as Spoolman's server | When a plugin says so |
| `macros/*.cfg` | Kiln OS's macros | No: override in `local.cfg` |

## Print start

Under `[gcode_macro PRINT_START]` in `local.cfg`:

| Variable | What it does | Default |
|---|---|---|
| `variable_mesh_every_print` | 1 measures the bed before every print. 0 uses the saved full mesh and only checks the bed centre, like stock: faster, for a bed you trust. | 1 |
| `variable_adaptive_mesh` | 1 measures only the print area. 0 measures the whole bed. | 1 |
| `variable_soak_per_degree` | Without a soak calibration: seconds to wait per °C the bed had to heat. 0 = no wait. | 3 |
| `variable_soak_max` | The longest soak wait, in seconds. | 600 |
| `variable_retract` | mm pulled back after the purge at the box. | 3 |

In a file's `PRINT_START` line: `LEVEL=0/1` (mesh for this print), `ADAPTIVE=0/1`, `SOAK=<seconds>`.

## Prime line

Every print draws a short prime line in front of the objects. Under `[gcode_macro _PRIME_LINE]` in `local.cfg`:

| Variable | What it does | Default |
|---|---|---|
| `variable_prime_line` | 1 draws the line; 0 turns it off (your slicer's purge line, or zmod-compat's `LINE_PURGE`, can draw instead). | 1 |
| `variable_length` | Line length, mm | 60 |
| `variable_height` | Height above the bed, mm | 0.3 |
| `variable_width` | Width, mm (0 = 2.5 × nozzle) | 0 |
| `variable_flow` | Extrusion multiplier | 1.0 |
| `variable_speed` | Speed, mm/min | 600 |
| `variable_gap` | Distance from the objects, mm | 5 |
| `variable_margin` | Distance from the plate edge, mm | 2 |

## IFS and colour changes

Under `[ifs]` in `local.cfg`, unless it says "command":

| Setting | What it does | Default |
|---|---|---|
| Measured flush (command) | `IFS_PURGE_TEST` then `IFS_PURGE_RESULT`: measures exactly how much to flush at a colour change. See [[Fine Tuning|Fine-Tuning]]. | not set |
| `flush_length` | Flush per round when nothing is measured, mm | 90 |
| `flush_speed` | Flush speed, mm/min. A bigger nozzle can go faster (480 on a 0.6). | 300 |
| `purge_rounds` | Rounds per swap. 0 picks 1 or 2 from the two spools' colours, like stock. | 0 |
| `sensor_purge` | Purges much less, checked against the toolhead sensor. Only with a prime tower in the slicer. | False |
| `prime_length` | mm fed on a swap without purge (when the slicer purges). Thin first tower lines: raise it; blobs: lower it. | 12 |
| `prime_at_print` | From layer 2, prime on the prime tower instead of at the box (with the nopoop plugin). | True with nopoop |
| `prefeed_on_insert` | Feeds a new spool up to the toolhead when you put it in, like stock does at power-on. Never during a print. | True |
| `default_temp`, `temp_<material>` | Nozzle temperature used to load and unload an idle printer, e.g. `temp_pla: 215`. Heating starts at once. | 220; PETG/ABS 250, TPU/silk 230 |
| Auto-refill (command) | `IFS_AUTO_REFILL ENABLE=1 MATCH=similar`. Use the command (or the screen), not `local.cfg`: once set, the saved value wins. | Off |
| Tool map mode (command) | `IFS_MAP_MODE MODE=fixed` (T0-T3 are slots 1-4) or `loaded` (each tool goes to the loaded slot with the same material and nearest colour). | fixed |
| Purge box position (command) | `TRASH_OFFSET X= Y=` (or `DX=`/`DY=`, `MOVE=1` to go there, `RESET=1`). Same as **Settings > Purge Box**. | stock position |
| Slot material and colour (command) | `IFS_SET_MATERIAL SLOT=1 TYPE=PETG COLOR=FF0000 TEMP=245`. Same as the Filament screen; also works in a slicer's start G-code. | — |

The load and unload lengths, speeds and timeouts are also `[ifs]` options. Leave them alone unless troubleshooting: **Tune IFS** sets the important ones for you.

**Who purges, printer or slicer:** by default the printer purges at the box on every swap. With the `nopoop` plugin (on by default), a file can choose instead: `SAVE_VARIABLE VARIABLE=use_trash_on_print VALUE=0` in the slicer's start G-code means the prime tower cleans, `2` means the slicer flushes at the box itself, `1` is the default. zMod's nopoop profiles set it themselves.

## End of print and idle

| Setting | What it does | Default |
|---|---|---|
| `HEATER_IDLE_TIMEOUT MINUTES=n` (command) | Minutes without activity before heaters and motors switch off (at least 5). | 30 |
| `[gcode_macro END_PRINT]` `variable_unload_filament: 1` | Cuts and unloads the filament at the end of each print (zmod-compat, like zMod's `remove_filament`). | 0 |
| Power-loss resume | While printing, the print's progress is saved every 10 s. After a power cut, `RESUME_INTERRUPTED CONFIRM=1` carries on with the print; `CLEAR_INTERRUPTED` forgets it. Don't move the bed or head in between. | always on |

## Other options

In `local.cfg`:

| Setting | What it does | Default |
|---|---|---|
| `[firmware_retraction]` `retract_length`, `retract_speed`, `unretract_extra_length`, `unretract_speed` | The printer's retraction for files that use firmware retraction (G10/G11). | 0.7 mm, 35 mm/s |
| `[extruder]` `pressure_advance` | Pressure advance for all filaments. Most slicers set it per filament instead. | 0.04 |
| `[ad5x_setup]` `pid_nozzle_temp`, `pid_bed_temp` | Temperatures the wizard tunes the heaters at. | 220, 60 |
| `[gcode_macro START_PRINT]` `variable_line_purge` | zMod files: draw zMod's purge line when Kiln OS's prime line is off. | 1 |
| `[gcode_macro SET_ACTIVE_SPOOL]` `variable_spoolman: 1` | Passes slicer spool changes to Spoolman. Only with a `[spoolman]` section in `moonraker.conf`. | 0 |

---

# Commands

Type these in the console (Fluidd, or the touch screen's console). The ones marked ★ are also on the touch screen.

| Command | What it does |
|---|---|
| `SETUP_WIZARD` ★ | Opens the setup wizard on the touch screen |
| `SETUP_WIZARD_STEP STEP=<name>` | Runs one wizard step: `selfcheck`, `pid`, `mesh`, `shaper`, `filament`, `ifs`, `trash`, `zoffset`, `soak`, then `finish` to save |
| `SET_NOZZLE_SIZE SIZE=0.6` ★ | Sets the nozzle size and restarts Klipper |
| `BED_SOAK_CALIBRATE BED=80` ★ | Measures the bed soak time at that temperature (cold bed) |
| `BED_SOAK_ENABLE ENABLE=0/1` ★ | Bed soak off or on |
| `AUTO_FULL_BED_LEVEL` | Measures and saves a full bed mesh |
| `BED_LEVEL_SCREWS_TUNE` | Tells you how far to turn each bed screw |
| `IFS_TUNE` ★ | Tunes IFS swaps; `IFS_TUNE_RESET` undoes it |
| `IFS_PURGE_TEST FROM=1 TO=2` | Prints purge dots to measure the colour-change flush; then `IFS_PURGE_RESULT DOT=n` |
| `IFS_SET_FLUSH LENGTH=60` / `RESET=1` | Sets or clears the flush directly |
| `IFS_SET_MATERIAL SLOT=n TYPE= COLOR= TEMP=` ★ | Sets a slot's material, colour and temperature |
| `IFS_AUTO_REFILL ENABLE=1 MATCH=similar` ★ | Auto-refill on, with a colour match |
| `IFS_MAP_MODE MODE=loaded` ★ | Tools follow loaded colours instead of fixed slots |
| `IFS_PREFEED CHANNEL=n` ★ | Feeds a slot up to the toolhead |
| `IFS_FIND_HEAD_SLOT` | Finds which slot the filament in the toolhead came from, and unloads it |
| `IFS_SET_CHANNEL CHANNEL=0` | Tells the printer the toolhead is empty (after you pulled filament out by hand) |
| `TRASH_OFFSET DX= DY= MOVE=1` ★ | Moves the purge box position |
| `SET_GCODE_OFFSET Z_ADJUST=-0.02` ★ | Changes the Z offset; saved for the next print |
| `HEATER_IDLE_TIMEOUT MINUTES=15` | Idle time before heaters turn off |
| `ENABLE_PLUGIN NAME=` / `DISABLE_PLUGIN NAME=` / `LIST_PLUGINS` ★ | Plugins on, off, list |
| `INSTALL_PLUGIN NAME=notify ENABLE=1` / `UPDATE_PLUGIN` / `REMOVE_PLUGIN` ★ | Install, update or remove a catalog plugin |
| `SOUND_SETUP` ★ | Shows or changes the printer sounds (`VOLUME=`, `ENABLE=`, `<event>=<file>`) |
| `PLAY_MIDI FILE=complete.mid`, `M300` | Plays a sound |
| `LOG_MODE MODE=extended HOURS=24` ★ | More detailed logs for a while, before reproducing a bug |
| `CONFIG_BACKUPS` | Lists macro files an update replaced, and their backups; `ACK=1` clears the notice |
| `KILN_MEMORY_MODE ENABLE=1` ★ | Extended memory from the next start (512 MB boards) |
| `RESUME_INTERRUPTED CONFIRM=1` | Resumes a print after a power cut |

Many of these are also buttons in Fluidd's macro panel, under "System".

---

# Plugins

**Settings > Plugins** on the touch screen turns plugins on and off, and installs the catalog ones. Changing a plugin restarts Klipper, and it can't be done during a print.

**Built in:**

| Plugin | What it adds | Default |
|---|---|---|
| zmod-compat | zMod's macro names (`START_PRINT`, `END_PRINT`, `_GOTO_TRASH`, `LINE_PURGE`, `M600`, pause at a layer...), so files sliced with zMod profiles print unchanged | On |
| nopoop | zMod's purge modes: lets a file choose prime tower, slicer flush or printer purge | On |
| bambufy-compat | Bambufy profiles' macros (`_NOPOOP`, fan scaling). Needs zmod-compat. | Off (on if you came from zMod with Bambufy) |
| recommend | zMod's recommended values: slower probing, lower mesh travel height, gentler corners. Run the Z offset step again after turning it on. | Off |

**From the catalog** (installed from their own GitHub repositories, updated from Fluidd):

| Plugin | What it adds |
|---|---|
| Notifications (kiln-notify) | Print notifications with a camera photo, to Telegram, Discord, ntfy, e-mail and more. Set up with `NOTIFY_SETUP URL="..."`, test with `NOTIFY_TEST`. |
| Timelapse (kiln-timelapse) | Timelapse videos of your prints, in Fluidd's Timelapse tab. |
| Spoolman (kiln-spoolman) | Links each IFS slot to a spool in your Spoolman server, so filament use is tracked. Needs a Spoolman server and a `[spoolman]` section in `moonraker.conf`. `SPOOLMAN_SET_SLOT SLOT=1 SPOOL=12`. |
| Happy Hare | Happy Hare drives the IFS instead of Kiln OS's own IFS support. Maintained by its author, not by Kiln OS. Needs the IFS switched to Klipper firmware first. While it's on, Kiln OS's IFS commands, IFS tuning and the wizard's IFS step are gone. |

If a plugin stops Klipper from starting, `DISABLE_PLUGIN NAME=<name>` still works from the console. Writing your own plugin: see `docs/plugins.md` and `docs/plugin-api.md` in the repository.

---

# Fluidd and updates

| Setting | What it does |
|---|---|
| **Software Updates > Kiln OS** | Installs new Kiln OS releases in 3 to 6 minutes. Checks once a day, or press refresh. Not during a print. See [[Updates]]. |
| **Update channel** | *stable* (default) offers only full releases. *test* also offers release candidates. Switch with `curl -X POST 'http://PRINTER/machine/kiln_os/channel?channel=test'` (or `=stable`) from a computer on your network, then press refresh. Switching back never downgrades. |
| **Klipper, Moonraker, Fluidd entries** | Tested updates for these between Kiln OS releases. |
| **Plugin entries** | Each installed catalog plugin updates here. |
| **Cameras** | Up to two USB cameras appear by themselves. Rename, flip and rotate them in Fluidd's camera settings. |
| **Touch screen in the browser** | Fluidd lists the touch screen as a camera called "screen": you can see and tap it from your browser. Anyone on your network can use it. |

---

# Advanced: SSH-only switches

These are for experienced users, over SSH as root. Most are a file under `/data/ad5x/`: create it (`touch`) to turn the switch on, delete it (`rm`) to undo, and they take effect at the next start. Read `docs/deviations-from-stock.md` in the repository first: it lists the risk of each change.

| Switch | What it does |
|---|---|
| `ad5x-kernel mainline on` / `off` | Starts the newer mainline Linux 7.3 instead of 6.6 (opt-in). A failed start falls back to 6.6 by itself. |
| `ifs-switch.enable` | Shows the **IFS firmware** switch on the touch screen, to move the IFS to Klipper firmware (needed for Happy Hare). |
| `network.conf` | Ethernet: `MODE=static` with `ADDRESS=`, `GATEWAY=`, `DNS=` (default DHCP). |
| `network-legacy` | Uses the old network setup instead of NetworkManager. |
| `wifi.disable` | No Wi-Fi at all. |
| `camera.conf` | Camera resolution and frame rate (`RESOLUTION=1920x1080`, `FPS=`), or `CAMERA=off`. Default 1280×720, 15 fps. |
| `screen.conf` | The touch screen in the browser: `SCREEN=off`, `FPS=`, `QUALITY=`. |
| `logo.jpg` | Your own boot logo (800×480 JPEG). |
| `watchdog.disable` | Turns off the watchdog that restarts a frozen printer. Not recommended. |
| `recovery-update.disable` | Stops Kiln OS from updating the recovery system. |
| `plugins-root/.off` | Skips all plugin start-up scripts (if one keeps the printer from working). |

**Kiln's own boot loader** (opt-in) is installed from the recovery screen: **Reboot / Power > Install Kiln's boot loader**. It is offered only on known boards and asks twice. Updates never install it. See `docs/own-boot-loader.md` in the repository.

**Going back to stock:** **Settings > System > Return to Flashforge firmware**. See [[Install]].
