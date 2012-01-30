_This wiki is intended to provide various instructions on how to connect to grbl in various ways. Please feel free to contribute more up-to-date or alternative methods._

# Method One: EasyDriver V4.4
_Last Updated: 2012-01-29 by Atrixium._

This is a fairly straightforward interface for a 3 axis machine.  

The 'step signal ground' for each EasyDriver is connected together and tied to the GND pin of the Arduino. Do not confuse this with the motor ground or any other ground connection on the EasyDriver!  
The 'Step' pin for the X,Y and Z axes is attached to digital pins 2, 3 and 4 respectively.  
The 'Dir' pin for the X,Y and Z axes is attached to digital pins 5, 6 and 7 respectively.  

## Resources  

![GRBL EasyDriver](http://dl.dropbox.com/u/54312401/grbl/GRBL%20EasyDriver_small.png)  
[Big Version](http://dl.dropbox.com/u/54312401/grbl/GRBL%20EasyDriver_big.png)  
[Fritzing File](http://dl.dropbox.com/u/54312401/grbl/GRBL%20EasyDriver.fz)  
[EasyDriver Website](http://www.schmalzhaus.com/EasyDriver/)  

# Method Two: grblshield
_Last Updated: 2012-01-29 by aldenhart._  

[grblshield](http://www.synthetos.com/wiki/index.php?title=Projects:grblShield) - plugs on to arduino for 3 axes of motor control - up to 2.5 amps per winding
![grblshield v2](http://dl.dropbox.com/u/45988398/6251974637_3aea9c2e08_z.jpg)
 

# Other Resources:
* **[DANK](http://dank.bengler.no/-/page/show/5473_connectinggrbl)** Last updated 2/2011.
* **[GRBL Pinout](http://github.com/grbl/grbl/wiki/GRBL-Pinout)**