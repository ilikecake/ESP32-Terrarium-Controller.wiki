For this project, I needed to get wires inside the terrarium for various sensors and climate control systems. I wanted to do that in a way that preserved the sealed nature of the cage as much as possible. To do that, I put together a small 3D printed box that can be attached to the side of the terrarium.

[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_installed.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_installed.jpg) [<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_installed_open.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_installed_open.jpg)

The box has two holes that go through the terrarium wall. The larger one I used for AC wires for things like lights and heaters. The smaller hole I used for low voltage sensors. I was able to fit five AC wires through the larger hole and five smaller diameter sensor wires (~.15" diameter) through the smaller hole.

## Bill of Materials
You will need the following parts to make this project.

| Part  | Quantity |
| ------------- | ------------- |
| 3D Printed Base  | 1  |
| 3D Printed Top  | 1  |
| [#4-40 Heat Set Inserts](https://www.mcmaster.com/93365A120/)  | 6  |
| [#4-40 Machine Screws, 5/8" Length](https://www.mcmaster.com/91772A112/) | 6  |
| Weatherstripping foam, .15" thick, .35" width  | A few inches  |

In addition, you will need screws to attach the base to the terrarium wall. The mounting holes in the base are .194" diameter, so #8 screws are the right size. I used [these](https://www.mcmaster.com/99461A350/).

## Assembly
1. Print the base ([STL](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/3D%20Prints/Wire%20Exit/Wire%20Exit%20Base.STL), [STEP](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/3D%20Prints/Wire%20Exit/Wire%20Exit%20Base.STEP), [Solidworks](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/3D%20Prints/Wire%20Exit/Wire%20Exit%20Base.SLDPRT)) and top ([STL](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/3D%20Prints/Wire%20Exit/Wire%20Exit%20Top.STL), [STEP](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/3D%20Prints/Wire%20Exit/Wire%20Exit%20Top.STEP), [Solidworks](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/3D%20Prints/Wire%20Exit/Wire%20Exit%20Top.SLDPRT)) parts. These parts should be printed to be reasonably strong. I used five wall layers and 50% infill.
1. Install heat set inserts into the six holes in the base.

   [<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_heat_set.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_heat_set.jpg)
1. Stick foam to the base and top parts as shown below. Make sure that the top can still fit on the case with the foam. The foam should only be inside the two slots in the side of the part.

   [<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_base_foam.jpg" height="200">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_base_foam.jpg)[<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_top_foam.jpg" height="200">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_top_foam.jpg)


## Installation
1. Choose where you want to install on the terrarium. I chose a spot on the side near the upper back.
1. Temporarily install the box to the side of the terrarium using the four mounting holes.

   [<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_mounting_dimensions.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_mounting_dimensions.jpg)
1. Using the center marking feature on the base, mark the side of the terrarium in four spots as indicated. This is the center of the holes you will cut to pass the wires through the terrarium wall.

   [<img src="https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_marking_locations.jpg" height="300">](https://github.com/ilikecake/ESP32-Terrarium-Controller/blob/main/Pictures/wire_entry_marking_locations.jpg)
1. Remove the base from the terrarium. You can now trim the center marking features from the base.
1. Drill the four holes in the side of the terrarium for the wire holes. The larger side should be drilled with a 1" diameter bit, the smaller side should be drilled with a 5/8" diameter bit. The drill holes should be centered on the marks you made in step 3.
1. Using a small saw or file, clean up the area between the two holes to form two slots. This doesn't have to look too pretty, as you will be covering it up with the base in a bit. Make sure there are not any sharp edges that might cut wires.
1. Reinstall the base to the side of the terrarium. Make sure that the large holes in the terrarium line up with the holes in the base.
1. Run wires through the holes and out the small slot on the side of the base. There are features on the larger side to zip-tie the wires to the base to keep them organized.
1. When all wires are run, screw the top onto the base. The foam should form a reasonably good seal around the wires.