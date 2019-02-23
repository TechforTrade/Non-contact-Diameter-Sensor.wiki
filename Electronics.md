The electronics for the diameter sensor are based around an Arduino Nano. It is powered using 12v and communicates with the master controller via IIC. 

## BOM

<table>
  <tr>
    <th>Image</th>
    <th>Name</th>
    <th>Description</th>
    <th>Source</th>
    <th>Qty</th>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Non-contact-Diameter-Sensor/blob/master/img/Arduino Nano.jpg" width="100" alt="Arduino Nano"></td>
    <td>Arduino Nano</td>
    <td>ICSP header not needed</td>
    <td>Various</td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Non-contact-Diameter-Sensor/blob/master/img/tsl1402r.png" width="100" alt="TSL1402R"></td>
    <td>TSL1402R</td>
    <td>This is the sensor, a linear CCD array. Unfortunately it has been discontinued and may be difficult to find. A suitable alternative needs to be identified.</td>
    <td>???</td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Non-contact-Diameter-Sensor/blob/master/img/Laser.jpg" width="100" alt="Laser"></td>
    <td>Laser</td>
    <td>Low cost laser in a 12mm housing. I found that slightly more expensive line lasers seemed to work better. NOTE: The lens on the end of the laser must be removed so that the laser diverges.</td>
    <td>ebay etc.</td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Non-contact-Diameter-Sensor/blob/master/img/Stepper Driver.jpg" width="100" alt="Stepper Driver"></td>
    <td>Stepper Driver</td>
    <td>A Pololu A4966 or compatable stepper driver. The microstepping must wrok well. I have found that some of the cheap drivers don't hit on all microsteps!</td>
    <td>ebay etc.</td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Non-contact-Diameter-Sensor/blob/master/img/7x2 Right Angle Header.jpg" width="100" alt="7x2 Right Angle Header"></td>
    <td>7x2 Right Angle Header</td>
    <td>In a pinch one might be made by bending extended leads on a two row female header. See CAD file.</td>
    <td>Digikey ED58435-ND</td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Non-contact-Diameter-Sensor/blob/master/img/2-pos 3.5mm Terminal Block.jpg" width="100" alt="2-pos 3.5mm Terminal Block"></td>
    <td>2-pos 3.5mm Terminal Block</td>
    <td>Make sure they can link together to make a strip</td>
    <td>ebay etc.</td>
    <td>5</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Non-contact-Diameter-Sensor/blob/master/img/15-pos Female Header.jpg" width="100" alt="15-pos Female Header"></td>
    <td>15-pos Female Header</td>
    <td>For mounting the Arduino Nano</td>
    <td>ebay etc.</td>
    <td>2</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Non-contact-Diameter-Sensor/blob/master/img/8-pos Female Header.jpg" width="100" alt="8-pos Female Header"></td>
    <td>8-pos Female Header</td>
    <td>For mounting the Stepper Driver</td>
    <td>ebay etc.</td>
    <td>2</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Non-contact-Diameter-Sensor/blob/master/img/Ceramic Capacitor 0.1uf.jpg" width="100" alt="Ceramic Capacitor 0.1uf"></td>
    <td>Ceramic Capacitor 0.1uf</td>
    <td></td>
    <td>ebay etc.</td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Non-contact-Diameter-Sensor/blob/master/img/2-pos Male Header.jpg" width="100" alt="2-pos Male Header"></td>
    <td>2-pos Male Header</td>
    <td>Used as the water sensor. Don't solder to board as it normally would be. The pins should extend 9mm below the board.</td>
    <td>ebay etc.</td>
    <td>1</td>
  </tr>
  <tr>
    <td><img src="https://github.com/TechforTrade/Non-contact-Diameter-Sensor/blob/master/img/Electronics Board.jpg" width="100" alt="Electronics Board"></td>
    <td>Electronics Board</td>
    <td>Designed as a single sided board with jumper wires on the top layer or as a double sided board. Use Eagle CAD files to make yourself or order from your favorite supplier.</td>
    <td><a href = "https://drive.google.com/uc?export=download&id=1ROSMUe2ObyLpfTkZ4DloDRcEHt5JMdwZ">sch</a>, <a href="https://drive.google.com/uc?export=download&id=1Y-cdEFA8wVS9S_NvfLH16-PRiq26Zhdp">brd</a></td>
    <td>1</td>
  </tr>

</table>

## Build Instructions
**Step 1:** Solder all of the components except jumper wires and the water sensor wire to the board. 

**Step 2:** If using a single sided board, solder the jumper wires into position on the top of the board. Note: The jumper wire connections can be seen in Eagle in the top layer of the board. 

**Step 3:** If the diameter sensor will be used in a water bath, solder two a two position male header into the water sensor position. The pins should extend about 9 mm below the board so that they are as close as possible to the bottom of the casing. If the casing begins to fill with water, these pins need to be the first things to get wet. Possibly make them too long and then cut to size after test fitting.

**Step 4:** After soldering the components into place on the board, it might be a good idea to do some testing to avoid damaging components when the electronics are powered up. This should only take a few minutes. Set your multimeter to the continuity setting so that it beeps if you find a short and do the following:

* Make sure each header pin is not shorted to either of its neighbors.
* Make sure that the 5V, 12V and ground traces are not shorted to each other.
* Make sure that none of the header pins are shorted to 5V, 12V or ground unless they are supposed to be.



