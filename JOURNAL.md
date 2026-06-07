# Edge Nexus Engineering Notes

Edge Nexus evolved from a single-board-computer carrier concept into a
standalone controller built around an ESP32-S3. The current design combines
protected field inputs, serial communications, local logging, and a
front-panel HMI.

## Isolation and power

The four input channels use PC817 optocouplers to separate field signals from
the ESP32 logic section. The PCB layout keeps the input and logic areas
distinct, with a 1.5 mm gap between them. The LM2596 buck-converter section
supplies the board from a 12-19 V DC input.

Manual routing was used around the isolation barrier after the autorouter
crossed the separation area. Clearance rules were adjusted and the design
rule check was rerun until it reported no errors.

## Controller and interfaces

The ESP32-S3 is the primary controller. The design adds an SP3485 for
RS-485, two relays, an INA219 power monitor, an SHT41 temperature/humidity
sensor, a DS3231 real-time clock, and a MicroSD slot for local logs.

The 40-pin header remains as a service and expansion connector. The
front-panel HMI is a separate 70 x 20 mm board with WS2812B status LEDs and
a tactile button.

## Mechanical integration

The enclosure was updated alongside the PCB to align mounting holes,
connectors, and front-panel openings. The ESP32-S3 and terminal blocks were
checked in the 3D assembly to avoid access and clearance conflicts. The
CR2032 holder is positioned beneath the raised controller module to reduce
board area.

## Firmware and assembly

The board is designed for MicroPython on the ESP32-S3. Its pin assignments
are listed in `software/main.py`. The bare PCBs are intended for hand
assembly; verify component orientation, isolation clearance, and continuity
before applying power.
