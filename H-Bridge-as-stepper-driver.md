UPDATE: This page is out-dated and works only with Grbl v0.7 branch. Recent versions do not work with this and contain too-many-to-list bug fixes since then. Grbl doesn't officially support H-bridge drivers, but if you have updated code to work with the new version, please let us know!

GRBL can also be used to create the step pulses. This allows simple transistor arrays such as the uln2003 to be used as stepper driver. 
Example wiring can be found [here](http://ssecganesh.blogspot.de/2008/05/driving-stepper-motor-using-uln2003.html).

Only 3 files need to be changed. Support for limit switches is removed because all i/o pins are used for the motors.
The code is [here](https://gist.github.com/3238961).

The pin definitions can be adjusted in stepper.c

This setup does not have current limiting!