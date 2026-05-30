
# Welcome to the **ESPKite** FAQ

![ESPKite Family](https://github.com/DitroniX/ESPKite-ESP32-C6-SX1262-LoRa-RS485-60V-Relay/blob/main/Datasheets%20and%20Information/ESPKite%20Family%20-%20Feature.png)

## What is the DC range the ESPKite can be powered from?

ESPKite can be powered from a voltage range, 5V through to 60V, with maximum voltage of 75V DC.

## Can I power ESPKite from USB, whilst developing code, or in the field?

The board can be powered simultaneously from the Type C USB, and/or external DC.  

Both supplies are Schottky diode protected.

## Can I power ESPKite from 3V3?

All devices run from 3V3, so you could power the board from 3V3 directly, through either JST 1mm header.

Note: Be careful as powering 3V3 directly gives no protection to voltages or polarity.

## Can I power ESPKite from a Solar Panel?

Yes, you may power the ESPKite from a Solar panel, directly into the DC input.  

Voltage range is 5V through to 60V, with maximum voltage of 75V DC.

## Can I monitor the DC input voltage?

Yes, the ADC DC voltage is monitored via the ADC0 within the ESP32-C6.

## Can I see when the LoRa transmitter is operating?

Yes, a TX LED is provided.  This is Blue when TX.

## Can I use the Wi-Fi as well as LoRa?

Yes, an UF.L MHF3 connector is on the ESP32-C6.  So using a MHF3 to SMA Pigtail, you can easily add Wi-Fi.

## Can I use Wi-Fi Only?

Yes, You can easily just use the ESPKite on Wi-Fi, just by connecting a MHF3 to SMA Pigtail.  A PCB Jumper is provided to completely disable LoRa.

## When developing LoRa applications, can I disable the LoRa TX?

Yes, a PCB Jumper is provided to completely enable/disable LoRa.  It effectively is inline with the 3V3 to the SX2162.

## Can the RS-485 be used to monitor an external device and send the results out via LoRa?

Yes, you can either receive or transmit from either RS485 or LoRa.  Bridging the two in code.

## Can I fit a display to ESPKite?

Yes, using the 12W way JST 1mm header, you have access to power and I2C.  

Using the 6W way JST 1mm header, you have access to power and SPI.  

You could always use the optional [User Display Panel](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD).

## Can I fit a MicroSD to ESPKite?

Yes, using the 6 way JST 1mm header, you have access to power and SPI.  

You could always use the optional [User Display Panel](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD).

## What is the JST Connector Specifications?

Both JST connectors are 1mm SH. 6 Way and 12 way.

## Is the SMA standard, or Reverse SMA?

The SMA is standard SMA Female (i.e. socket).

## What is the current rating of the Relay?

The Relay is 3A maximum, 30V DC or 250V AC.

Multi-PCB layers are used to connect the relay to the terminal block.

## Is the relay Galvanically Isolated?

Yes, the relay is Galvanically Isolated.

Although it is capable of up to 250V AC, keeping voltages low, or using DC, is always advisable.

## Are the mounting holes isolated?

Yes, all mounting holes are isolated from the boards ground.

## Can I use the ESPKite RS485 as a slave/secondary, rather than a master?

Yes, a PCB jumper is provided to easily enable, or disable, the 120R termination load.

## Can I detect TX (PTT), for an external RF Power Amplifier?

Yes, two solder pads are provided on the PCB underside, which are TX Enable and Ground.

This output mirrors the TX Blue LED.   Voltage/Logic Level is 3V3 (High), on TX.

## Can I use a tactile button as a LoRa Test button?

Yes, the user button is connected to GP9 and can be easily software detected to enable any desired user function.

## Do I need a UART to flash the board?

The ESPKite, as are all my boards, has a standard USB-UART SDK interface on the board. ESD protected CH343P. 

So you can just plug in to a computer and it will give you a COM port and auto flashing (No buttons needed to be pressed).















