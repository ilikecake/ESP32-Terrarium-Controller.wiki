## Summary

A summary of the various wires required is below. Details of each wire is given afterwards.

Low Voltage:
| Wire          | Side 1 Connector | Side 2 Connector | Length        | Quantity      | Notes         |
| ------------- | ---------------- | ---------------- | ------------- | ------------- | ------------- |
| GPIO  | TS Connector  | Molex SL, 2-Pin, Unpolarized | 10" | 4 | 30 gauge |
| I2C  | M8 Connector, 4-Pin  | Molex SL, 4-Pin, Latching | 9" | 2 | 24-30 gauge |
| One Wire  | M8 Connector, 3-Pin  | Molex SL, 3-Pin, Latching | 9" | 2 | 24-30 gauge |
| LED  | Mini-Fit JR, 2x2 Pin  | DC Barrel Jack (QTY: 2) | 7" | 1 | 18 gauge |
| 12V Power  | DC Barrel Jack (molded)  | 4-pin power connector | 7" | 1 | 18 gauge, only two wires populated on side 2 |
| Neopixel  | Neopixel PCB  | Molex SL, 3-Pin, Unpolarized | 8" | 1 | 24-30 gauge |
| Relay  | Molex SL, 6-Pin, Unpolarized  | Molex SL, 6-Pin, Unpolarized | 7" | 1 | 24-30 gauge, pinout is not the same on both sides |
| On/Off Switch  | Slide Switch  | Molex SL, 4-Pin, Unpolarized | 8" | 1 | 24-30 gauge |

High Voltage:


## Low Voltage Wire Details

<details>
<summary>GPIO</summary>

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_GPIO.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_GPIO.jpg)

One wire will be connected to ground, and the other is connected to a weak pullup to the IO expander. I suggest using two wire colors to differentiate these wires, but it does not matter which wire goes to which side of the TS connector. 
</details>

<details>
<summary>I2C</summary>

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_i2c.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_i2c.jpg)

I2C requires four wires. I used 24 gauge for these. I suggest four wire colors, black, red, and two others.

| Wire Color     | Signal   | 
| ------- | ------- |
| Red | 3.3V Power | 
| Black | Ground | 
| Green | SDA | 
| Blue | SCL |

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_i2c_sl_side.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_i2c_sl_side.jpg) [<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_i2c_m8_side.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_i2c_m8_side.jpg)
</details>

<details>
<summary>One Wire</summary>

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_onewire.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_onewire.jpg)

One wire requires 3 wires. I used 24 gauge for these. I suggest three wire colors, black, red, one other.

| Wire Color     | Signal   | 
| ------- | ------- |
| Red | 3.3V Power | 
| Black | Ground | 
| Blue | Data | 

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_onewire_sl_side.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_onewire_sl_side.jpg) [<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_onewire_m8_side.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_onewire_m8_side.jpg)
</details>

<details>
<summary>LED</summary>

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_LED.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_LED.jpg)

These wires will be powering the LEDs. In my case, that is ~1.5A per strip, or about 18W. I used 18 gauge wires for these. I suggest two wire colors, red/yellow and black. I didn't have black, so I used blue.

| Wire Color     | Signal   | 
| ------- | ------- |
| Red | 12V Power | 
| Black | Ground |

* One side is a [DC barrel jack](https://www.digikey.com/en/products/detail/switchcraft-inc/712A/109407). The center should be 12V.
* The other side is a [2x2 Molex Mini-fit Jr connector](https://www.digikey.com/en/products/detail/molex/0039013045/3160117). The two pins closer to the latch should be ground.
</details>

<details>
<summary>12V Power</summary>

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_12v.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_12v.jpg)

This wire connects the AC to DC power supply to the mainboard. All the 12V power goes through this wire, so it should be reasonably thick. 

For this wire, start with a [premade DC cable assembly](https://www.digikey.com/en/products/detail/tensility/10-01779/5638255). Cut to length, and wire to a [4-pin connector](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/1-1123722-4/686668) with [crimp contacts](https://www.digikey.com/en/products/detail/jst-sales-america-inc/SVH-21T-P1-1/26213076). Only two wires of the connector need to be populated. Note that the crimp housing and contacts I list here are from different manufacturers. These are the ones I used and they worked fine. You can also use the contacts and sockets from the same manufacturer.
</details>

<details>
<summary>Neopixel</summary>

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_neopixel.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_neopixel.jpg)

Power and data for a single [Neopixel LED](https://www.adafruit.com/product/1558), so 24-30 gauge wire is plenty. I suggest using three wire colors: red, black, and a third color.

| Wire Color     | Signal   | 
| ------- | ------- |
| Red | 5V Power | 
| Black | Ground | 
| Yellow | Data |

The three pin connector here is unpolarized.
</details>

<details>
<summary>Relay</summary>

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_relay.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_relay.jpg)

Wire between the mainboard and the solid state relay board. I suggest at least three colors: red, black, and some third color. Red and black provide power to the low voltage side of the relay board, and the other four wires switch the solid state relays. The connector is the same on both sides, but note the different pinout on each side of the wire. In the picture above, the left side connects to the relay board and the right side to the mainboard.
</details>

<details>
<summary>On/Off Switch</summary>

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_slide_switch.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wiring_slide_switch.jpg)

Connects a [DPDT switch](https://www.digikey.com/en/products/detail/nidec-components/MFS201N-Z/5086556) to the mainboard. With a battery present, this switch is the only way to completely power down the MCU. This switch does two things:
 * Ties the EN pin of the feather to ground. This turns off the regulator on the feather and shuts down the MCU.
 * Ties the EN pin of the main switching regulator on the mainboard to ground. This turns off the 12v->5v step down regulator.
The combination of these two things removes all power from the mainboard except for on the battery pins. These enable signals are both low power, so 24-30 gauge wire is fine. I suggest two colors to differentiate between the ground and EN signals.
</details>