General Notes:
 * There is no high voltage present when doing this wiring (as long as you are not really dumb), but please make sure everything is well isolated.
 * It will help to temporarily install some of the parts to make sure you get the wire lengths right.
 * For wire colors
   * Black is typically used to denote the 'hot' wire. For this wiring, I ran out of black, so I used blue for hot in some cases.
   * White is the neutral wire. 
   * Either green or bare copper is the safety earth. 
 * For all of this wiring, I used 18 gauge wire.

### Fuse Holder

Solder a 3" length of black/blue wire to the side terminal of the fuse holder. On the other end, crimp a [.25" QC terminal](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/42743-1/288392). Use heatshrink to cover the exposed metal where possible.

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_fuse_holder.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_fuse_holder.jpg)

### Main AC wire harness

The most complicated wire harness will be the wire that goes from the fuse holder to the other components.

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_main_harness.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_main_harness.jpg)

From the heatshrink in the middle:

| Description | Wire Direction  | Length | Termination |
| ------------- | ------------- | ------------- | ------------- |
| Line voltage to AC/DC converter  | Left  | 2.5" | [VH Crimp Contact](https://www.digikey.com/en/products/detail/jst-sales-america-inc/SVH-21T-P1-1/26213076) |
| Line voltage from fuse | Left | 4" | [.110 QC Terminal](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/63093-1/2259263) |
| Line voltage to relays | Right | 3", 3.5", 4", 4.5" | [Wire ferrule](https://www.mcmaster.com/7950K72/) |

In addition to the black/blue hot wires, there is a neutral wire that connects to the crimp housing going to the AC/DC converter. The white wire is 4" long and is terminated on one end by a [VH Crimp Contact](https://www.digikey.com/en/products/detail/jst-sales-america-inc/SVH-21T-P1-1/26213076) and on the other by a [.25" stacked QC terminal](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/61944-1/290333)

The hot and neutral wires going to the AC/DC converter should be inserted into a [housing](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/1-1123722-3/686667) in the locations shown. The third location is not used.
