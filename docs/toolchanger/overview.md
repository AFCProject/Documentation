# Toolchanger Overview

!!! warning "Toolchanger support is currently in beta"
    Toolchanger support in AFC is still in active development. While functional, you may
    encounter bugs or rough edges. If you run into issues, please reach out first in the
    [Armored Turtle Discord](https://discord.gg/z2tgWEnfDT) for help and discussion. If the
    issue is confirmed, please also report it on the
    [AFC-Klipper-Add-On GitHub](https://github.com/AFCProject/AFC-Klipper-Add-On/issues)
    so it can be tracked and resolved.

AFC supports toolchanger setups, allowing AFC to manage filament loading,
unloading, and tool selection across multiple toolheads. This guide covers the four supported
lane-to-toolhead connection modes and explains how to configure each one.

## Toolchanger Backends

The `backend` option of `[AFC_Toolchanger]` selects what does the physical tool swap:

| `backend` | What changes the tools | Needs klipper-toolchanger |
|---|---|---|
| `ktc` (default) | [klipper-toolchanger](https://github.com/viesturz/klipper-toolchanger), or your own macros set with [`custom_tool_swap` and `custom_unselect`](configuration.md#custom_tool_swap-and-custom_unselect) | Yes, unless every tool uses custom macros |
| `native` | AFC, with your own pickup and dropoff gcode. See [Native Toolchanging](native.md) | No |
| `atc` | AFC, for tools that share one extruder motor, such as a hotend changer. Has built-in pickup and dropoff moves. See [ATC / Hotend Changer](atc.md) | No |

Existing configurations need no changes. Without a `backend` line AFC uses `ktc`.

### Before You Start With `ktc`

Before configuring AFC with the `ktc` backend, your toolchanger system must be fully installed and
verified working independently. If using [klipper-toolchanger](https://github.com/viesturz/klipper-toolchanger),
this includes confirming that `SELECT_TOOL`, `UNSELECT_TOOL`, tool offsets, and any docking
macros are all operating correctly. If you are not using klipper-toolchanger, ensure that any
custom tool selection and deselection macros are already set up and working before introducing
AFC. AFC layers on top of an existing working toolchanger system; attempting to configure AFC
before the toolchanger is functional will make troubleshooting significantly more difficult.

## Connection Modes

Each toolhead in your system is represented by an `[AFC_extruder]` section. Depending on how
filament reaches that toolhead, lanes are configured in one of the modes below. They work the same
with every backend. The examples
throughout this guide are based on an HTLF unit with the following layout:
 
- `lane1` → `extruder` (direct)
- `lane2` → `extruder1` (direct)
- `lane3` + `lane4` → `extruder2` (hub)
- `extruder3` + `extruder4` → standalone (no unit lane)  

__Note__: Ooze prevention in Orca can cause issues when automated filament changers are added to toolheads. To resolve this, see [Toolchange - Pass in Next Extruder Temperature](../toolchanger/slicer_config.md#toolchange---pass-in-next-extruder-temperature) for the required slicer change-filament gcode setting.

| Mode | Description |
|---|---|
| **Direct** | A single lane connects directly to a dedicated toolhead with no hub in between. Toolhead loading is triggered manually or via a toolchange. |
| **Direct Load** | Same as direct, but AFC automatically loads filament to the toolhead when a spool is inserted into the lane. |
| **Hub** | Two or more lanes from a unit share a single toolhead via a hub. |
| **Standalone** | A toolchanger toolhead has no AFC unit/lane attached; filament is loaded manually once filament is inserted and toolhead sensor is triggered. After a standalone toolhead is picked up, AFC will purge the first time if `poop` is enabled. This can also be disabled by setting `enable_standalone_purge: False` in `AFC.cfg` or per `AFC_extruder` config. |