# Exposing Lane Data for Third-Parties

AFC will store lane data in Moonraker's database at `<ip_address>/server/database/item?namespace=lane_data` so that
third-parties (like orca once support is added) can read this data and know what color, TD(if enabled), mapping,
material filament, etc. is in each lane.

Entries are keyed by `T(n)` mapping rather than by lane name, since a lane can be mapped to more than one `T(n)` macro
when [multiple mapping](lane-mapping.md#virtual-tools) is enabled. If a lane is mapped to more than one `T(n)`,
its data is duplicated under each mapped key so third-party tools can look up filament data by tool number directly.

Endpoint returns all mapped tools in system in a JSON format like the following:
```
{
    "namespace": "lane_data",
    "key": null,
    "value": {
        "T0": {
            "color": "#122B44",
            "colors": ["#122B44"],
            "color_mode": "solid",
            "td": 4.0,
            "material": "ASA",
            "vendor_name": "West3D",
            "name": "Armored Turtle Green",
            "filament_id": "",
            "bed_temp": 105,
            "nozzle_temp":245,
            "scan_time": "2025-09-14T03:13:27.189383Z",
            "lane": "0",
            "extruder_index": "0",
            "spool_id": 12345,
            "weight": "369",
            "initial_weight": "1000"
        },
        "T1": {
            "color": "#FFD700",
            "colors": ["#FFD700", "#C0C0C0"],
            "color_mode": "coaxial",
            "td": 4.0,
            "material": "ASA",
            "vendor_name": "West3D",
            "name": "Rainbow Dolos",
            "filament_id": "OFDSrzZ8",
            "bed_temp": 105,
            "nozzle_temp":245,
            "scan_time": "2025-09-14T03:13:27.189383Z",
            "lane": "1",
            "extruder_index": "0",
            "spool_id": 54321,
            "weight": "607",
            "initial_weight": "1000"
        },
        "T2": {
            "color": "",
            "colors": [],
            "color_mode": "",
            "material": "",
            "vendor_name": "",
            "name": "",
            "filament_id": "",
            "bed_temp": "",
            "nozzle_temp": "",
            "scan_time": "",
            "lane": "2",
            "extruder_index": "1",
            "spool_id": null,
            "weight": "",
            "initial_weight": ""
        }
    }
}
```

- Color: Current color filament loaded in lane, if filament was scanned with TD-1 then TD-1 scanned color is returned  
- Colors: Every color of the filament in order, each as `#RRGGBB`. A single-color filament gives a one-entry list, and
  an empty lane gives an empty list. Set from a Spoolman spool's `multi_color_hexes`, or with the `COLORS` parameter of
  [SET_COLOR](../klipper/internal/spool.md#AFC_spool.AFCSpool.cmd_SET_COLOR). See
  [Multi-color filaments](spoolman.md#multi-color-filaments)  
- Color Mode: How the colors run: `solid` for one color, `gradient` when the color changes along the filament's length,
  or `coaxial` when the colors run side by side, as in dual-color silk. Empty when the lane has no color  
- TD : Transmission distance if TD-1 is connected and enabled in system  
- Material: Material from spoolman or when manually entered with
  [SET_MATERIAL](../klipper/internal/spool.md#AFC_spool.AFCSpool.cmd_SET_MATERIAL) macro  
- Vendor Name: Filament spool manufacturer
- Name: Filament product name
- Filament ID: OrcaSlicer filament preset id for this lane's filament, used by Orca to automatically match the
  exact filament profile it was sliced with instead of falling back to a generic profile for the material. Set
  from a Spoolman filament's `orca_filament_id` extra field, or manually with
  [SET_FILAMENT_INFO](../klipper/internal/spool.md#AFC_spool.AFCSpool.cmd_SET_FILAMENT_INFO). Empty when unset. See
  [Slicer filament preset ID (OrcaSlicer)](spoolman.md#slicer-filament-preset-id-orcaslicer)
- Bed Temp: Bed temperature pulled from spoolman data  
- Nozzle Temp: Nozzle temperature pulled from spoolman data  
- Scan Time: Populated only when TD-1 is connected, enabled in the system, and filament has been scanned
- Lane: Tool number for this entry's `T(n)` key with the `T` stripped off. eg. entry key `T0` reports `"lane": "0"`  
- Extruder Index: Current extruder index that lane is attached to, useful in multi-toolhead setups where multiple lanes
  can be going to one toolhead. This variable is exposed so that third-party tools could use this variable to group
  filament/lanes attached to a single toolhead.
- Spool ID: Spool ID assigned to this lane via
  [SET_SPOOL_ID](../klipper/internal/spool.md#AFC_spool.AFCSpool.cmd_SET_SPOOL_ID) or
  [SET_NEXT_SPOOL_ID](../klipper/internal/spool.md#AFC_spool.AFCSpool.cmd_SET_NEXT_SPOOL_ID). Value is an integer when a
  spool is assigned, or `null` when the lane is empty/ejected
- Weight: Remaining filament weight left on the spool
- Initial Weight: Starting weight of a full spool of filament

!!! note

    Entries are keyed by `T(n)` as of version 1.3.0. Prior versions keyed entries by lane name (e.g. `lane1`) instead -
    update any third-party integration that reads this endpoint by lane name.
