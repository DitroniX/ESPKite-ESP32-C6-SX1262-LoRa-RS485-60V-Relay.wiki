# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/wiki/Schematic-Diagrams) provide the component-level wiring.

## ESPKite — 1.2606.105

<a href="https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/blob/main/Datasheets%20and%20Information/Diagrams/espkite-Board-Devices-and-Interfaces-1.2606.105-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — ESPKite — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/main/Datasheets%20and%20Information/Diagrams/espkite-Board-Devices-and-Interfaces-1.2606.105-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/main/Datasheets%20and%20Information/Diagrams/espkite-Board-Devices-and-Interfaces-1.2606.105-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/main/Datasheets%20and%20Information/Diagrams/espkite-Board-Devices-and-Interfaces-1.2606.105-r2.png" alt="ESPKite board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- E22-900M22S / SX1262 radio assembly shown.
- Relay and radio switching use discrete FETs.
- SSP9481 supply; check fitted rail/jumper options.

Schematic source: **ESPKite ESP32C6 E22-900M22S SX1262 1.2606.105.sch**, 1 sheet. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 128 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/main/Datasheets%20and%20Information/Diagrams/espkite-Board-Devices-and-Interfaces-1.2606.105-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/main/Datasheets%20and%20Information/Diagrams/espkite-Board-Devices-and-Interfaces-1.2606.105-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| RLY1 | HK4100F | 1 | Supporting circuitry and interconnect |
| U5 | TMP102 | 1 | I²C devices |
| C17 | 100n 10V | 1 | Supporting circuitry and interconnect |
| S1 | TS-14mm | 1 | Serial interfaces and programming |
| C9 | 100n 10V | 1 | Serial interfaces and programming |
| D9 | RB168VAM150 | 1 | Supporting circuitry and interconnect |
| J4 | TYPE C | 1 | Serial interfaces and programming |
| R38 | 5K1 | 1 | Supporting circuitry and interconnect |
| R39 | 5K1 | 1 | Supporting circuitry and interconnect |
| U9 | UMH3N | 1 | Serial interfaces and programming |
| U7 | TPD4E1U06DCKR | 1 | Serial interfaces and programming |
| U3 | ESP32-C6 U.FL | 1 | Controller and host |
| U6 | SSP9481 | 1 | Supply and power distribution |
| L1 | 15u 850mA | 1 | Supporting circuitry and interconnect |
| R33 | 49K9 | 1 | Supporting circuitry and interconnect |
| R37 | 16K2 | 1 | Supporting circuitry and interconnect |
| C28 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D12 | RB168VAM150 | 1 | Supporting circuitry and interconnect |
| C27 | 100n 100V | 1 | Supporting circuitry and interconnect |
| R36 | 124K | 1 | Supporting circuitry and interconnect |
| C29 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C30 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| D6 | Blue | 1 | Supporting circuitry and interconnect |
| F1 | 500mA/1A | 1 | Supporting circuitry and interconnect |
| D10 | RB168VAM150 | 1 | Supporting circuitry and interconnect |
| U8 | CH343P | 1 | Serial interfaces and programming |
| R34 | 124K | 1 | Supporting circuitry and interconnect |
| R35 | 124K | 1 | Supporting circuitry and interconnect |
| D11 | Green | 1 | Supporting circuitry and interconnect |
| C24 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C25 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C26 | 10u 100V | 1 | Supporting circuitry and interconnect |
| C7 | 100n 10V | 1 | Supporting circuitry and interconnect |
| S2 | TS-14mm | 1 | Serial interfaces and programming |
| C6 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C10 | 100n 10V | 1 | Serial interfaces and programming |
| C23 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C32 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C22 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C19 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C18 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C20 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R28 | 16K2 | 1 | I²C devices |
| R4 | 16K2 | 1 | Supporting circuitry and interconnect |
| R2 | 16K2 | 1 | Supporting circuitry and interconnect |
| R6 | 120R | 1 | Serial interfaces and programming |
| R3 | 5K1 | 1 | Serial interfaces and programming |
| R7 | 5K1 | 1 | Serial interfaces and programming |
| D1 | SM712 | 1 | Serial interfaces and programming |
| 60V | TP | 1 | Supporting circuitry and interconnect |
| 3V3 | TP | 1 | Supporting circuitry and interconnect |
| D2 | Red | 1 | Controller and host |
| D8 | Red | 1 | Supporting circuitry and interconnect |
| R11 | 5K1 | 1 | Controller and host |
| U1 | E22-900M22S | 1 | SPI, radio, and storage |
| JP1 | 2P | 1 | Supporting circuitry and interconnect |
| C4 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R19 | 5K1 | 1 | Controller and host |
| R17 | 5K1 | 1 | Controller and host |
| R22 | 5K1 | 1 | Controller and host |
| R24 | 5K1 | 1 | Controller and host |
| R18 | 5K1 | 1 | I²C devices |
| R20 | 5K1 | 1 | I²C devices |
| R23 | 5K1 | 1 | Serial interfaces and programming |
| R25 | 5K1 | 1 | Serial interfaces and programming |
| R27 | 16K2 | 1 | Controller and host |
| C3 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C31 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| R29 | 5K1 | 1 | Controller and host |
| U4 | P24C64C | 1 | I²C devices |
| C15 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C16 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C5 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R30 | 5K1 | 1 | Controller and host |
| R9 | 5K1 | 1 | SPI, radio, and storage |
| R31 | 5K1 | 1 | SPI, radio, and storage |
| C8 | 100n 10V | 1 | SPI, radio, and storage |
| R32 | 5K1 | 1 | SPI, radio, and storage |
| C21 | 10u 100V | 1 | Supporting circuitry and interconnect |
| ALM | TP | 1 | I²C devices |
| J2 | JST12P | 1 | Serial interfaces and programming |
| JP2 | 2P | 1 | Serial interfaces and programming |
| C1 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C2 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D4 | RB521S-30DP-TP | 1 | Supporting circuitry and interconnect |
| R8 | 16K2 | 1 | Controller and host |
| D5 | Yellow | 1 | Supporting circuitry and interconnect |
| R5 | 16K2 | 1 | Supporting circuitry and interconnect |
| D3 | Yellow | 1 | Controller and host |
| C13 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C14 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C12 | 100n 10V | 1 | Controller and host |
| R26 | 5K1 | 1 | Controller and host |
| TB4 | TB2-OR | 1 | Supporting circuitry and interconnect |
| TB2 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB1 | TB2-BK | 1 | Serial interfaces and programming |
| TB3 | TB2-GN | 1 | Supporting circuitry and interconnect |
| J1 | SMA F (3GHz) | 1 | SPI, radio, and storage |
| U2 | CS48520AD | 1 | Serial interfaces and programming |
| D7 | Green | 1 | Supporting circuitry and interconnect |
| R10 | 16K2 | 1 | Controller and host |
| Q2 | BSS138 | 1 | GPIO, analogue, and local control |
| Q1 | BSS138 | 1 | GPIO, analogue, and local control |
| C33 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C34 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| J3 | JST6P | 1 | Controller and host |
| Z1 | BZX584C3V3 | 1 | Supporting circuitry and interconnect |
| R16 | 16K2 | 1 | Supporting circuitry and interconnect |
| R21 | 5K1 | 1 | Controller and host |
| R12 | 124K | 1 | Supporting circuitry and interconnect |
| R13 | 124K | 1 | Supporting circuitry and interconnect |
| R14 | 124K | 1 | Controller and host |
| R15 | 16K2 | 1 | Controller and host |
| TXEN | TP | 1 | SPI, radio, and storage |
| GND | TP | 1 | Supporting circuitry and interconnect |
| C11 | 100n 100V | 1 | Supporting circuitry and interconnect |
| R40 | 5K1 | 1 | Controller and host |
| D13 | RB521S-30DP-TP | 1 | Supporting circuitry and interconnect |
| D14 | RB521S-30DP-TP | 1 | Supporting circuitry and interconnect |
| D15 | Green | 1 | Controller and host |
| C35 | 47u 6V3 | 1 | Supporting circuitry and interconnect |
| C36 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C37 | 100n 10V | 1 | Controller and host |
| C38 | 100n 10V | 1 | Controller and host |
| D16 | RB521S-30DP-TP | 1 | Supporting circuitry and interconnect |
| D17 | Green | 1 | Supporting circuitry and interconnect |
| R1 | 16K2 | 1 | Supporting circuitry and interconnect |
| C39 | 47u 6V3 | 1 | Supporting circuitry and interconnect |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/wiki/Schematic-Diagrams)
- [GPIO Pin Matrix](https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/wiki/GPIO-Pin-Matrix)
