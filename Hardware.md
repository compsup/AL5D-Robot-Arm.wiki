# Hooking up the pins
Too be able too control the servo controller through the Arduino we need too communicate too it. We do this using Serial over TX and RX pins.
Connect the wires as follows:

Arduino ---> SSC-32U
- Ground on Arduino too G on the ssc-32u
- Pin 13 to RX
- Pin 12 to TX

## Optional Pins

Optionally you can power the Arduino directly from the ssc-32u instead from another power supply.
To do this connect two male-female jumper connectors from the 5v power on the ssc-32u to the vin port on the Arduino and the G on the ssc-32u to ground on the Arduino.