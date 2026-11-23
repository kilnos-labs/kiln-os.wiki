# Fine Tuning

Once the [[Quick Setup|Quick-Setup]] is done and the printer prints, these steps get the most out of it. Work through them in order, and only as far as you need: most printers print well after step 2.

Each step says whether it's a **Kiln OS** feature, plain **Klipper**, or a **slicer** setting, and how to undo it.

Commands go in the **console** in Fluidd (or on the touch screen). Lasting changes to config values go in **`local.cfg`** (Fluidd > Configuration). Updates never touch `local.cfg`, and it wins over every other file. After editing it, send `RESTART`.

## 1. First layer (Z offset) — Kiln OS

**When:** gaps between first-layer lines or lifted edges mean the nozzle is too high. Squashed, rough or torn lines mean it's too low.

**How:**
- **During a print:** use the Z offset arrows on the print screen (**Tune**) or in Fluidd. Every change is saved, so the next print starts with it.
- **With a test patch:** `SETUP_WIZARD_STEP STEP=zoffset`, the same patch as in the wizard.

**Saved in:** `variables.cfg` (`zoffset`). More negative means closer to the bed.

**Undo:** `SET_GCODE_OFFSET Z=<old value>`.

## 2. Bed heat soak — Kiln OS

**When:** the first layer is right on a warm printer but off after a cold start, especially at a bed temperature you haven't calibrated.

**Why it happens:** the bed keeps warming and moving for minutes after its sensor reads the target. Kiln OS measures how long this takes on your printer, and each print waits that long before it checks Z.

**How:** **Settings > Bed Heat Soak**, pick the temperature, **Calibrate**. Or `BED_SOAK_CALIBRATE BED=80`. Start from a cold bed (below 40 °C) with the bed empty. It takes 15 to 35 minutes. Run it once for each bed temperature you use, for example 60 for PLA and 80 for PETG.

**Saved in:** `variables.cfg` (`ad5x_bed_soak`), per temperature.

**Turn it off:** **Settings > Bed Heat Soak**, or `BED_SOAK_ENABLE ENABLE=0`. The calibration stays saved. If your slicer heats the bed (`M190`) before `PRINT_START`, add `SOAK=0` (or a number of seconds) to the `PRINT_START` line.

## 3. Bed screws and bed mesh — Kiln OS + Klipper

Every print already measures the print area before it starts, so you rarely need to do anything here. Do this when:
- the wizard's mesh range is large, or one corner is high or low;
- you've moved the printer, or taken the plate or bed off;
- a print start warns: "centre moved ... since the mesh; re-run BED_MESH_CALIBRATE".

**How:**
1. **Level the screws (only if a corner is off):** `BED_LEVEL_SCREWS_TUNE`. It heats, probes at each screw and tells you how far to turn each one ("00:15" is a quarter turn). Repeat until they're close.
2. **Make a new full mesh:** `AUTO_FULL_BED_LEVEL` (heats the bed to 60 °C, measures the whole bed, saves).

**Options (`local.cfg`):**
```
[gcode_macro PRINT_START]
variable_mesh_every_print: 0   # use the saved mesh instead of measuring each print
variable_adaptive_mesh: 0      # measure the whole bed each print, not just the print area
```

**Don't add KAMP.** Kiln OS already meshes the print area. KAMP's `Adaptive_Meshing.cfg` replaces Kiln's mesh command and loses the bed sensor reset and the saved centre height.

## 4. Heater PID — Klipper, run by Kiln OS

**When:** the temperature swings or overshoots; after changing the nozzle, heater or thermistor; or if you skipped the wizard's PID step.

**How:** `SETUP_WIZARD_STEP STEP=pid` (both heaters), then `SETUP_WIZARD_STEP STEP=finish`. After a nozzle change, `HEATERS=extruder` tunes only the nozzle. Plain `PID_CALIBRATE HEATER=extruder TARGET=220` followed by `SAVE_CONFIG` works too.

**Saved in:** `ad5x-tuning.cfg`.

**Undo:** delete the `[extruder]` or `[heater_bed]` section from `ad5x-tuning.cfg`, then `RESTART`.

## 5. Vibration compensation (input shaper) — Klipper, run by Kiln OS

**When:** ringing or "ghost" ripples next to sharp corners; after belt or frame work.

**How:** `SETUP_WIZARD_STEP STEP=shaper`, then `SETUP_WIZARD_STEP STEP=finish`. Or plain `SHAPER_CALIBRATE` followed by `SAVE_CONFIG`. Klipper also prints the highest acceleration it recommends; keep your slicer's accelerations at or below it.

**Saved in:** `ad5x-tuning.cfg` (`[input_shaper]`).

**Undo:** delete `[input_shaper]` from `ad5x-tuning.cfg`, then `RESTART`.

## 6. IFS swap tuning — Kiln OS

**When:** colour changes are slow, a slot loads slowly or unreliably, or you've changed tubes or the IFS.

**How:** on the touch screen, **Filament > IFS > Settings > Tune IFS**. Or `IFS_TUNE` in the console (`IFS_TUNE CHANNEL=2` for one slot, `HOME=1` to home first). Load filament into the slots first; the toolhead must be empty or hold a slot Kiln knows. Not during a print.

It finds the fastest reliable feed speed and each slot's load distance, so loads run fast most of the way and slow at the end. Like QuickSwap on zMod.

**Saved in:** `variables.cfg`.

**Undo:** `IFS_TUNE_RESET`. This also clears the measured flush from step 7.

## 7. Colour-change flush — Kiln OS

**When:** after a swap the new colour comes out mixed with the old one (too little flush), or you're wasting filament (too much).

**How:**
1. `IFS_PURGE_TEST FROM=1 TO=2`, with a dark colour as FROM and a light colour as TO: that's the hardest case. It swaps without flushing, then prints a row of 12 dots along the front of the bed, each 10 mm more filament than the last. It needs a saved bed mesh (step 3).
2. Find the first dot that's fully the new colour, and enter its number: `IFS_PURGE_RESULT DOT=6`.

Every swap then flushes exactly that much.

**Saved in:** `variables.cfg` (`ifs_flush`).

**Undo:** `IFS_SET_FLUSH RESET=1`.

**Related, in `local.cfg`:**
```
[ifs]
flush_speed: 480   # faster flush for a bigger nozzle (default 300 mm/min)
```
Without a measured flush, the printer purges 1 or 2 rounds depending on how different the two colours are. Set the slot colours (on the Filament screen, or `IFS_SET_COLOR` in the slicer's start G-code) so it can tell.

## 8. Who purges: printer or slicer — Kiln OS + slicer

**Default:** the printer purges at the purge box on every swap, and the slicer's prime tower is off.

**To let the slicer purge instead** (on a prime tower, or with the slicer's own flush): turn the prime tower on in the slicer, and add `SAVE_VARIABLE VARIABLE=use_trash_on_print VALUE=0` to the slicer's start G-code. The `nopoop` plugin then has the printer only prime 12 mm per swap and leave the rest to the tower. zMod "nopoop" profiles already do this.
- Thin first lines on the tower: raise `prime_length` in `local.cfg` `[ifs]`.
- Blobs on the tower: lower it.

**Sensor-checked purge (off by default):** `sensor_purge: True` under `[ifs]` in `local.cfg` purges much less, checked against the toolhead sensor. Only use it with a prime tower, because the slicer then has to do the colour cleaning.

## 9. Pressure advance — Klipper + slicer

**When:** bulging corners, or gaps at the start and end of lines.

Kiln OS ships 0.04. `M900 K<value>` from a slicer works and is mapped to Klipper's `SET_PRESSURE_ADVANCE`. Kiln OS has no calibration routine of its own. Use Klipper's tuning tower method or your slicer's pressure advance calibration print, then either:
- set it per filament in the slicer (OrcaSlicer: Filament settings > Pressure advance), which I'd recommend since it differs between filaments; or
- set it for everything in `local.cfg`:
  ```
  [extruder]
  pressure_advance: 0.035
  ```
  `SAVE_CONFIG` can't save this one.

**Undo:** remove the line, then `RESTART`.

## 10. Flow and extrusion — slicer first

**When:** walls look thin or over-stuffed, or top surfaces are rough.

Tune the **flow ratio** per filament in the slicer: it's quicker and filament-specific. Changing the extruder's `rotation_distance` in `local.cfg` (factory 4.39185) is only for when a measured extrusion is clearly wrong for every filament.

## 11. Retraction — slicer

Retraction length and speed are slicer settings. The printer's own retraction (`[firmware_retraction]`, 0.7 mm at 35 mm/s) is only used when the slicer has "use firmware retraction" turned on, as zMod and Bambufy profiles do. Change it in `local.cfg` or under **Settings > Printing > Retraction Settings** (that one lasts until Klipper restarts).

## 12. Purge box position — Kiln OS

**When:** the purge or the nozzle brushing misses the box at the back.

**How:** **Settings > Purge Box**: move with the arrows, then **Accept**. Or `TRASH_OFFSET DX=1 DY=-1 MOVE=1` in the console.

**Undo:** `TRASH_OFFSET RESET=1`.

## Starting over

| To undo | Do this |
|---|---|
| PID or vibration results | Delete that section from `ad5x-tuning.cfg`, then `RESTART` |
| IFS tuning and measured flush | `IFS_TUNE_RESET` |
| Measured flush only | `IFS_SET_FLUSH RESET=1` |
| Purge box position | `TRASH_OFFSET RESET=1` |
| Bed soak for every print | `BED_SOAK_ENABLE ENABLE=0` |
| Your own config changes | Remove them from `local.cfg`, then `RESTART` |
| Everything | Run the setup wizard again: **Settings > Run Setup Wizard** |

See also: [[Settings Guide|Settings-Guide]] for every setting, and [[IFS Filament Unit|IFS-Filament-Unit]].
