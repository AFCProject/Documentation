## BMCU Related Commands

These commands are used to manage a BMCU running the [BMCU-Klipper](https://github.com/jarczakpawel/BMCU-Klipper)
firmware through the `AFC_BMCU` unit driver (status, stopping the unit, calibrating its pressure buffers and
correcting where AFC thinks a lane's filament is). AFC's own tool changes (`T0`, `T1`, ...) and lane commands load
and unload BMCU lanes by themselves; none of these commands is needed for a normal print.

The commands under Status and Calibration take `UNIT=<unit name>`. The lane commands take `LANE=<lane name>`.

### Status & Diagnostics

-----
[AFC_BMCU_STATUS]
::: AFC_BMCU.afcBMCU.cmd_AFC_BMCU_STATUS
    options:
      docstring_style: numpy
      heading_level: 4

-----
[AFC_BMCU_STOP]
::: AFC_BMCU.afcBMCU.cmd_AFC_BMCU_STOP
    options:
      docstring_style: numpy
      heading_level: 4

### Calibration

`CALIBRATE_AFC LANE=<lane>` and `CALIBRATE_AFC BOWDEN=<lane>` measure a BMCU lane's `dist_hub` and the hub's
`afc_bowden_length`; see [Calibration Commands](calibration.md). The commands below are specific to the BMCU.

-----
[AFC_BMCU_CALIBRATE_BUFFER]
::: AFC_BMCU.afcBMCU.cmd_AFC_BMCU_CALIBRATE_BUFFER
    options:
      docstring_style: numpy
      heading_level: 4

-----
[AFC_BMCU_CALIBRATE_CANCEL]
::: AFC_BMCU.afcBMCU.cmd_AFC_BMCU_CALIBRATE_CANCEL
    options:
      docstring_style: numpy
      heading_level: 4

-----
[AFC_BMCU_SET_MERGER_DIST]
::: AFC_BMCU.afcBMCU.cmd_AFC_BMCU_SET_MERGER_DIST
    options:
      docstring_style: numpy
      heading_level: 4

### Lane Recovery

-----
[AFC_BMCU_CLEAR_LANE]
::: AFC_BMCU.afcBMCU.cmd_AFC_BMCU_CLEAR_LANE
    options:
      docstring_style: numpy
      heading_level: 4

-----
[AFC_BMCU_SET_LANE_AT_HEAD]
::: AFC_BMCU.afcBMCU.cmd_AFC_BMCU_SET_LANE_AT_HEAD
    options:
      docstring_style: numpy
      heading_level: 4
