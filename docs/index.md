The AFC-Klipper-Add-On is a powerful tool designed to enhance the functionality of your multicolor system. It provides 
a seamless integration with Klipper, allowing for advanced control and monitoring of your 3D printing process while 
using multiple filaments. This documentation will guide you through the installation, configuration, and usage of
the AFC-Klipper-Add-On, ensuring you can make the most of its features.

This documentation is written to work for beginners and experienced users alike, though its style borrows a lot from
how Klipper documents itself, so some familiarity with Klipper and 3D printing will make things click faster. If
you're brand new to Klipper, it doesn't hurt to skim the [Klipper documentation](https://www.klipper3d.org/) first,
but don't feel like you need to be an expert before diving into the AFC-Klipper-Add-On.

The latest release of our software along with all release notes / CHANGELOG can be found:

 - [Releases](https://github.com/AFCProject/AFC-Klipper-Add-On/releases)
 - [CHANGELOG](https://github.com/AFCProject/AFC-Klipper-Add-On/blob/main/CHANGELOG.md)

If this is your first time installing AFC-Klipper-Add-On, head to the
[**Initial Startup Guide**](initial-startup/01-overview.md). It will walk you through assembly, flashing,
installation, and initial configuration for your specific unit type.

!!! note

    Throughout this documentation, when we refer to Klipper, it also applies to forks such as Kalico, unless 
    otherwise specified.

## Supported Filament Changers

AFC-Klipper-Add-On supports a variety of filament changer hardware, and multiple units (including
different types) can be combined on the same printer. See
[Additional Units](additional-units/index.md) for details on installing more than one unit.

- [**BoxTurtle**](https://github.com/ArmoredTurtle/BoxTurtle): The original Armored Turtle
  filament changer unit. Other unit types below inherit most of their configuration from BoxTurtle.
- [**HTLF**](https://www.printables.com/model/1249234-happyturtlelettucefeeder-htlf-by-armoredturtle-an): A four-lane, cam-based filament changer with drive and selector motors.
- [**HTLF2-Claymore**](https://github.com/ArmoredTurtle/HTLF-2-claymore-): Second revision of HTLF.
- [**NightOwl**](https://github.com/mjonuschat/NightOwl) by mjonuschat: 2 lane filament changer with filamentalist as the spool rewinder.
- [**QuattroBox**](https://github.com/Batalhoti/QuattroBox) by Batalhoti: BoxTurtle-style 4-lane filament changer with filamentalist as the spool rewinder.
- [**ViViD**](https://biqu.equipment/products/biqu-vivid) by BTT: A 4-lane, cam-based changer with a drive and selector motor. It has an integrated rewinder driven off the drive motor.
- [**EMU**](https://github.com/DW-Tas/EMU) by DW-Tas: Can expand out to as many lanes as needed; stock configurations are either 5 or 2 lanes. Uses filamentalist as the spool rewinder.
- **OpenAMS**: Custom board that can be swapped into a Bambu AMS1 unit.
- **ACE Pro / ACE Pro 2**: Anycubic's 4-slot filament changer. It moves filament itself over its own
  serial connection, so there are no steppers or pins to configure.
- **Creality CFS**: Creality's 4-slot filament box. It moves filament itself over its own RS-485
  connection, so there are no steppers or pins to configure. Up to four boxes share one chain.

In addition to these standalone units, AFC also supports [**toolchangers**](toolchanger/overview.md),
including multi-toolhead setups managed by AFC itself or through klipper-toolchanger,
[**hotend changers (ATC)**](toolchanger/atc.md), standalone toolheads (with or
without IDEX), and the [**Snapmaker U1**](toolchanger/snapmaker.md), which ships with
AFC-Klipper-Add-On built into its extended firmware.

## Organization

The documentation is organized into several sections, each covering a specific aspect of the AFC-Klipper-Add-On.

- [**Installation**](installation/getting-started.md): Step-by-step instructions on how to install the 
  AFC-Klipper-Add-On on your system.
- [**Configuration**](configuration/configuration_overview.md): Detailed information on how to configure the 
  AFC-Klipper-Add-On to work with your specific setup.
- [**Commands**](klipper/commands.md): Information on how to use the built-in macros and commands within the 
  AFC-Klipper-Add-On module.
- [**Troubleshooting**](troubleshooting/troubleshooting.md): Common issues and their solutions, as well as tips for 
  diagnosing and resolving 
  problems with the AFC-Klipper-Add-On.

Throughout the documentation, you'll find code snippets, configuration examples, and troubleshooting tips to help you get the most out of the AFC-Klipper-Add-On.

A few things to keep in mind as you read through the documentation:

You may come across items in the documentation in the following tabbed format:

-----

=== "First Tab"
    This is the first tab of a tabbed section. It contains information about the first option.

=== "Second Tab"
    This is the second tab of a tabbed section. It contains information about the second option or feature. It can 
    also be used to provide more in-depth information about a specific topic or feature.

-----

Annotations are also used throughout the documentation to provide additional information or context. These annotations 
are typically used to provide tips, warnings, or additional information that may be helpful to the reader. They are 
typically formatted as follows and can be expanded or collapsed by clicking on the title:

??? tip
    This is a tip annotation. 

??? warning
    This is a warning annotation. 

??? info
    This is an info annotation. 

??? note
    This is a note annotation. 

!!!note "Providing Feedback"

    We welcome your feedback on this documentation. If you have any comments (good or bad), simply click on the 
    Happy Turtle or Angry Turtle icons at the bottom of any page to provide feedback.

<center markdown="1">[![Join me on Discord](https://discord.com/api/guilds/1495561254293471282/widget.png?style=banner2)](https://discord.gg/z2tgWEnfDT)</center>
