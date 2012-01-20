_This wiki is intended to provide various instructions on how to compile grbl. Once compiled, you should have a brand new .hex file to flash to your Arduino. Please feel free to contribute more up-to-date or alternative methods._

# For Mac OS X: 
_Last updated: 2012-01-20_.
_Tested on OS X 10.7, 10.4 and the Arduino IDE r22,v1.0_

Thanks to the great people working on the Arduino IDE, just about everything you need to compile grbl is included in their [software](http://arduino.cc/en/Main/Software) package. (NOTE: You may or may not need the _**free**_ [Mac OS X Developer Tools](http://developer.apple.com/xcode/). Not sure, since I've always had them installed. Only install this if the following instructions do not work.)

The trickiest part is setting up the environment path for the compilers included in the Arduino software. To do this, you'll need to first locate where they are. Depending on where you place your Arduino.app software, this will usually be located in: _/Applications/Arduino.app/Contents/Resources/Java/hardware/tools/avr/bin_

**To add the compiler path:** Open the Terminal.app in /Applications/Utilities. 

Then type: _nano ~/.bashrc_ to edit your shell config file.  

Now add this line at the end of the file: _export PATH=$PATH:/Applications/Arduino.app/Contents/Resources/Java/hardware/tools/avr/bin_ or whatever your path happens to be.

Press _Crtl-X_ to exit and select _Yes_ to save the file. Now you have added the compiler path. You will need to close the current working window and re-open a new one for the path to be loaded correctly.

**To compile:** Once your paths are setup, all you will need to do is go to your grbl directory and type _make_. (Type _make clean_ to clear all old compilation files.) This should call _avr-gcc_, begin compiling grbl, and create a brand new firmware file called _grbl.hex_ that may then be flashed to your Arduino.


 
# For Windows:   
_To be done_


# Other references:

* **[DANK](http://dank.bengler.no/-/page/show/5471_gettinggrbl)** _(Last updated 2/2011)_