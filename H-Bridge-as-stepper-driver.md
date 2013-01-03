_UPDATE: This page is out-dated and works only with the Grbl v0.7 branch.  Grbl doesn't officially support H-bridge drivers and recent versions do not work with this code. There are also have been too-many-to-list bug fixes pushed since v0.7. But if you have updated code to work with the new versions, please let us know!_

GRBL can also be used to create the step pulses. This allows simple transistor arrays such as the uln2003 to be used as stepper driver. 
Example wiring can be found [here](http://ssecganesh.blogspot.de/2008/05/driving-stepper-motor-using-uln2003.html).

Only 3 files need to be changed. Support for limit switches is removed because all i/o pins are used for the motors.
The code is [here](https://gist.github.com/3238961).

The pin definitions can be adjusted in stepper.c

This setup does not have current limiting!