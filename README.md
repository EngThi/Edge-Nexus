# Edge Nexus: Standalone Industrial Edge Controller

Edge Nexus is an industrial controller designed for noisy environments. Its
ESP32-S3 is protected from field inputs by optocouplers, while an SP3485
transceiver provides RS-485/Modbus connectivity.

## Features

- ESP32-S3 controller with Wi-Fi and Bluetooth
- Four optocoupler-isolated inputs using PC817 devices
- RS-485 interface using an SP3485 transceiver
- LM2596 buck converter for a 12-19 V DC input
- Two 5 V relays for switching external loads
- INA219 power monitor, SHT41 temperature/humidity sensor, and DS3231 RTC
- MicroSD slot for local telemetry logs
- 40-pin expansion/service header
- Separate front HMI board with WS2812B status LEDs and a tactile button

## Design

### Main controller

![Main controller PCB](Docs/assets/main_shield_3d_v2.png)

The board separates field wiring from the ESP32 logic section. PC817
optocouplers pass input states across the isolation barrier, and the
40-pin header remains available for service and expansion.

### Front HMI

![Back of the front HMI board](Docs/assets/Back_HMI_View.png)

### Enclosure

The enclosure provides mounting points for the controller, relays, and
front-panel board.

![Controller enclosure](Docs/assets/complete_render_enclousure.png)

## Power and wiring

The board accepts 12-19 V DC through a barrel jack. Verify the input
polarity and supply rating before powering the board.

Field sensors and actuators connect on the board's isolated input side. The
PC817 devices transfer input states to the ESP32 logic side without a direct
electrical connection across the isolation barrier.

## Firmware

The `software/main.py` firmware is written for MicroPython on the
ESP32-S3. The board can also be programmed with C/C++ using Arduino IDE,
PlatformIO, or ESP-IDF.

For MicroPython, use the official
[ESP32-S3 firmware](https://micropython.org/download/ESP32_GENERIC_S3/), enter
the board's boot mode, and flash the firmware with a compatible tool. The
pin assignments are documented at the top of `software/main.py`.

The SP3485 interface supports RS-485 and Modbus RTU. Telemetry can be
recorded locally to the MicroSD card as CSV data.

## Hardware files

- `BOM.csv` — consolidated parts list
- `Hardware/Main_Shield/` — main controller PCB, fabrication files, and schematic
- `Hardware/Front_HMI/` — front-panel PCB, fabrication files, and schematic
- `Hardware/3D_Models/` — enclosure and board models
- `Docs/` — board views, schematics, and enclosure renders

Fabrication files and component quantities are provided for reference. Parts,
manufacturing, and shipping costs vary by supplier and order.

## Build notes

See [JOURNAL.md](JOURNAL.md) for engineering notes on the design evolution,
isolation layout, enclosure fit, and controller integration.
