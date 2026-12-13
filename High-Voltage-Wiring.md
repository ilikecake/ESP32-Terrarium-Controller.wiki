This section gives general notes and an outline of the steps to install the high voltage wiring.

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

At this point, you should partially install the high voltage switching components. Start with the fuse holder, AC/DC converter, and relay board. With these components installed, you can attach the large wire harness we made above. Note the orientation of the fuse holder.

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_install_pcb.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_install_pcb.jpg)

Next, install the power entry module and NEMA 5-15 sockets. Note: install the sockets in the orientation show, with the ground pin towards the top of the case.

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_install_pwr_entry.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_install_pwr_entry.jpg) [<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_install_sockets.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_install_sockets.jpg)

Next you will need to install the wires to the NEMA 5-15 sockets on the bottom of the case. These wires need to be 14 gauge solid wire. Start with the four hot (black) wires. Bend them so that they go between the screw terminals on the relay board and the lower set of stab-in receptacles in the connectors. Push them in enough so that they stay put, but you don't need to cut the insulation at this point.

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_switched_hot.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_switched_hot.jpg)

Next, you will want to cut and terminate a white and green wire as shown below. One end of each wire is terminated with a [.25" QC connector](https://www.digikey.com/en/products/detail/te-connectivity-amp-connectors/42281-1/288367). Try to get the QC connector aligned as shown WRT the bends in the wire.

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_neutral_wire.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_neutral_wire.jpg)
[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_ground_wire.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_ground_wire.jpg)

Push these two wires into the other sets of stab in connectors as shown. The white (neutral) wire should be in the middle and the green (ground) wire is at the top. The wire does not need to be perfectly set in all the connectors at this step, just get them close.

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_neutral_gnd_wire_install_1.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_neutral_gnd_wire_install_1.jpg)

One at a time, starting at the socket farthest from the power entry, push the back cap onto the sockets to set the wires into the IDC sockets. This is very difficult to do by hand, but I had good luck using a C-clamp to push the cap onto the socket.

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_neutral_gnd_wire_install_2.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_neutral_gnd_wire_install_2.jpg)

In order, install the caps on the other three sockets. Plug in the neutral and ground wires to the power entry module as shown. At this point, also make sure the rest of the wires are fully installed and the screw clamps are tight.

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_neutral_gnd_wire_install_3.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/hv_wiring_neutral_gnd_wire_install_3.jpg)

Before continuing with assembly, test the high voltage section:
 * Double check your wiring and make sure there are no loose wires.
 * Install a fuse in the fuse holder.
 * Install the DC wire to the output connector of the AC/DC converter.
 * Verify the switch on the power entry module is off. *** Do not touch anything inside the HV section after this point ***
 * Plug in a power cord to the power entry module. 
 * Switch on the power entry module.
 * Observe the green LED on the power supply. It should tube on when you turn on the power.
 * Using a multimeter, measure the DC barrel connector on the output wire. It should give a voltage of ~12V.
 * Switch off the power supply and do not touch the high voltage section for a bit to give the large capacitors time to discharge.
