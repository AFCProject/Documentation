--8<-- "includes/u1/need_to_install_extended_fw.md"

Since Snapmaker has a custom and heavily modified version of Klipper, the following is what AFC works with on the U1. Given how AFC works and remaps all T(n) macros some of the stock U1 functionalities will not work with AFC installed. Below is a compiled list of what works with AFC install and what does not work(this is not an exhaustive list). Goal is to be able to add in support over time for the stock U1 functions that currently do work with AFC installed/enabled.

## Supports
- Using toolheads in standalone mode with integrated U1 loaders (no automated filament changer attached)
- Using automated filament changers attached to toolheads
- Assigning spoolman IDs when toolheads are loaded
- Remapping toolheads/lanes
- Infinite runout
- Automatically setting color/material type/vendor into Snapmaker print task config when loading filament to toolhead. This is the color/material/vendor that is normally set from the screen interface.
- Resume from pause and power loss
- Snapmaker's own power-on resume feature works correctly with AFC installed, AFC keeps its
  mapping synced with u1-klipper so the correct extruder is heated on resume
- More things can be found on [features](../features.md) page
- Stock spaghetti detection works with AFC installed
- Loading standalone lanes with side feeders work with AFC load commands or stock screen load interface
- Starting prints from the screen or from Snapmaker Orca, when printing with 4 or fewer colors
- Starting prints with more than 4 colors from the screen or from Snapmaker Orca, but only when
  `u1_outside_map_enable` is enabled in `AFC.cfg`. AFC then pauses and prompts you to pick which
  loaded lane goes with each T(n) macro instead of guessing or cancelling the print. See
  [Printing with more than 4 colors](#printing-with-more-than-4-colors) below for details.
- Toolhead calibration works with AFC enabled, no need to disable AFC just to run toolhead
  calibration

## Does Not Support
- Integration with RFID readers
- Automatic Flow Calibration, this can be done manually (see [Manual flow calibration with AFC installed](#manual-flow-calibration-with-afc-installed) section below)
- Automatic color mapping to toolhead/lane based off colors in print job
- Starting prints with more than 4 colors from the screen or from Snapmaker Orca, unless
  `u1_outside_map_enable` is enabled. Snapmaker's screen and Snapmaker Orca only track which of
  the 4 physical extruders a tool number uses, with no concept of an AFC lane, so once more than
  one lane can feed the same physical extruder there's no way for AFC to determine which lane was
  intended on its own. With the setting off (the default), these prints need to be started from
  the Fluidd/Mainsail file browser job selection instead, where AFC can map lanes correctly. See
  [Printing with more than 4 colors](#printing-with-more-than-4-colors) below.

And much more that has not been discovered yet.

## General Notes

<!--
Commenting this out for now since we have found that the PTFE inside can move
--8<-- "includes/snapmaker-u1-ptfe.md"
-->

- When using extruders in __standalone__ mode, choose one of the following ways to load filament to your toolhead after inserting filament into the feeders:
    - Once the feeders are done feeding you can manually move the filament to the toolhead gears. Once the toolhead filament sensor is triggered AFC will heat up the hotend and then finish loading to nozzle.
    - Load normally from the screen's loading section.
    - Use AFC to load by hitting the `Load Lane` button in the AFC panel.
    - Click on the correct T(n) macro.
    - Alternatively, if you start a print without preloading through AFC, AFC will load the filament automatically during the first print.

- Snapmaker U1 Extended Firmware by paxx12 does support CAN bus and its enabled by default, but you need to use a USB to CAN bus adapter or use a MCU in USB to CAN bridge mode. When setting up your MCU for CAN, be sure to specify `canbus_interface: can1` since CAN0 is the internal CAN bus chip that currently does not work. Should look something like the picture below:  
![can1_bus_mcu](../assets/images/can1_bus_config.webp)

- When flashing your automatic filament changer MCU, make sure you use [u1-klipper](https://github.com/Snapmaker/u1-klipper) github repository.
- When using automatic filament changes on your U1, you need to enable [buffer ramming](../buffers/buffer-ram-sensor.md#required-configuration) as AFC plugin does not use the current toolhead sensor when moving(homing) filament to the toolhead.

### Updating AFC
Update instructions can be found [here](../updates/updates.md#snapmaker-u1-printer) for updating AFC-Klipper-Add-On on your U1.

### Manual flow calibration with AFC installed
1. Load the filament that you would like to run flow calibration with and make sure toolhead is selected. If its not selected, run `AFC_SELECT_TOOL extruder=extruder(n)` where `n` is the toolhead to select(1-3), pass in `extruder` to select toolhead 0
1. After filament is loaded and toolhead is selected, run `FLOW_CALIBRATE TEMP=<target_temp>`.
1. Once done save the outputted flow calibration number, see the console below for which number to grab:
![u1_pa_console](../assets/images/u1/afc_u1_pressure_advance.webp)
1. In your slicer(using Orca Slicer for this example) put this number into your printer filament profile in the pressure advance box. Click the edit for your printer profile as show by the red arrow, and then input the value in to the __Pressure Advance__ box as show by the blue arrow. If this box is grayed out, click the __Enable pressure advance__ box above.  
(Note: Orca rounds to 4 digits after profile is saved)
![u1_pa](../assets/images/u1/setting_pa.webp)
1. Save profile with save button in upper right.

## Printing with more than 4 colors
!!! note
    It's preferred to start prints from the Fluidd/Mainsail web interfaces instead of the screen or Snapmaker Orca, since Fluidd/Mainsail gives a better prompt experience when starting prints.

Snapmaker's screen and Snapmaker Orca only track which of the 4 physical extruders each T(n)
macro uses, with no concept of an AFC lane. By default AFC cancels a print started this way once
more than 4 colors are used, since there's no reliable way to tell which lane was intended for
which T(n) on its own.

Enabling `u1_outside_map_enable: True` in `AFC.cfg` (and restarting Klipper) turns this into a
popup prompt instead of a cancelled print:

- AFC pauses the print and shows a dialog per T(n) macro used by the print, letting you pick
  which currently loaded lane it should use. The prompt also shows the color the extruder
  currently has loaded, if known, to help you pick correctly.

    ![remapping_prompt](../assets/images/u1/remapping_prompt.webp){: .center-image width="350" }

- If you're using single mapping (`AFC.cfg` defaults `enable_multiple_mapping` to `True`, so set
  it to `False` for single mapping) and there aren't enough loaded lanes to cover every T(n) in
  the print, or two T(n) macros would need to share the same lane, AFC instead offers a button to
  switch to multiple mapping (equivalent to `AFC_ENABLE_MULTIPLE_MAPPING ENABLE=1`) so one lane
  can answer to more than one T(n), or to cancel the print.
- Once every T(n) has a lane picked (or you've switched to multiple mapping), the print resumes
  automatically.

!!! warning
    When a print is started from the U1 screen or Snapmaker Orca, this prompt will not display
    on the U1's own screen. You'll need to open Fluidd/Mainsail to see and finish the prompt(s)
    before the print will resume.

This prompt only appears when more than 4 T(n) mappings changed from the screen/slicer at
once, loaded lanes don't cover every used T(n) in
single-mapping mode, or newly mapped T(n) merge onto a shared lane while the print uses more
than 4 T(n) macros. A change set at or below that is still adopted automatically, the same as
before this option existed, as long as the lanes it resolves to are staged at the toolhead or
loaded into the toolheads.