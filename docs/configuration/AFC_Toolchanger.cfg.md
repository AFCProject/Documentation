# [AFC_Toolchanger.cfg] Configuration Overview

The `AFC_Toolchanger.cfg` file is used to define the configuration when using AFC on toolchangers.

!!! note
    For an ATC, the installer writes the `[AFC_Toolchanger]` section to `AFC_Hardware.cfg` instead.

## [AFC_Toolchanger toolchanger] Section

Registers a toolchanger unit with AFC.

Only one `[AFC_Toolchanger]` section is required per toolchanger system.

``` cfg
[AFC_Toolchanger <toolchanger name>]
backend: ktc
#    Default: ktc
#    Selects what changes the tools.
#      ktc:    klipper-toolchanger, or the custom_tool_swap and
#              custom_unselect macros of an AFC_extruder.
#      native: AFC, using your pickup_gcode and dropoff_gcode.
#      atc:    AFC, for tools that share one motor and one
#              detection pin. Has built-in pickup and dropoff moves.
```

The options below only work with `backend: native` and `backend: atc`. See
[Native Toolchanging](../toolchanger/native.md) and [ATC / Hotend Changer](../toolchanger/atc.md) for
how to use them.

### Tool Change Settings

``` cfg
pickup_gcode:
#    Default: <none>, built-in moves with backend: atc
#    Gcode template that picks up a tool. Used for every tool that
#    does not set its own in [AFC_extruder].
dropoff_gcode:
#    Default: <none>, built-in moves with backend: atc
#    Gcode template that docks a tool. Used for every tool that
#    does not set its own in [AFC_extruder].
before_change_gcode:
#    Default: <none>
#    Gcode template that runs before a tool change. Can be overridden
#    in [AFC_extruder].
after_change_gcode:
#    Default: <none>
#    Gcode template that runs after a tool is picked up. Can be
#    overridden in [AFC_extruder].
restore_gcode:
#    Default: lifts Z by z_hop, moves X and Y, then lowers Z
#    Gcode template that moves the toolhead back to its position
#    before the tool change.
t_command_restore_axis: XYZ
#    Default: XYZ
#    Axes to move back to their position before the tool change. Leave
#    the value empty to restore nothing. Can be overridden in
#    [AFC_extruder], or with RESTORE_AXIS when calling AFC_SELECT_TOOL
#    or AFC_UNSELECT_TOOL.
activate_after_pickup: True
#    Default: True
#    When True, the Klipper extruder of the new tool is activated after
#    the pickup is verified. Set to False to activate it before
#    pickup_gcode, as klipper-toolchanger does.
gcode_x_offset: 0
gcode_y_offset: 0
gcode_z_offset: 0
#    Default: 0
#    Default gcode offsets for the tools. Normally set per tool in
#    [AFC_extruder].
params_<name>:
#    Any option that starts with params_ is available in the gcode
#    templates as tool.params_<name>. The value has to be a valid Python
#    literal, such as a number, a quoted string or a list. Can be
#    overridden in [AFC_extruder].
```

### Built-in Dock Move Settings

These are used by the built-in pickup and dropoff moves of `backend: atc`, and by the
[path calibration](../toolchanger/calibration.md#recording-the-pickup-and-dropoff-paths). All of them
can be overridden in `[AFC_extruder]`. See
[Built-in Pickup and Dropoff Moves](../toolchanger/atc.md#built-in-pickup-and-dropoff-moves) for
details.

``` cfg
params_safe_y:
#    Y position in mm that is clear of the docks. Required.
params_close_y:
#    Default: value of params_safe_y
#    Y position in mm to move to before approaching a dock for a pickup.
params_fast_speed:
#    Speed in mm/min of the moves to and from the dock. Required.
params_path_speed:
#    Speed in mm/min of the moves in the dock. Required.
params_dropoff_path:
#    List of moves, relative to the park position, that park a tool.
#    Required. AFC_CALIBRATE_DOCK_PATH can record it.
params_pickup_path:
#    List of moves, relative to the park position, that latch a tool.
#    Required. AFC_CALIBRATE_DOCK_PATH can record it.
params_round_distance: 0
#    Default: 0
#    Corner rounding in mm of the approach moves. 0 uses plain G0 moves.
```

### Tool Z Calibration

Settings for [`AFC_CALIBRATE_TOOL_Z`](../toolchanger/calibration.md#measuring-the-tool-z-offsets). The
other options in this block are only read when `z_probe` is set.

``` cfg
z_probe:
#    Default: <none>
#    Probe to measure the tool Z offsets with: beacon, cartographer
#    or tap.
z_probe_x:
z_probe_y:
#    Position in mm to touch the bed at, in toolhead coordinates.
#    Required when z_probe is set.
z_probe_temp: 150
#    Default: 150
#    Nozzle temperature (°C) to touch the bed at.
z_probe_height: 10
#    Default: 10
#    Z height in mm where the toolhead starts and ends each touch.
z_probe_speed: 150
#    Default: 150
#    Speed in mm/s of the move to the probe position.
z_probe_lift_speed: 10
#    Default: 10
#    Speed in mm/s of the moves to z_probe_height.
z_probe_preheat_next: False
#    Default: False
#    Starts heating the next tool while the current one is measured.
#    Only enable this if the heater of a docked tool is powered,
#    otherwise Klipper stops with a heater error.
z_probe_dock_after: True
#    Default: True
#    Docks the last tool once the offsets are set.
```

### ATC Settings

These options only work with `backend: atc`.

``` cfg
extruder_motor: extruder
#    Default: extruder
#    Klipper extruder section that has the step_pin, dir_pin and
#    rotation_distance of the shared motor.
detection_pin:
#    Default: <none>
#    Pin that sees whether a tool is mounted, one for all tools.
#    Triggered means that no tool is mounted. Do not set a
#    detection_pin in the [AFC_extruder] sections of an ATC.
enable_sensors_in_gui: False
#    Default: value set in AFC.cfg
#    Shows the detection pin in Mainsail/Fluidd as a filament sensor
#    named <toolchanger name>_tool_detect.
```

## [AFC_rounded_path] Section

Optional. Changes the resolution of `ROUNDED_G0` moves, which are available with `backend: native` and
`backend: atc`.

``` cfg
[AFC_rounded_path]
resolution: 0.2
#    Default: 0.2
#    Length in mm of each segment of a rounded corner.
```
