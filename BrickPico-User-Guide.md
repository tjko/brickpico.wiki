# BrickPico User Guide

Bricpico is a smart PWM LED controller based around [Raspberry Pi Pico](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html) (RP2040 MCU). Brickpico is mainly meant to controlling various LED lights on LEGO models (LEGO Light Kits), but can be used to control any other (low current) LED lights or other small loads).

Brickpico operates as standalone controller that incorporates programmable timer to turn lights on/off on a schedule. BrickPico is an Open-source hardware (OSHW) project.

![BrickPico Diagram](https://github.com/tjko/brickpico/blob/main/images/brickpico-08-diagram.png?raw=true)


## Connectors and Jumpers

Connector|Description|Notes
---------|-----------|-----
J1|DC Power Input (DC Barrel Jack)|Allows easily connecting 12V DC power supply using 5.5mm (OD)/2.1mm (ID) plug.
J2|DC Power Input (Screw Terminals)|For directly connecting wire.
J3|SPI (LCD) connector|For future use to expand functionality (current firmware does not use this).
J4|I2C (OLED Display) connector|Current firmware supports 128x64 and 128x128 OLED displays.
J5|TTL (3.3V) Serial|Alternate to USB connection for configuring BrickPico.
J6|2.54mm (Dupont) pin header for outputs|For connecting LED lights to outputs using 0.1" pin (Dupont) cables.
JP1|Output Voltage Selector (5V / 3.3V)|For selecting nominal voltage for output connectors.


## LED Indicator Lights

LED|Name|Description
---|----|-----------
D18|DC IN|Indicates that board is receiving input power.
D21|VSYS|Indicates that Pico is receiving power.
D22|DC OUT|Indicates that outputs are receiving power.
D23|OUTPUT 1|Indicates that output 1 is on.
D25|OUTPUT 2|Indicates that output 2 is on.
D27|OUTPUT 3|Indicates that output 3 is on.
D29|OUTPUT 4|Indicates that output 4 is on.
D31|OUTPUT 5|Indicates that output 5 is on.
D33|OUTPUT 6|Indicates that output 6 is on.
D35|OUTPUT 7|Indicates that output 7 is on.
D27|OUTPUT 8|Indicates that output 8 is on.


# Powering BrickPico

BrickPico (unit itself) needs "12V" DC power supply.

- DC Input voltage range: 7-15 V
- DC Input nominal current (at 12V):
  - BrickPico-08: 1A
  - BrickPico-16: 2A

There is two power connectors to choose from:
- DC Barrel Plug (5.5mm/2.1mm) [JP1]
- Screw Terminal Blog (for connecting bare wired) [JP2]




