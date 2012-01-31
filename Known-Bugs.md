This wiki is intended to provide information on known bugs. Please feel free to contribute more known bugs and their work arounds as they are discovered.

#### Step/mm is always 5mm above what I want (ie. enter 2560 and you get 2565)
* There is a bug somewhere in the EEPROM settings. The easiest way to fix it is to type **$2=2560.00**. The zeros keep grbl from rounding too early. Entering a value 5mm lower than your desired value should also work.