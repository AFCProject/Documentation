# ATC / Hotend Changer

An ATC is a toolhead where every tool has its own heater and temperature sensor, but one motor on the
toolhead pushes the filament for all of them, like a hotend changer. Set `backend: atc` to use one.

AFC changes the tools itself, so klipper-toolchanger is not needed. Everything on the
[Native Toolchanging](native.md) page also applies to an ATC, except for where the detection pin is
set. An ATC adds:

- **A shared motor.** AFC moves the motor to the extruder of whichever tool is mounted.
- **One detection pin** for all tools.
- **Built-in pickup and dropoff moves**, so you do not need to write your own.

## Installation

The [install script](../installation/install-menu.md) has an `ATC` unit type, which writes the
configuration for the number of tools you choose:

1. Select `I. Install New System`, then `ATC`.
1. Set the `Toolchanger Name`, `Tool Count` and `Heater Board` options. Choose `Hydra` if your hotends
   are connected to a [Pulsar3D Hydra](https://github.com/Pulsar3D-Official/Hydra) board, otherwise
   choose `None`.
1. Select `I` to install.

The configuration is written to `AFC/AFC_Hardware.cfg`. A Hydra board also gets
`AFC/AFC_Hydra.cfg` and `AFC/mcu/Hydra.cfg`.

After installing:

1. Configure the [Klipper extruders](#klipper-extruders).
1. Set the `detection_pin`, if you have one.
1. Set `params_safe_y`, `params_fast_speed` and `params_path_speed`.
1. [Calibrate the docks and the Z offsets](calibration.md).

!!! note
    An ATC can only be installed as the first unit. It is not offered when adding an additional unit.

## Klipper Extruders

Each tool is a separate Klipper extruder, named `extruder`, `extruder1`, `extruder2` and so on.

- `[extruder]` has the motor, plus the heater and sensor of the first tool.
- All other extruders have a heater and a sensor, but **no** `step_pin`, `dir_pin` or
  `rotation_distance`.

```ini
[extruder]
step_pin: EBBCan:PD0
dir_pin: EBBCan:PD1
enable_pin: !EBBCan:PD2
microsteps: 16
rotation_distance: 22.67
nozzle_diameter: 0.400
filament_diameter: 1.750
heater_pin: <heater of the first tool>
sensor_type: <thermistor type>
sensor_pin: <sensor of the first tool>
min_temp: 0
max_temp: 300
control: pid
pid_Kp: 22.2
pid_Ki: 1.08
pid_Kd: 114

[extruder1]
#    No step_pin, dir_pin or rotation_distance
nozzle_diameter: 0.400
filament_diameter: 1.750
heater_pin: <heater of the second tool>
sensor_type: <thermistor type>
sensor_pin: <sensor of the second tool>
min_temp: 0
max_temp: 300
control: pid
pid_Kp: 22.2
pid_Ki: 1.08
pid_Kd: 114
```

If the motor is in another extruder section, set `extruder_motor` in `[AFC_Toolchanger]`.

!!! tip
    `SET_PRESSURE_ADVANCE` without an `EXTRUDER` works for every tool. AFC applies it to the shared
    motor when the active extruder has no motor of its own.

### Using a Hydra Board

`AFC_Hydra.cfg` already has the heater, sensor, fan and LED of every hotend. Before starting Klipper:

1. Set the `serial` or `canbus_uuid` in `[mcu Hydra]`.
1. Set the `sensor_type` of every hotend.
1. In your `printer.cfg`, keep only the motor options in `[extruder]`, such as `step_pin`, `dir_pin`,
   `enable_pin`, `microsteps` and `rotation_distance`. Remove `[extruder1]` and up if the Hydra file
   also has them.
1. Run `PID_CALIBRATE` for every hotend. `SAVE_CONFIG` cannot replace values in an included file, so
   first move the `control` and `pid_*` lines of that hotend to its section in `printer.cfg`.

!!! warning
    - The installer only keeps the hotends that have a tool. If you copied the file by hand, remove the
      hotends that are not connected, since Klipper stops at an open thermistor.
    - The heater outputs share one 5A fuse, about 120W at 24V. Avoid heating several hotends at once.

## AFC Configuration

```ini
[AFC_Toolchanger Tools]
backend: atc
#    Triggered means that no tool is mounted
detection_pin: ^Hydra:ES0
params_safe_y: 120
params_close_y: 25
params_fast_speed: 30000
params_path_speed: 1800
params_dropoff_path: [{'z': 3.5, 'y': 4}, {'z': 0, 'y': 0}, {'z': -12, 'y': 0}]
params_pickup_path: [{'z': -12, 'y': 2}, {'z': -12, 'y': 0},
    {'z': 1.5, 'y': 0, 'f': 0.5, 'verify': 1}, {'z': 0.5, 'y': 2.5, 'f': 0.5}, {'z': 6, 'y': 8}]

[AFC_extruder extruder]
toolchanger_unit: Tools
pin_tool_start: virtual
standalone_auto_load_unload: False
params_park_x: 142.2
params_park_y: -6.0
params_park_z: 308.2

[AFC_extruder extruder1]
toolchanger_unit: Tools
pin_tool_start: virtual
standalone_auto_load_unload: False
params_park_x: 182.2
params_park_y: -6.0
params_park_z: 308.2
```

!!! warning
    The positions and paths above are examples. They depend on your toolhead and docks, and using
    them unchanged can crash the toolhead. See [Toolchanger Calibration](calibration.md) to find
    yours.

`[force_move]` with `enable_force_move: True` is also required. The installer adds it for you.

### Filament Sensors

The installer sets `pin_tool_start: virtual` and `standalone_auto_load_unload: False`, for tools that
have no filament sensor and are loaded and unloaded by hand.

If AFC lanes feed a tool, `virtual` is not allowed and Klipper will not start. Set `pin_tool_start` to
a sensor pin or to `buffer` instead, and see
[Lane-to-Toolhead Connection Modes](configuration.md#lane-to-toolhead-connection-modes) to connect the
lanes.

### Detection Pin

An ATC has one `detection_pin`, set in `[AFC_Toolchanger]`. Do not set one in the `[AFC_extruder]`
sections. A triggered pin means that no tool is mounted, so AFC can verify that *a* tool is mounted,
but not *which* one.

The pin is shown in Mainsail and Fluidd as a filament sensor named `<unit name>_tool_detect`, which
reads detected while a tool is mounted. Use `enable_sensors_in_gui` in `[AFC_Toolchanger]` to show or
hide it.

## Built-in Pickup and Dropoff Moves

The built-in moves run unless you set your own `pickup_gcode` or `dropoff_gcode`. They use these
options. Set shared values in `[AFC_Toolchanger]`, and override them per tool in `[AFC_extruder]`.
Speeds are in mm/min.

| Option | Required | Meaning |
|---|---|---|
| `params_park_x`, `params_park_y`, `params_park_z` | Yes | Dock position of the tool, set in each `[AFC_extruder]` |
| `params_safe_y` | Yes | Y position that is clear of the docks |
| `params_close_y` | No | Y position to move to before approaching the dock for a pickup. Defaults to `params_safe_y` |
| `params_fast_speed` | Yes | Speed of the moves to and from the dock |
| `params_path_speed` | Yes | Speed of the moves in the dock |
| `params_dropoff_path` | Yes | Moves that park the tool |
| `params_pickup_path` | Yes | Moves that latch the tool |
| `params_round_distance` | No | Corner rounding in mm of the approach moves. Defaults to 0, which uses plain `G0` moves |

A tool change that needs a missing option stops with an error that names it.

### Paths

A path is a list of moves relative to the park position. Each move can have:

| Key | Meaning |
|---|---|
| `x`, `y`, `z` | Position relative to the park position, in mm. Axes that are left out do not move |
| `f` | Factor of `params_path_speed` for this move, for example `0.5` for half speed |
| `verify` | Set to 1 to check the detection pin after this move. Does nothing without a detection pin |

- The toolhead moves to the first point at `params_fast_speed`, so start a path where the toolhead
  enters the dock.
- On a pickup, `verify` checks that a tool is mounted.
- On a dropoff, `verify` checks that no tool is mounted. Put it where the toolhead has let go of the
  tool, before it backs out. A dropoff is also always checked after its last move.

You do not have to write paths by hand. `AFC_CALIBRATE_DOCK_PATH`
[records them](calibration.md#recording-the-pickup-and-dropoff-paths) while you jog the toolhead
through the dock.

## Mounted Tool After a Restart

Since the detection pin cannot tell the tools apart, AFC saves which tool is mounted after every tool
change. After a restart that tool becomes active again if the pin still sees a tool. If the pin sees no
tool, the saved tool is forgotten.

If you swap a tool by hand, or move one with plain gcode, tell AFC which tool is mounted:

```
AFC_SET_ACTIVE_TOOL EXTRUDER=extruder1
```

Use `EXTRUDER=none` when no tool is mounted. With a detection pin, the command is refused if it does
not match what the pin sees.

!!! warning
    Without a detection pin, the saved tool is not restored. AFC then assumes that no tool is mounted
    after a restart, so run `AFC_SET_ACTIVE_TOOL` before the first tool change if there is one.
