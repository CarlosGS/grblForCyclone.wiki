_This wiki is intended to provide various instructions on how to use Grbl. Please feel free to contribute more up-to-date._

## Supported G-Code Commands  

## How to Stream G-Code Programs to Grbl
 
### Cross Platform:

#### Python Streaming Scripts:  
Included with the source code and officially supported by Grbl, two streaming scripts are supplied to illustrate simple and more complex streaming methods that work well across all computer platforms. These are located in the 'script' folder on the main repo. The streaming scripts are written in Python and require the [pySerial](http://pyserial.sourceforge.net) module installed.

* Install the [pySerial](http://pyserial.sourceforge.net) module.
* Download [simple_stream.py](https://github.com/grbl/grbl/blob/master/script/simple_stream.py) Python script.
* Open the script in a plain text editor and change the following line to reflect your system:  

`s = serial.Serial('/dev/tty.usbmodem1811',9600)`  

* In place of **tty.usbmodem1811** you should put the name of your Arduino device, on a Linux system this is **ttyACM0**
* The script looks for and reads gcode from a file named **grbl.gcode**, you should create this file and put the gcode you want to execute in it.
* Open a terminal window where your Python script is and execute the Python script with the following command:  

`./simple_stream.py`  

* You should now see the gcode being streamed to grbl along with 'ok' messages and your machine should begin moving  


#### grblUI
A simple graphical user interface: https://github.com/jgeisler0303/grblUI. Programmed in Java, using rxtx for serial communication. Should theoretically run on Linux, Mac and Windows alike. Apparently some problems on Mac. Any feedback, tips and tricks appreciated (Issues or Wiki in grblUI). Check out the ready to use jar in the Downloads.

#### grblgui
A graphical G-Code Streamer: https://github.com/cody82/grblgui. Programmed in Java, using rxtx for serial communication and OpenGL 2.0 for rendering.

Notable features:
* It displays the job duration and remaining time to complete in minutes.
* It displays current speed.
* You can toggle feed hold and enter G-Code commands.
* It displays the buffer status graphically on the toolpath!

In development:
* Simulate the milling process and display the resulting model.

### For Linux:  
_Last updated: 2012-01-31 by Atrixium. (Tested on Linux Mint 9 (Ubuntu 10.04))_  

### For Mac:  
_Last updated: To be done._  

### For Windows:  

CNCinfusion - currently under development in C#   https://github.com/nm156/CNCInfusion

Gcode Sender https://github.com/downloads/OttoHermansson/GcodeSender/gcodesender.exe

http://www.contraptor.org/forum/t-287260/gcode-sender-program


_Last updated: Mar 4 2012 by patgadget_  