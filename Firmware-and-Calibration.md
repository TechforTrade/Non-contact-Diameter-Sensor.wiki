## Introduction
To keep the cost and size of the diameter sensor to a minimum, the diameter sensor was designed using low cost components such as an Arduino Nano, low cost laser diode and a lens for Google Cardboard. Use of these components makes calibration a bit of a process. Do to the limited memory and speed of the Arduino Nano, there are two pieces of firmware. One for calibration and one for normal use. Also, because the diameter sensor lacks its own user interface, Processing is used to display data from the diameter sensor during the calibration process. The files are all located in the firmware folder.
**1. Diameter_Sensor** - This is loaded onto the Arduino Nano and used to run the diameter sensor after it has been calibrated.
**2. Diameter_Sensor_Calibration** - This is loaded onto the Arduino Nano and used to run the diameter sensor during calibration.
**3. Diameter_Sensor_UI** - This code is written in Processing and is used to collect calibration data from the Arduino Nano and then work it up once calibration is complete.

It is assumed that you are familiar with uploading code to an Arduino. If not, check the [Arduino-Getting Started](https://www.arduino.cc/en/Guide/HomePage) page.  It is also assumed that you are familiar with using Processing. If you need help with Processing, check the [Processing website](https://processing.org/).

There are Four main steps to calibration: 
1. Collimation
2. Adjusting the filter
3. Aligning the Laser with the Sensor
4. Making the Map
 

### Collimating the Laser
The laser must be positioned at the focal point of the lens. This is done on Step **** of the assembly procedure. With the laser at the focal point of the lens, a collimated beam will be produced. 
**Step 1:** With the laser installed in the Laser mount, insert the laser mount into the diameter sensor as far as it will go. 

**Step 2:** Secure it in place with a couple of drops of hot glue at the back. You may need to remove this at some point so don't use too much hot glue.

**Step 3:** Upload Diameter_Sensor_Calibration.ino to the Arduino Nano on the electronics board.

**Step 3:** Connect the wires that go to the laser to the electronics board, but don't place the electronics inside the diameter sensor. Make sure you get positive and negative correct!

**Step 4:** Power the board with a USB cable or by supplying 12 v to the 12 v terminal on the board. The laser should turn on.

**Step 5:** Loosen the M3 screw that retains the laser enough that you can move the laser in the mounting hole.

**Step 6** Move the laser in or out until it is at the focus of the lens. You will know it is at the focus when the image produced on a piece of paper held in the laser beam does not change size when you move the paper closer or farther away. The image will be circular when the paper is in between the two sides of the sensor and it will be a horizontal bar when the paper is behind the sensor. Make some marks on the paper so that you can be certain that the image isn't changing size.

**Step 7:** Tighten the M3 screw to hold the laser in place.

**Step 8:** Re check the image to make sure the laser didn't move when tightening.




