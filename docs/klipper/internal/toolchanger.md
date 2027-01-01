## Toolchanger Related Commands

These commands are available when using AFC with a toolchanger setup and `[AFC_Toolchanger <name>]` has been defined in the configuration.

!!! note
    The `RESTORE_AXIS` parameter of `AFC_SELECT_TOOL` and `AFC_UNSELECT_TOOL` only works with
    `backend: native` and `backend: atc`. With the default `ktc` backend these commands call
    klipper-toolchanger's `SELECT_TOOL` and `UNSELECT_TOOL`.

-----
[AFC_SELECT_TOOL]
::: AFC_Toolchanger.AfcToolchanger.cmd_AFC_SELECT_TOOL
    options:
      docstring_style: numpy
      heading_level: 3

-----
[AFC_UNSELECT_TOOL]
::: AFC_Toolchanger.AfcToolchanger.cmd_AFC_UNSELECT_TOOL
    options:
      docstring_style: numpy
      heading_level: 3

-----
[AFC_SET_TOOLHEAD_LED]
::: AFC_Toolchanger.AfcToolchanger.cmd_AFC_SET_TOOLHEAD_LED
    options:
      docstring_style: numpy
      heading_level: 3

## Native and ATC Commands

These commands are only available with `backend: native` and `backend: atc`.

-----
[AFC_SET_ACTIVE_TOOL]
::: AFC_Toolchanger.AfcToolchanger.cmd_AFC_SET_ACTIVE_TOOL
    options:
      docstring_style: numpy
      heading_level: 3

-----
[AFC_VERIFY_TOOL_DETECTED]
::: AFC_Toolchanger.AfcToolchanger.cmd_AFC_VERIFY_TOOL_DETECTED
    options:
      docstring_style: numpy
      heading_level: 3

-----
[ROUNDED_G0]
::: AFC_rounded_path.RoundedPath.cmd_ROUNDED_G0
    options:
      docstring_style: numpy
      heading_level: 3

### Part Cooling Fan Commands

These replace the standard `M106` and `M107` commands when a tool has a `fan` set.

-----
[M106]
::: afc_lib.toolchanger.fans.AFCToolFans.cmd_M106
    options:
      docstring_style: numpy
      heading_level: 3

-----
[M107]
::: afc_lib.toolchanger.fans.AFCToolFans.cmd_M107
    options:
      docstring_style: numpy
      heading_level: 3

## Toolchanger Calibration Commands

These commands are only available with `backend: native` and `backend: atc`. See
[Toolchanger Calibration](../../toolchanger/calibration.md) for a step-by-step guide.

-----
[AFC_CALIBRATE_DOCK]
::: afc_lib.toolchanger.dock_position.AFCDockPositionCalibration.cmd_AFC_CALIBRATE_DOCK
    options:
      docstring_style: numpy
      heading_level: 3

-----
[AFC_CALIBRATE_DOCK_PATH]
::: afc_lib.toolchanger.dock_path.AFCDockPathCalibration.cmd_AFC_CALIBRATE_DOCK_PATH
    options:
      docstring_style: numpy
      heading_level: 3

-----
[AFC_CALIBRATE_TOOL_Z]
::: afc_lib.toolchanger.tool_z.AFCToolZCalibration.cmd_AFC_CALIBRATE_TOOL_Z
    options:
      docstring_style: numpy
      heading_level: 3

### Dock Path Dialog Commands

The buttons of the `AFC_CALIBRATE_DOCK_PATH` dialog run these commands. They only work while a dock path
calibration is running.

-----
[AFC_DOCK_PATH_JOG]
::: afc_lib.toolchanger.dock_path.AFCDockPathCalibration.cmd_AFC_DOCK_PATH_JOG
    options:
      docstring_style: numpy
      heading_level: 3

-----
[AFC_DOCK_PATH_BACK]
::: afc_lib.toolchanger.dock_path.AFCDockPathCalibration.cmd_AFC_DOCK_PATH_BACK
    options:
      docstring_style: numpy
      heading_level: 3

-----
[AFC_DOCK_PATH_RECORD]
::: afc_lib.toolchanger.dock_path.AFCDockPathCalibration.cmd_AFC_DOCK_PATH_RECORD
    options:
      docstring_style: numpy
      heading_level: 3

-----
[AFC_DOCK_PATH_REMOVE]
::: afc_lib.toolchanger.dock_path.AFCDockPathCalibration.cmd_AFC_DOCK_PATH_REMOVE
    options:
      docstring_style: numpy
      heading_level: 3

-----
[AFC_DOCK_PATH_APPLY]
::: afc_lib.toolchanger.dock_path.AFCDockPathCalibration.cmd_AFC_DOCK_PATH_APPLY
    options:
      docstring_style: numpy
      heading_level: 3

-----
[AFC_DOCK_PATH_CANCEL]
::: afc_lib.toolchanger.dock_path.AFCDockPathCalibration.cmd_AFC_DOCK_PATH_CANCEL
    options:
      docstring_style: numpy
      heading_level: 3
