# Button controls

!!!note "Original Design"

    The original design of this feature was created by @Trev1Ak and is available
    [here](https://discord.com/channels/1229586267671629945/1327060485408952340).

    This feature is now built into the AFC-Klipper-Add-On and can be enabled by following the instructions below.

    Do **NOT** use the provided Klipper config file from the original design, as it is not compatible with the
    AFC-Klipper-Add-On.

An optional feature that can be supported is the use of physical buttons to control various functionality of the AFC
system.

If enabled, and configured properly, the following functionality can be controlled via buttons:

Press <1.2 (short-press) seconds commands as follows:

- If no lane is loaded to tool head it will load commanded lane.
- If lane loaded to tool head is other than commanded lane it will unload other lane and load commanded lane.
- If the commanded lane is loaded to the tool head, it will automatically unload the lane.

Press >=1.2 (long-press) seconds commands as follows:

- If lane is loaded to tool head it will unload lane and eject spool
- If another lane is loaded to tool head it will only eject commanded lane and not interrupt other lanes.

BOM:

- 4ea Omron B3F-1026 switches/Optional verified off brand switches Amazon https://a.co/d/hmtJkk8
- 4ea JST 3 pin male connectors for AFC Lite board
- 3 Meters of 24awg or 28awg wire (your choice)

!!! note
    The section name (`lane1` below) must exactly match the name of the lane this button
    belongs to.

The minimal config needed for a normal switched button is:

```cfg
[AFC_button lane1]
pin: Turtle_1:BUTTON
```

See [AFC_button](../configuration/AFC_UnitType_1.cfg.md#afc_button-lane_name-section) for the full
configuration reference.

## Custom press gcode

By default a short/long press runs AFC's built-in load/unload/eject behavior described above. If you'd rather run
your own gcode instead (for example, to also home or run a custom macro), set `short_press_gcode` and/or
`long_press_gcode` on that lane's `[AFC_button lane_name]` section. Whichever one you set takes over completely for
that press type on that lane; leave it unset to keep the default behavior.

```cfg
[AFC_button lane1]
pin: ^!Turtle_1:SW6
short_press_gcode:
    RESPOND TYPE=command MSG="lane1 short press custom gcode"
    G28 X Y
long_press_gcode:
    RESPOND TYPE=command MSG="lane1 long press custom gcode"
```

## ADC buttons (resistor ladder)

Normally each button needs its own MCU pin. If you're short on pins, multiple buttons can instead share a single
ADC-capable pin wired as a resistor ladder: each button adds its own resistor to the ladder so every button
produces a different, distinguishable voltage on the shared pin. See
[ADC buttons (resistor ladder)](../configuration/AFC_UnitType_1.cfg.md#adc-buttons-resistor-ladder) for the wiring
option and full list of config values.

!!! note
    The section name (`lane1` below) must exactly match the name of the lane this button
    belongs to.

The minimal config needed for an ADC button is:

```cfg
[AFC_button lane1]
pin: Turtle_1:BUTTON
analog_range: 100,1000
analog_pullup_resistor: 4700
```

See [ADC buttons (resistor ladder)](../configuration/AFC_UnitType_1.cfg.md#adc-buttons-resistor-ladder) for the
full configuration reference.

### ADC button calibration

Rather than calculating each button's expected resistance by hand, AFC can walk you through a guided calibration
that measures it for you and fills in `analog_range` automatically.

1. Run `AFC_CALIBRATION` (or use the **AFC Calibration** button in the AFC panel) and pick **Button Calibration**
   from the prompt, shown when at least one ADC button is configured, to pick a button to calibrate, or calibrate
   every configured ADC button in one pass with **All Button**.
2. Follow the prompts: each selected button is calibrated in turn by pressing it twice (once released, then again
   once prompted) while AFC watches the ADC pin in the background and averages the two measured resistances.
3. Once every selected button is calibrated, save and restart Klipper so the new `analog_range` values take
   effect.

Calibration can be cancelled at any point, waits for each button to return to its released baseline before moving
on (so overlapping presses can't throw off a reading), and times out and cancels itself if a stage goes
unanswered for too long or a print starts while it's running. Button presses are ignored elsewhere in AFC while
calibration is active, so a load/unload can't fire mid-calibration.

![button_calibration](../assets/images/button_calibration.gif){: .center-image }
