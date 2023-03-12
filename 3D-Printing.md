The case is designed to be 3D printed. It consists of six parts.

| Part | Quantity | Picture |
| --- | --- | --- |
| Case Front | 1 | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/Printing_case_front.JPG" height="100"> |
| Case Back | 1 | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/printing_case_back.JPG" height="100"> |
| Button 1 | 1 | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/Printing_Button1.JPG" height="100"> |
| Button 2 | 1 | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/Printing_Button2.JPG" height="100"> |
| Display Holder 1 | 1 | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/printing_display_holder1.JPG" height="100"> |
| Display Holder 2 | 2 | <img src="https://github.com/ilikecake/ESP32-Wall-Display/blob/main/assets/printing_display_holder2.JPG" height="100"> |

Files to print are located [here](https://github.com/ilikecake/ESP32-Wall-Display/tree/main/printed%20parts), or uploaded to [Thingiverse](https://www.thingiverse.com/).

Print settings largely don't matter. I printed these parts in PLA at .2mm layer height. The parts should be oriented properly in the .STL files. However, it is important to note that the base has embedded nuts. The print should not use support, and the print will need to be paused at three points to install the nuts.

The first pause will be at 2.92mm off the build plate to install the nuts for the CPU and sensor holders. You will need to install two #2-56 nuts (red boxes), and two #4-40 nuts (purple boxes).

<img src="https://github.com/ilikecake/ESP32-Weather-Station/blob/main/Assets/3DP-base_nuts_step_1.JPG" height="300">

The second pause is at 9.65mm off the build plate to install three #4-40 nuts in the front case.

<img src="https://github.com/ilikecake/ESP32-Weather-Station/blob/main/Assets/3DP-base_nuts_step_2.JPG" height="300">

The final pause is at 15.67mm off the build plate to install three #8-32 nuts.

<img src="https://github.com/ilikecake/ESP32-Weather-Station/blob/main/Assets/3DP-base_nuts_step_3.JPG" height="300">

The method of implementing this pause will vary based on your slicing software. I use simplify 3D. To implement a pause in Simplify 3D:

First, use the preview feature to determine the layer at which we need to pause. Note that you want to pause *before* the top layer is placed on the hex cavities. Find the first layer that puts material above the hex cavity, and go one layer before that. Once you have the layer numbers, edit the process settings, go to the 'Scripts' tab, and add the following to the 'Post Processing' section.

`{REPLACE "\n; layer <REPLACE WITH YOUR LAYER NUMBER>," "\n;***PAUSE***\nM83\nG1 E-1.0 F6000\nG91\nG1 Z5.0\nG90\nG1 X10 Y280 F6000\nM84 E0\nM0\nM82\nG92 E0\n;layer <REPLACE WITH YOUR LAYER NUMBER>,"}`

in the image below, I am pausing at layer 87 and 319.

[<img src="https://github.com/ilikecake/ESP32-Weather-Station/blob/main/Assets/3DP-Simplify3D_settings_labeled.jpg" height="300">](https://github.com/ilikecake/ESP32-Weather-Station/blob/main/Assets/3DP-Simplify3D_settings_labeled.jpg)

That command will pause the print, move the print head up a bit, and to the back-left of the print bed out of the way. Note that it also retracts a few mm of filament. You will want to manually push the filament back to the nozzle before resuming the print.

If you want the details of what that command does you can look up what the G-codes do [here](https://marlinfw.org/meta/gcode/).
