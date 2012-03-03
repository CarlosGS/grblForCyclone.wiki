_Please feel free to contribute more up-to-date answers or questions!_


## Compiling Grbl

#### Where can I download a pre-compiled Grbl HEX file to flash onto my Arduino?
The pre-compiled Grbl HEX files are located in the [Downloads](https://github.com/grbl/grbl/downloads) tab on the main front page.

## Flashing Grbl

#### Does grbl overwrite the Arduino bootloader?  
No, grbl fits on the ATmega328P without having to overwrite the bootloader; you will still be able to upload Arduino sketches after flashing without having to re-burn the bootloader.  

## Connecting Grbl