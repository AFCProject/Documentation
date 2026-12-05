# Spoolman

AFC has the ability to integrate with Spoolman. This is as simple as ensuring that the following information is present
in your `moonraker.conf` file:

```ini
[spoolman]
server: http://<ip>:<port>
sync_rate: 5
```

For example:

```ini
[spoolman]
server: http://192.168.1.184:7912
sync_rate: 5
```

!!!note "Spoolman Weight Check"

    When assigning a spoolID from Spoolman, either via a UI like Mainsail or Fluidd, or via a macro like `SET_SPOOL_ID`,
    AFC will perform a check to ensure that the weight of the requested spool is not 0, null, or a negative value. If it
    is, AFC will reject the spool assignment and log an error message identifying the error. For advanced use cases,
    this can be disabled by setting `disable_weight_check: True` in your `[AFC]` section of your configuration file.

## Multi-color filaments

When a spool is assigned from Spoolman, AFC reads the filament's `multi_color_hexes` and `multi_color_direction`. A
multi-color filament keeps every color, and the lane's color is the first one. Spoolman's `longitudinal` direction
becomes the `gradient` color mode, and `coaxial` stays `coaxial`. A single-color filament clears any colors set
before.

The colors are saved across restarts and published in [lane_data](lane-data.md)
as `colors` and `color_mode`, so UIs like Mainsail and Fluidd can draw every color on the lane.

Without Spoolman, set the colors with [SET_COLOR](../klipper/internal/spool.md#AFC_spool.AFCSpool.cmd_SET_COLOR):

```
SET_COLOR LANE=lane1 COLORS=FFD700,C0C0C0 COLOR_MODE=coaxial
```

`COLOR_MODE` is `gradient` (default) or `coaxial`. `SET_COLOR LANE=lane1 COLOR=FF0000` alone returns the lane to one
color.

## Slicer filament preset ID (OrcaSlicer)

OrcaSlicer uses this id to automatically match a lane to the exact filament profile it was sliced with, instead
of falling back to a generic profile for the lane's material, if AFC publishes a `filament_id` for that lane.
Without one, Orca can only match by material.

When a lane gets a Spoolman spool assigned, AFC reads this id from an `orca_filament_id` extra field on the
spool's **filament** (not the spool itself, since the id names a product, not an individual spool of it). A
filament record with no `orca_filament_id` extra field leaves the lane's id as-is.

To add the extra field in Spoolman:

1. Open Spoolman's web UI and go to **Settings → Extra Fields**.
2. Select the **Filaments** tab (not Spools), and add a new field.
3. Set the field's **Key** to `orca_filament_id` exactly (this is the name AFC looks for), with type **Text**.
   The **Name** can be whatever you like, since it's just the label shown in Spoolman's UI; a suggested name is
   `Orca Filament ID`.
4. Edit each filament you want this to apply to and fill in its value.

The value is OrcaSlicer's own filament preset id, for example `OFDSrzZ8` for Generic PLA. You can find a preset's
id in Orca by exporting/sharing the filament preset, or by checking Orca's own preset bundle files. It should
**not** be a Bambu `GF*` code (e.g. `GFL99`), which Orca only translates for Bambu printers, not AFC-driven
printers.

Without Spoolman, or to override the value for one lane, set it directly with
[SET_FILAMENT_INFO](../klipper/internal/spool.md#AFC_spool.AFCSpool.cmd_SET_FILAMENT_INFO):

```
SET_FILAMENT_INFO LANE=lane1 FILAMENT_ID=OFDSrzZ8
```

`VENDOR` and `NAME` can be set in the same command; any left out keep their current value, and an empty value
clears that field.
