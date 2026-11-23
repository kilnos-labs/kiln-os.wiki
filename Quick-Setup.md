# Quick Setup

What to do in the first hour after installing Kiln OS. The touch screen walks you through most of it with the **setup wizard**. This page explains each step, what you need to do, and what to check afterwards.

Short version:

1. Clean the bed plate and keep it empty.
2. Put filament into the IFS slots you use.
3. Follow the wizard on the touch screen and press **Save** at the end.
4. Check the slicer's start G-code.
5. Watch the first layer of your first print.

## Before you start

- **Plate:** clean and empty. The wizard probes the bed and prints a small test patch.
- **Filament:** in the IFS slots you plan to use. The IFS tuning and the first-layer test need it.
- **Time:** plan about 45 minutes, or a little over an hour with the optional bed soak calibration. Stay near the printer during the heating steps.

## When the wizard runs

- **New install:** it starts by itself at the first start.
- **Updates:** never start it.
- **Any time later:** **Settings > Run Setup Wizard** (in the PRINTER group). It asks first, then runs the time zone, nozzle size and printer steps again. Your other screen settings stay as they are.
- **One step only:** from the console in Fluidd, `SETUP_WIZARD_STEP STEP=<name>` (names below). If the step measured PID, vibration or bed mesh values, finish with `SETUP_WIZARD_STEP STEP=finish` to save them.

The wizard won't run during a print.

## The steps

On every printer step: **Start**, **Skip** (before it runs) and **Abort** (while it runs). A step that fails shows the reason with **Retry** and **Skip**; a finished step shows its result with **Run Again** and **Next**. Abort turns the heaters off at once.

| # | Step | What it does | What you do | Time |
|---|---|---|---|---|
| 1 | Touch calibration | Lines up taps with the screen | Tap the targets | 1 min |
| 2 | Language | Screen language | Pick one | — |
| 3 | Wi-Fi | Joins your network (optional) | Pick a network, type the password | 1 min |
| 4 | Connection | Connects the screen to the printer | Nothing, it's automatic | — |
| 5 | Time zone | The screen's clock | Pick your zone | — |
| 6 | Nozzle size | Tells the printer which nozzle is fitted | Pick 0.2 to 1.0 mm (0.4 is the factory nozzle) | 1 min |
| 7 | Self-check | Checks the boards, IFS, accelerometer, bed sensors, filament sensor, fans and heaters | Nothing | 1 min |
| 8 | PID tune | Tunes the nozzle and bed heaters for steady temperatures | Stay near the printer | 10-20 min |
| 9 | Bed mesh | Measures the bed's shape | Keep the bed clear | 4 min |
| 10 | Vibration compensation | Measures the frame's vibrations (input shaper) | Nothing; it's loud for a few minutes | 3 min |
| 11 | Filament | Records the material in each slot and what's in the toolhead | Pick each slot's material; set "Filament in the toolhead" (Auto is fine) | 1-5 min |
| 12 | IFS tuning | Finds the fastest reliable feed speed and the load and unload distances per slot | Filament in the slots you use | varies |
| 13 | Purge box | Checks the nozzle lines up with the purge box at the back | Use the arrows until it's over the box, then **Accept** | 1 min |
| 14 | Z offset: first layer | Prints a 30 mm test patch so you can set the first-layer height | Press **Closer** or **Away** while it prints, then **Accept** | 5 min |
| 15 | Bed soak (optional) | Measures how long the bed keeps moving after it heats up | Nothing; starts from a cold bed | 15-35 min |
| 16 | Summary | Shows all results | Check them | — |
| 17 | Save | Saves the results; Klipper restarts | Press **Save** | 1 min |

### Tips for the steps that need you

- **Self-check:** the fans show a warning ("ran 10 s"), not a pass. That's normal: the AD5X can't measure fan speed.
- **Filament:** if the toolhead still holds filament from your last print on the old firmware, leave it on **Auto**. Kiln finds which slot it came from and unloads it. If it can't tell, it asks you, or tells you to cut the tip and pull the filament out by hand.
- **Z offset:** watch the lines as the patch prints.
  - Gaps between lines, or edges lifting: press **Closer**.
  - Squashed or torn lines: press **Away**.
  - A press shows on the bed about 2 seconds later. Each run starts fresh just above the bed, so a too-low old offset can't crash the nozzle.
  - **New Patch** prints another one beside it. When the lines are flat and just touch, press **Accept**, remove the patch, then press **Done**.
- **Bed soak:** skip it if you're in a hurry. Prints still wait a sensible time after a cold start without it, and you can run it later from **Settings > Bed Heat Soak**.

### Don't skip Save

The PID, vibration and bed mesh results are only written when you press **Save** at the end. If you leave the wizard before that, those three are lost and the factory values stay. Everything else (Z offset, IFS tuning, purge box, materials, bed soak, nozzle size) is saved as soon as its step finishes.

If the Save result says **"Not in effect, overridden by: ..."**, one of your own config files sets the same value and wins. Remove that line from the file it names, then restart.

### What gets skipped if you skip

| Step skipped | What you get instead |
|---|---|
| PID tune | The factory PID values (measured on another printer) |
| Bed mesh | Prints still mesh the print area each time. But the Z offset test and the purge test need a saved full mesh, so run this step before them. |
| Vibration compensation | Factory values (measured on another printer) |
| IFS tuning | Stock swap speeds: slower colour changes, nothing breaks |
| Purge box | The position copied from your printer's stock settings |
| Z offset | The offset copied from your stock settings (check your first layer!) |
| Bed soak | A wait of 3 s per °C the bed had to heat, at most 10 minutes |

## After the wizard: a short checklist

1. **Nozzle size** matches the nozzle that's fitted: **Settings > Nozzle Size**. The prime line, purge lengths and first-layer test follow it.
2. **Slot materials and colours** on the Filament screen. Colours let the printer size each colour-change purge, and **Auto-Refill** needs both material and colour.
3. **Mesh range** in the summary. A large range, or one corner much higher or lower than the rest, means the bed screws need levelling: see [[Fine Tuning|Fine-Tuning]].
4. **Plugins:** **Settings > Plugins**. `zmod-compat` and `nopoop` are on by default, so files sliced with zMod profiles print unchanged.
5. **Slicer start G-code** (OrcaSlicer: Printer settings > Machine G-code):
   - Start: `PRINT_START BED=[bed_temperature_initial_layer_single] EXTRUDER=[nozzle_temperature_initial_layer] TOOL=[initial_tool]`
   - End: `PRINT_END`
   - Change filament: `T[next_extruder]`
   - G-code flavour: Klipper
   - Prime tower: off (the printer purges at the box)

   zMod and Bambufy profiles work unchanged; you don't have to switch.
6. **First print:** watch the first layer. If it's a little high or low, use the Z offset arrows on the print screen (Tune) or in Fluidd. Every change is saved for the next print.

## Settings worth a look on day one

These are all on the touch screen. The [[Settings Guide|Settings-Guide]] has the full list.

- **Settings > Display > Display Sleep** (default 20 min) and **Sleep While Printing**: turn sleep while printing off if you want to watch progress from across the room.
- **Settings > Display > Chamber light off when the screen sleeps**: handy if the printer stands in a living room or bedroom.
- **Settings > Language & Time > Time Format**: 12- or 24-hour clock.
- **Settings > Sound**: printer sounds for print start, finish, failure and pause, and their volume.
- **Settings > Filament Auto-Refill**: turn it on to let a backup spool take over when one runs out mid-print.
- **Settings > Bed Heat Soak**: on by default. Turn it off if you'd rather not wait after a cold start.
- **Settings > System > Security**: a PIN for the screen, if others might touch the printer.

Next: [[Fine Tuning|Fine-Tuning]], to get the best prints once everything works.
