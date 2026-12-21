# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/blob/4fb504d9dd0e2f66256535e8f5f7720f1ec816f5/Datasheets%20and%20Information/Diagrams/espkite-Board-Devices-and-Interfaces-1.2606.105-r2.pdf?v=d7fdb55dbcd4ca50" target="_blank" rel="noopener noreferrer">Printable PDF — ESPKite — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/4fb504d9dd0e2f66256535e8f5f7720f1ec816f5/Datasheets%20and%20Information/Diagrams/espkite-Board-Devices-and-Interfaces-1.2606.105-r2.png?v=bf53bd9a0c867905" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/4fb504d9dd0e2f66256535e8f5f7720f1ec816f5/Datasheets%20and%20Information/Diagrams/espkite-Board-Devices-and-Interfaces-1.2606.105-r2.png?v=bf53bd9a0c867905" alt="ESPKite board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **ESPKite**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest local schematic reviewed: **ESPKite ESP32C6 E22-900M22S SX1262 1.2606.105 Schematic.pdf** (1 sheet).

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| ESP32-C6 | Runs the application and provides the board GPIO and wireless interfaces. | ESP32-C6 framework; peripheral GPIO, I2C, SPI, and UART APIs |
| SX1262 radio module | Provides the LoRa radio interface. LoRaWAN requires the corresponding firmware stack and network settings. | SPI plus reset, busy, and interrupt signals; module-specific radio configuration |
| TMP102 | Measures temperature at the PCB sensor location and provides an alert output. | I2C; TMP102 driver or register access |
| 24C64-family EEPROM | Stores application parameters or other persistent data. | I2C with a 16-bit memory address; EEPROM driver or register transactions |
| RS-485 transceiver | Connects the MCU serial interface to the differential RS-485 bus. Modbus and DMX are application protocols, not functions implemented by the transceiver alone. | UART plus transmit/receive direction GPIO; protocol code when required |
| Relay outputs and drivers | Switch external circuits through the fitted relay contacts. The coil driver is controlled separately from the contact circuit. | GPIO or the board GPIO expander; see the pin matrix for control assignments |
| USB-to-UART bridge | Provides a host serial connection for flashing and console output. | USB host driver and MCU UART; no separate board application library is normally required |
| WS2812B status LED | Provides an addressable RGB status indication. | LED data GPIO; use the LED driver selected by the example |

## Interface and component references

- [GPIO Pin Matrix](https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/wiki/GPIO-Pin-Matrix)
- [RS485 Connections and Termination](https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/wiki/RS485-Connections-and-Termination)
- [Schematic Diagrams](https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/wiki/Schematic-Diagrams)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
