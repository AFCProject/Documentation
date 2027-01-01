# Toolchanger Calibration

These calibrations are available with `backend: native` and `backend: atc`. Do them in this order:

1. [Find the dock position](#finding-the-dock-positions) of each tool.
1. [Record the pickup and dropoff paths](#recording-the-pickup-and-dropoff-paths), which are relative
   to the dock position.
1. [Measure the Z offset](#measuring-the-tool-z-offsets) of each tool, if you have a supported probe.

They can be started from the `AFC_CALIBRATION` menu, or with the commands below. All of them need a
homed printer, and none of them can be started during a print. The dialogs are shown in Mainsail and
Fluidd.

!!! note
    If Z is homed by touching the bed with the nozzle, the dock Z position depends on the tool that was
    mounted while homing. Home with the same tool when calibrating and when printing.

## Finding the Dock Positions

`AFC_CALIBRATE_DOCK` finds `params_park_x`, `params_park_y` and `params_park_z`, by jogging a mounted
tool into its dock.

1. Mount the tool on the carriage by hand and home the printer.
1. Run `AFC_CALIBRATE_DOCK` and select the tool, or press `Dock Position Calibration` in the
   `AFC_CALIBRATION` menu.
1. While the toolhead is clear of the dock, line up X and Z. Then jog in on Y until the tool is in its
   dock, with the toolhead still attached. If the tool slides to lock, stop **before** the slide.

    The buttons at the top of the dialog set the jog step. Press `Refresh` to update the position in the
    dialog.

1. Press `Save`. The position is used from the next tool change on, and is written to the
   `[AFC_extruder]` section of the tool. If the option is not in your configuration yet, it is written
   to `AFC_auto_vars.cfg`.
1. Jog the toolhead clear of the dock, back the way it came in.

!!! danger "Jog out of the dock before doing anything else"
    Tool changes and the path calibration start with a small Z lift and a move to `params_safe_y`. This
    can damage the dock if the tool is still in it.

!!! warning
    Keep the motors on while calibrating. AFC does not notice a toolhead that is moved by hand.

Run `AFC_CALIBRATE_DOCK REPORT=1` to list the dock position of every tool.

## Recording the Pickup and Dropoff Paths

`AFC_CALIBRATE_DOCK_PATH` records `params_dropoff_path` and `params_pickup_path` while you jog the
toolhead through the dock.

Before you start:

- Find the dock position of the tool, and set `params_safe_y`, `params_fast_speed` and
  `params_path_speed`.
- If you use your own `pickup_gcode` or `dropoff_gcode`, it has to use `params_pickup_path` or
  `params_dropoff_path`. Otherwise the calibration refuses to start.

!!! warning
    The toolhead approaches the dock with the same order of moves as the built-in ATC moves: first to
    `params_safe_y`, then X, then Z. Check that this is clear of your docks.

Start with the dropoff. It needs the tool mounted, and leaves it in the dock for the pickup.

1. Mount the tool. Unless every tool has its own detection pin, tell AFC that it is mounted with
   `AFC_SET_ACTIVE_TOOL EXTRUDER=<extruder name>`.
1. Run `AFC_CALIBRATE_DOCK_PATH`, or press `Dock Path Calibration` in the `AFC_CALIBRATION` menu, and
   select a tool and a path. The toolhead moves in front of the dock right away.
1. Line up with the dock in X and Z first. Then jog Y to where the toolhead enters the dock and press
   `Record`. Tool changes move to this first point at `params_fast_speed`.
1. Jog on, and record a point at every corner. Tool changes move in a straight line between the points.
   A warning is shown if that line differs from the way you jogged.
1. Finish with one of the save buttons, or with `Try unsaved` to use the path until the next restart. The
   toolhead then moves out to `params_safe_y`.
1. Repeat this for the pickup.

| Button | What it does |
|---|---|
| `X-`, `X+`, `Y-`, `Y+`, `Z-`, `Z+` | Jogs the axis by the selected step |
| `Undo jog` | Moves back the way the toolhead came, up to the last recorded point |
| `Record` | Records the current position |
| `Record slow` | Records the position with `f` 0.5, so tool changes move to it at half of `params_path_speed`. Use it where the tool latches or releases |
| `Record + verify` | Records the position with `verify`, so tool changes check the detection pin there. Only shown with a detection pin |
| `Record slow + verify` | Both of the above |
| `Refresh` | Updates the position in the dialog |
| `Remove last point` | Removes the last point without moving |
| `Save for all tools` | Writes the path to `[AFC_Toolchanger]`. Not shown if the tool has its own path |
| `Save for <tool>` | Writes the path to the `[AFC_extruder]` section of this tool |
| `Try unsaved` | Uses the path for this tool until the next restart |
| `Cancel` | Drops the points and leaves the toolhead where it is |

If you close the dialog, run `AFC_CALIBRATE_DOCK_PATH` again to get it back. Tool changes are refused
until you save or cancel.

!!! tip
    From the console, `AFC_DOCK_PATH_JOG X=<mm> Y=<mm> Z=<mm>` jogs by any distance up to 50 mm, and
    `AFC_DOCK_PATH_RECORD F=<factor>` records a point with another speed factor.

After saving, test the paths with `AFC_SELECT_TOOL` and `AFC_UNSELECT_TOOL` while `params_fast_speed` and
`params_path_speed` are set low.

### Example: Dock With a Slide

For a dock where the tool moves in on Y, slides 4 mm in X to lock, and the toolhead then backs out on Y,
the dock position is where the tool is **before** the slide. The recorded paths look like this:

```ini
params_dropoff_path: [{'x': 0, 'y': 15}, {'x': 0, 'y': 0}, {'x': 4, 'y': 0, 'f': 0.5},
    {'x': 4, 'y': 15, 'verify': 1}, {'x': 4, 'y': 45}]
params_pickup_path: [{'x': 4, 'y': 15}, {'x': 4, 'y': 0}, {'x': 0, 'y': 0, 'f': 0.5},
    {'x': 0, 'y': 15, 'verify': 1}]
```

## Measuring the Tool Z Offsets

`AFC_CALIBRATE_TOOL_Z` touches the bed with every tool and sets the `gcode_z_offset` of each one. The
first tool is the reference and keeps an offset of 0.

Set the probe and its position in `[AFC_Toolchanger]`:

```ini
[AFC_Toolchanger Tools]
#    beacon, cartographer or tap
z_probe: cartographer
z_probe_x: 175
z_probe_y: 175
```

| `z_probe` | Probe |
|---|---|
| `beacon` | Beacon, in contact mode |
| `cartographer` | Cartographer, in touch mode |
| `tap` | Voron Tap, or any other Klipper `[probe]` that touches the bed with the nozzle |

The other `z_probe_*` options are listed on the
[AFC_Toolchanger.cfg](../configuration/AFC_Toolchanger.cfg.md#tool-z-calibration) page.

1. Clear the bed and make sure the nozzles are clean.
1. Home the printer.
1. Press `Tool Z Calibration` in the `AFC_CALIBRATION` menu, or run `AFC_CALIBRATE_TOOL_Z PROMPT=1`, and
   confirm the dialog.

AFC picks up each tool, heats it to `z_probe_temp`, touches the bed and turns the heater off again. If
`wipe` is enabled in `[AFC]`, each tool is wiped once it is hot. The offsets are only changed if every
tool was measured. They are then written to your configuration, and the last tool is docked.

!!! warning
    `AFC_CALIBRATE_TOOL_Z` without `PROMPT=1` starts heating and moving right away. Add `SAVE=0` to use
    the offsets without writing them to your configuration.
