The electronics for the diameter sensor are based around an Arduino Nano. It is powered using 12v and communicates with the master controller via IIC. 

### BOM
* **Arduino Nano** - Your basic Arduino Nano. No need to solder on the ICSP header unless you use it for programming.
* **TSL1402R** - This is the sensor, a linear CCD array. Unfortunately it has been discontinued and may be difficult to find. A suitable alternative needs to be identified.
* **Laser** - A 5v laser
* **Stepper Driver** - The stepper driver is included both for calibration and so that the diameter sensor can be used to control a motor. On the filament extruder, it is used to control the outfeed rollers.
