<img src="images/kiln-fire/icon.png" width="96" align="right" alt="Kiln Fire icon">

# Kiln Fire

*Slice and print from your phone.*

Kiln Fire is a Kiln OS plugin that puts a slicer on your printer. Open a page on your phone, pick a model and a filament slot, and press **Send and print**. You don't need a slicer on your computer, or a computer at all.

The slicing runs in your phone's browser with [Kiri:Moto](https://grid.space/kiri), an open-source slicer by Grid.Space. The printer only serves the page and receives the finished file, the same way it receives files from OrcaSlicer.

Kiln Fire is an official Kiln OS plugin. Its code is at [djvalic/kiln-webslicer](https://github.com/djvalic/kiln-webslicer).

<p align="center">
  <img src="images/kiln-fire/phone-model.png" width="250" alt="Model and IFS slots">
  <img src="images/kiln-fire/phone-settings.png" width="250" alt="Settings">
  <img src="images/kiln-fire/phone-sent.png" width="250" alt="Sliced and sent">
</p>

## What it can do

- **Shows your IFS slots.** The four slots with their real colours, materials and temperatures, read from the printer. Tap one and the print comes from that slot.
- **Knows your nozzle.** Layer heights, line width, walls, speeds and retraction follow the nozzle size set on the printer (0.2 to 1.0 mm). The values are the same as in the Kiln OrcaSlicer profiles.
- **Shows the model first.** A shaded picture in the colour of the slot you picked, its size, and a warning when it doesn't fit the bed.
- **Makes files Kiln OS understands.** Kiln's print start and end, the slot you picked, layer numbers for the touch screen, the print time and filament in Fluidd and Mainsail, and a thumbnail everywhere.
- **Remembers your settings for every device.** The Tune page and **Save as default** keep your changes on the printer, so every phone and computer slices the same.
- **Sits on your home screen** like an app.
- **Kiln Fire Full**: the whole Kiri:Moto slicer, set up for your AD5X, with multicolour from the IFS.

## Install

You need Kiln OS v1.0.0 or later. Installing takes about a minute.

**From the plugin catalog (Kiln OS v1.2.0-rc5 and later):**
- On the touch screen: **Settings > Plugins**, find **Kiln Fire**, tap **Install**, then turn it on. It asks once to run some of its code as root: that's how it adds its web page on its own port. Tap **Turn On**.
- Or in the Fluidd or Mainsail console: `INSTALL_PLUGIN NAME=webslicer ENABLE=1 ROOT=1`

**On an older Kiln OS (v1.0.0 to v1.2.0-rc4)**, install it by hand over SSH:

```
cd /data/ad5x/plugins
su klipper -s /bin/sh -c 'git clone https://github.com/djvalic/kiln-webslicer.git webslicer'
```

Then type `ENABLE_PLUGIN NAME=webslicer ROOT=1` in the console.

**Open it** at `http://<your printer's address>:8484/`, on a phone or computer on the same network as the printer. If you don't know the address, type `WEBSLICER` in the console: it prints the link.

**From Fluidd or Mainsail:** in Mainsail, **Kiln Fire** in the left menu opens it. In Fluidd (no custom menu entries), tap **WEBSLICER** in the macro panel: it prints the link with your printer's address.

**Updates** come through Fluidd's and Mainsail's update panel, like the other Kiln plugins.

## Print something

1. **Model:** tap **Choose an STL file** and pick one from your phone. Use **↻ X / ↻ Y / ↻ Z** to turn it by 90° until the flat side is down, and **−** / **+** to scale it.
2. **Filament:** tap the slot to print from. Empty slots can't be picked.
3. **Settings:** pick **Fine**, **Standard** or **Draft** (the layer heights for your nozzle are under each), the infill, and **Supports** or **Brim** if the model needs them.
4. **Slice.** It takes a few seconds for small models, longer for big ones on an older phone. You then see the print time, the filament in metres and grams, and the number of layers.
5. **Send and print** starts the print at once (only when the printer is idle). **Send only** puts the file in the printer's files for later.
6. **Open Fluidd** (or **Open Mainsail**) takes you to the printer's page to watch the print.

## Tune and defaults

<img src="images/kiln-fire/phone-tune.png" width="250" align="right" alt="Tune page">

**Tune** (top right) changes the profile the slicer uses. Pick the nozzle, quality and material, then change only what you want:

- **For a nozzle and quality:** layer height, first layer height, walls, top and bottom layers, speeds.
- **For a nozzle:** retraction length and speed, Z-hop, maximum flow.
- **For a material:** flow %, part fan %, and the bed temperature used when the slot sets none.

Each empty field shows Kiln's value. A value outside the safe range turns red and can't be saved. **Reset** puts a group back to Kiln's values. **Save** keeps it on the printer.

**Save as default**, at the bottom of the Settings card, keeps your usual quality, infill, supports and brim. The page then opens with them on every device.

## Add it to your home screen

- **iPhone (Safari):** open the page, tap **Share**, then **Add to Home Screen**. It opens full screen like an app.
- **Android (Chrome):** open the page, tap **⋮**, then **Add to Home screen**. Chrome opens it as a shortcut in a browser tab, because the printer's page is plain http.

## Kiln Fire Full

<p align="center"><img src="images/kiln-fire/full-slots.png" width="720" alt="Kiln Fire Full"></p>

**Kiln Fire Full (every setting)**, at the bottom of the page, opens the whole Kiri:Moto slicer at `http://<your printer's address>:8484/kilnfire/`. It's best on a tablet or computer. Everything Kiri:Moto can do is there, plus:

- **Your printer, already set up:** "Flashforge AD5X (Kiln OS)" for your nozzle, and the profiles **Fine / Standard / Draft** with Kiln's values, your Tune changes and your defaults.
- **The IFS Slots panel:** your four slots, and a slot for each extruder T0 to T3.
- **Multicolour:** give each model its own extruder (Kiri:Moto's object menu), and the print changes slot between them. If two slots need different temperatures, the nozzle heats before each change.
- **Send to printer** and **Send and print** in the export dialog, then **Open Fluidd**.

<p align="center"><img src="images/kiln-fire/full-send.png" width="560" alt="Sending from Kiln Fire Full"></p>

Kiln Fire writes its own profiles again each time you open the full page, so they always match your Tune changes. If you change a profile there and want to keep it, save it under your own name.

## Good to know

- **One model, one colour** on the phone page for now. Use Kiln Fire Full for several models or colours.
- **STL files only.** 3MF support is planned.
- **Big models take longer** on a phone: a 225,000-triangle Benchy slices in a few seconds on a computer, and longer on an older phone.
- **The printer must be idle** for **Send and print**. **Send only** works at any time.
- **Kiln Fire Full on a phone:** Kiri:Moto hides its settings in a drawer. Use the floating **Send to printer…** button.
- **Another port:** edit `plugins/webslicer/settings.cfg` in Fluidd's file manager, then `DISABLE_PLUGIN NAME=webslicer` and `ENABLE_PLUGIN NAME=webslicer ROOT=1`.
- **Removing it:** `REMOVE_PLUGIN NAME=webslicer` (or Settings > Plugins). Its web page and port go with it.

## Thanks

Kiln Fire's slicing is [Kiri:Moto](https://github.com/GridSpace/grid-apps) by Stewart Allen and Grid.Space (MIT licence). If you like it, consider [supporting their work](https://github.com/sponsors/GridSpace).
