# Native Toolchanging

With `backend: native`, AFC docks and picks up tools itself and
[klipper-toolchanger](https://github.com/viesturz/klipper-toolchanger) (KTC) is not needed. This
page covers setting it up and moving an existing KTC configuration over.

If all of your tools share one extruder motor, see [ATC / Hotend Changer](atc.md) instead. An ATC
uses the same options as described here, and adds built-in pickup and dropoff moves.

!!! note "Existing klipper-toolchanger setups keep working"
    The default is `backend: ktc`. Without a `backend` line AFC works with klipper-toolchanger
    exactly as before, so moving to the native backend is optional.

## Basic Configuration

Options set in `[AFC_Toolchanger]` are defaults for every tool. Each `[AFC_extruder]` can override
the `params_*`, `gcode_*_offset`, `*_gcode` and `t_command_restore_axis` options.

```ini
[AFC_Toolchanger Tools]
backend: native
#    Any params_* option is passed to the templates below as tool.params_*
params_safe_y: 120
params_fast_speed: 30000
params_path_speed: 1800
pickup_gcode:
    <moves that latch the new tool>
dropoff_gcode:
    <moves that park the mounted tool in its dock>

[AFC_extruder extruder]
toolchanger_unit: Tools
detection_pin: nh36_0:gpio10
#    Uses the [fan_generic T0_partfan] section
fan: T0_partfan
gcode_x_offset: 0
gcode_y_offset: 0
gcode_z_offset: 0
params_park_x: -1.0
params_park_y: 2.1
params_park_z: 318
```

!!! warning
    `backend: native` has no built-in dock moves. Without a `pickup_gcode` and `dropoff_gcode` AFC
    changes the active tool without moving to the docks.

All options are listed on the [AFC_Toolchanger.cfg](../configuration/AFC_Toolchanger.cfg.md) and
[AFC_Hardware.cfg](../configuration/AFC_Hardware.cfg.md#native-and-atc-toolchanger-settings) pages.
Once configured, [calibrate the docks](calibration.md).

## Moving From klipper-toolchanger

1. Update AFC, then run `install-afc.sh` again so the new `AFC_rounded_path.py` file is linked into
   Klipper.
1. Set `backend: native` in your `[AFC_Toolchanger]` section.
1. Move the settings of each `[tool]` section to the matching `[AFC_extruder]` section, and the
   defaults from `[toolchanger]` to `[AFC_Toolchanger]`. Use the table below.
1. Remove the `tool:` option from every `[AFC_extruder]` section.
1. Remove `[toolchanger]`, `[tool ...]`, `[rounded_path]` and any other klipper-toolchanger sections.
1. Update your dock macros as described in [Gcode Templates](#gcode-templates).
1. Restart the Klipper service, then test `AFC_SELECT_TOOL` and `AFC_UNSELECT_TOOL` at low speed.

!!! warning
    AFC refuses to start if `[toolchanger]` is still loaded, or if an `[AFC_extruder]` still has a
    `tool:` option. A leftover `[rounded_path]` section also fails to load, since both register the
    `ROUNDED_G0` command.

### Option Mapping

| klipper-toolchanger | AFC |
|---|---|
| `[tool T0]` | `[AFC_extruder <name>]` with `toolchanger_unit: <unit>` |
| `tool_number` | Taken from the extruder name: `extruder` is 0, `extruder3` is 3 |
| `extruder` | `extruder_name`, defaults to the section name |
| `detection_pin`, `fan`, `gcode_*_offset`, `params_*` | Same names, in `[AFC_extruder]` |
| `pickup_gcode`, `dropoff_gcode`, `before_change_gcode`, `after_change_gcode` | Same names, in `[AFC_extruder]`, or in `[AFC_Toolchanger]` for all tools |
| `t_command_restore_axis` | Same name, in `[AFC_extruder]` or `[AFC_Toolchanger]` |
| `[rounded_path]` `resolution` | `[AFC_rounded_path]` `resolution`, optional |

### Command Mapping

| klipper-toolchanger | AFC |
|---|---|
| `T0`, `T1`, ... | Not registered by the toolchanger. `T(n)` is always AFC's lane mapping |
| `SELECT_TOOL T=<n>` | `AFC_SELECT_TOOL TOOL=<extruder name>` |
| `UNSELECT_TOOL` | `AFC_UNSELECT_TOOL` |
| `VERIFY_TOOL_DETECTED T=<n>` | `AFC_VERIFY_TOOL_DETECTED EXTRUDER=<extruder name>` |
| `M106 S<speed> P<n>`, `M107 P<n>` | Same, see [Part Cooling Fans](#part-cooling-fans) |

### Not Supported

The following klipper-toolchanger features have no native equivalent:

- `initialize_on`, `require_tool_present`, `abort_on_tool_missing`, `verify_tool_pickup`,
  `transfer_fan_speed`, `uses_axis`, `on_axis_not_homed`, `error_gcode` and `recover_gcode`
- Tool probes
- `ENTER_DOCKING_MODE`, `EXIT_DOCKING_MODE`, `TEST_TOOL_DOCKING`, `SET_TOOL_PARAMETER` and
  `SAVE_TOOL_PARAMETER`

If a tool change fails during a print, AFC pauses the print through its normal error handling. See
[Recovering From a Failed Tool Change](#recovering-from-a-failed-tool-change).

## Gcode Templates

Four templates run during a tool change, in this order:

| Template | Taken from | Runs |
|---|---|---|
| `before_change_gcode` | The mounted tool, or the new tool if none is mounted | First, with the offsets of the previous tool still applied |
| `dropoff_gcode` | The mounted tool | To dock the mounted tool |
| `pickup_gcode` | The new tool | To pick up the new tool |
| `after_change_gcode` | The new tool | After the new tool is mounted |

Gcode offsets are zeroed after `before_change_gcode`, so the other templates move in toolhead
coordinates. The offsets of the new tool are applied once the change is done.

The templates can use these values:

| Value | Meaning |
|---|---|
| `tool` | The tool being docked or picked up: its `params_*`, `name`, `extruder`, `tool_number`, `gcode_*_offset`, `fan`, `active` and `detect_state` |
| `toolchanger` | Status of the toolchanger unit |
| `dropoff_tool`, `pickup_tool` | `AFC_extruder` names, or `none` |
| `start_position` | X, Y and Z position before the change |
| `restore_position` | Like `start_position`, but only has the axes that are being restored |

When porting dock macros from klipper-toolchanger:

- Replace `VERIFY_TOOL_DETECTED T={tool.tool_number}` with
  `AFC_VERIFY_TOOL_DETECTED EXTRUDER={tool.extruder}`.
- Guard moves that use `restore_position`, since an axis can be missing, for example
  `{% if 'X' in restore_position %}`.
- Keep the move to your safe Y at the end of `pickup_gcode`, so the toolhead is clear of the docks
  when AFC takes over.
- End every chain of `ROUNDED_G0` moves with `D=0`.
- If `pickup_gcode` heats or extrudes without naming a tool, set `activate_after_pickup: False` in
  `[AFC_Toolchanger]`. By default AFC activates the new extruder after the pickup has been verified,
  while klipper-toolchanger activates it before.

### Rounded Travel Moves

`ROUNDED_G0` moves like `G0`, but rounds the corner by up to `D` mm. It only works in absolute mode
(`G90`), and the last move of a chain must have `D=0`.

```
ROUNDED_G0 Y=30 D=5 F=6000
ROUNDED_G0 X=100 Y=100 D=0
```

The command is always available with the native and ATC backends. To change the length of the
segments a corner is made of, add this optional section:

``` cfg
[AFC_rounded_path]
resolution: 0.2
#    Default: 0.2
#    Length in mm of each segment of a rounded corner.
```

## Restoring the Position

`AFC_SELECT_TOOL` and `AFC_UNSELECT_TOOL` move the toolhead back to where it was before the change.
`RESTORE_AXIS` sets which axes are restored:

```
AFC_SELECT_TOOL TOOL=extruder1 RESTORE_AXIS=XY
AFC_UNSELECT_TOOL RESTORE_AXIS=
```

`RESTORE_AXIS=` without a value restores nothing. If the parameter is left out, the
`t_command_restore_axis` option of the tool is used, which defaults to `XYZ`.

The position is limited to the range of each axis. A change that starts at the edge of an axis can
therefore end slightly beside the starting position instead of failing with a `Move out of range`
error. `AFC.log` shows which axis was limited.

!!! note
    - AFC's own toolchange, such as `T0`, always returns to the saved X, Y and Z position itself.
    - With a `custom_tool_swap` macro, the macro is responsible for restoring the position.
      `RESTORE_AXIS` has no effect on it.

To change the moves, set `restore_gcode` in `[AFC_Toolchanger]`. By default it lifts Z by the `z_hop`
of `[AFC]`, moves X and Y, then lowers Z. On top of `tool` and `toolchanger` the template can use:

| Value | Meaning |
|---|---|
| `restore_axis` | Axes to restore, for example `XY` |
| `restore_position` | Position by axis, only for the axes in `restore_axis` |
| `z_hop` | The `z_hop` of `[AFC]`, reduced if the lift would pass the Z maximum |

## Tool Detection

Set a `detection_pin` in each `[AFC_extruder]` section to let AFC see which tool is mounted. A
triggered pin means the tool is **not** mounted, the same as in klipper-toolchanger. Either every
tool needs a `detection_pin` or none of them, otherwise AFC refuses to start.

With detection pins:

- Every pickup and dropoff is verified, and the change stops with an error if the tool is not where
  it should be.
- The mounted tool is found automatically after a restart.
- The active tool follows the pins outside of a tool change, so a tool that is removed by hand loses
  its offsets right away.

!!! warning "Without detection pins"
    AFC assumes that no tool is mounted after a restart, and the first tool change skips the dropoff.
    If a tool is mounted, tell AFC before changing tools:

    ```
    AFC_SET_ACTIVE_TOOL EXTRUDER=extruder1
    ```

    Use `EXTRUDER=none` if no tool is mounted.

## Recovering From a Failed Tool Change

If a tool change fails during a print, AFC pauses. `RESUME` is refused until the tool the print needs is
mounted, active and has its lane loaded. The error message lists the steps that are left. In general:

1. Mount the tool by hand, then run `AFC_SET_ACTIVE_TOOL EXTRUDER=<extruder name>`.
1. Heat the tool with `M109`.
1. If a lane feeds the tool and it is not loaded yet, run the `T(n)` command from the error message to
   load it.
1. Run `RESUME`.

To continue with another tool instead, remap the `T(n)` command with `SET_MAP` first.

## Part Cooling Fans

Set `fan` in `[AFC_extruder]` to the name of a `[fan_generic]` section to give a tool its own part
cooling fan. AFC then registers `M106` and `M107` to control the fan of the active tool, and moves the
fan speed over to the new tool on a tool change.

- Remove the `[fan]` section from your configuration. AFC refuses to start if a tool has a `fan` while
  `[fan]` exists, since both register the same commands.
- `P` selects a tool by its number, for example `M106 P1 S128` for `extruder1`. A `P` without a
  matching tool is ignored with a warning. If your slicer uses `P2` or `P3` for auxiliary or chamber
  fans, a tool with that number takes the command as its part fan.
