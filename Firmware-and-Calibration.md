## Introduction
The diameter sensor was designed using low cost components such as an Arduino Nano, low cost laser diode and a lens for Google Cardboard. Use of these components makes calibration a bit of a process. Do to the limited memory and speed of the Arduino Nano, there are two pieces of firmware. One for calibration and one for normal use. Also, because the diameter sensor lacks its own user interface, Processing is used to display data from the diameter sensor during the calibration process. The files are all located in the firmware folder.

**1. Diameter_Sensor.ino** - For the Arduino Nano, this is used to run the diameter sensor after it has been calibrated.

**2. Diameter_Sensor_Calibration.ino** - For the Arduino Nano, this is used to run the diameter sensor during calibration.

**3. Diameter_Sensor_UI.pde** - This code is written in Processing, run from a computer to collect calibration data from the during the calibration process.


It is assumed that you are familiar with uploading code to an Arduino. If not, check the [Arduino-Getting Started](https://www.arduino.cc/en/Guide/HomePage) page.  It is also assumed that you are familiar with using Processing. If you need help with Processing, check the [Processing website](https://processing.org/). You can also just contact us for help. Don't be shy.

To calibrate the diameter sensor, complete the following three steps. The first two must be completed during the assembly of the diameter sensor: 
1. [Collimating the Laser](#collimating-the-laser)
2. [Adjusting the Filter and Laser Rotation](#adjusting-the-filter-and-laser-rotation)
3. [Making the Map](#making-the-map)
 
**NOTE:** The optical components of the diameter sensor must be  **VERY CLEAN** and free of scratches. Do not get finger prints on the lens, polarizing filter, sensor or glass window. Handle all components by their edges. If necessary clean the components prior to installation.

## Collimating the Laser
The laser must be positioned at the focal point of the lens. This is done on Step **** of the assembly procedure. With the laser at the focal point of the lens, a collimated beam will be produced. 
**Step 1:** With the laser installed in the Laser mount, insert the laser mount into the diameter sensor as far as it will go. 

**Step 2:** Secure it in place with a couple of drops of hot glue at the back. You may need to remove this at some point so don't use too much hot glue.

**Step 3:** Upload Diameter_Sensor_Calibration.ino to the Arduino Nano on the electronics board.

**Step 3:** Connect the wires that go to the laser to the electronics board, but don't place the electronics inside the diameter sensor. Make sure you get positive and negative correct!

**Step 4:** Power the board with a USB cable or by supplying 12 v to the 12 v terminal on the board. The laser should turn on.

**Step 5:** Loosen the M3 screw that retains the laser enough that you can move the laser in the mounting hole.

**Step 6** Move the laser in or out until it is at the focus of the lens. You will know it is at the focus when the image produced on a piece of paper held in the laser beam does not change size when you move the paper closer or farther away. The image should be bar shaped. Rotate the laser so that the bar is lined up with the slit in the sensor side. Doing so ensures that the intensity of the light will be even across the sensor. Adjust the laser so that the bar is the same size even when the paper is a few feet away from the diameter sensor. You can make some marks on the paper to help determine that the image isn't changing size. 

**Step 7:** Tighten the M3 screw to hold the laser in place.

**Step 8:** Re check the image to make sure the laser didn't move when tightening.

## Adjusting the Filter and Laser Rotation
The polarizing filter must be adjusted so that the laser does not saturate the sensor. Also the laser must be rotated so that the the 

**Step 1:** Connect any wires that have not yet been connected to the board. These are: laser, Gnd(laser), SDA, SCL, +12 v, GND, A+, A-, B+, B-. Make sure all of the wires (except the laser wires) run through the holes on the sensor side back cover to avoid the need to remove the electronics later on.

**Step 2:** Place the electronics board into the diameter sensor and slide it all of the way in.

**Step 3:** Place a drop of hot glue on each side of the board to hold it in place. Don't add too much glue. You may need to remove the board at a later time.

**Step 4:** Power the board using 12 v.

**Step 5:** Connect the USB on the Arduino Nano to a PC. Make sure that "Diameter_Sensor_Calibration.ino" is loaded onto the Arduino Nano.

**Step 6:** Open "Diameter_Sensor_UI.pde" in Processing and run it. You should see a graph showing the intensity of the laser measured by each of the pixels on the sensor.

**Step 7:** Place the polarizing filter into its groove in front of the lens. 

**Step 8** Rotate the polarizing filter until the only a couple of the pixels measure intensities at the top of the scale above 1000. The goal here is to make sure that the sensor isn't saturating but also to make sure that there is as much intensity as possible to provide contrast with the shadow of the filament. 

**Step 8:** If you notice that one side of the ccd array is consistently measuring higher intensities than the other, the laser will need to be rotated to provide an unbiased background. After rotating the laser, the polarizing filter will have to be re adjusted. Note: DO NOT MOVE THE LASER IN OR OUT OF THE MOUNTING HOLE. THIS WILL DESTROY THE COLLIMATION OF THE BEAM.

**STEP 9:** Tighten the M3 screw so that the laser is locked in place.

**Step 10:** Add a drop of hot glue to the edge of the polarizing filter to hold it in place. 

Sorry for all of the hot glue. It will be removed from the design in the next revision.

## Making the Map
Due to a variety of potential factors (alignment, imperfect collimation, lens issues, etc.), the shadow of the filament detected by the diameter sensor might not be exactly the same size as the filament. To help remedy this, a map is made between what is expected and what is actually observed using a standard piece of filament. Then a map is created between the two. Later, when a piece of filament is measured, the map is used to improve the value for the diameter of the filament.

**NOTE:** Any time the sensor or laser is removed the diameter sensor will have to be recalibrated.

**Step 1** Make sure all of the diameter sensor covers are in place. The usb port on the Arduino Nano should be accessible and the wires for the stepper motor and usb should be lead through the back cover.

**Step 2:** Measure a standard piece of filament to the nearest 1/100th of a mm and record the value. then clamp the standard into the filament holder on the calibration device.

**Step 3:** Clamp the diameter sensor into the calibration device as shown in the image below. Center the the diameter sensor so that the filament is in the middle between the laser and sensor. Measurements taken will tend to be the best when taken in the area where calibration is done.

<img src="https://github.com/TechforTrade/Non-contact-Diameter-Sensor/blob/master/img/Calibration Setup.JPG" alt="Calibration Setup" width="400"/>

**Step 4:** Attach the wires (A+, A-, B+, B-) coming from the stepper driver to the stepper motor on the calibration setup.

**Step 5:** Make sure that "Diameter_Sensor_Calibration.ino" is loaded onto the Arduino Nano.

**Step 6:** Power the board via the 12 volt input.

**Step 7:** Open "Diameter_Sensor_UI.pde" in Processing. On line 90, change the value of filamentDia to the diameter of your standard.

**Step 8:** Connect the Arduino Nano to the PC with a USB cable and run the sketch. You should see a graph of the pixel intensities as you did when adjusting the polarizing filter. 

**Step 9** If you don't see the shadow of the filament standard, rotate the lead screw by hand until the shadow is fully in view.

**Step 10:** To start the calibration scan press '1'. The calibration device will now move the filament to its home position. It will then move to the background position with the filament to the side of the sensor. After the background is collected, the filament will be moved back to the home position and the scan will begin. The filament is moved across the entire sensor while intensity data is collected.

**Step 11** When the scan is complete, press 'p' to create the a sensor map that can be used by Processing. Then press 'c' to create a map that can be used by Arduino.