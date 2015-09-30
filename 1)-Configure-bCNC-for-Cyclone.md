[**bCNC**](https://github.com/vlachoudis/bCNC) is the graphical interface that will control the CNC machine. If you use Cyclone PCB Factory, [**make sure GRBL is installed first**](https://github.com/carlosgs/grblForCyclone#how-to-flash-the-grbl-firmware) (**Marlin firmware does not work with bCNC**).  

In first place, [**download and install bCNC**](https://github.com/vlachoudis/bCNC/wiki/OS).  

Start bCNC and go to **Tools->Machine**. Update the values with the **parameters for Cyclone**:
![](https://raw.githubusercontent.com/carlosgs/grblForCyclone/pictures/bCNC/bCNC_initial.png)  
![](https://raw.githubusercontent.com/carlosgs/grblForCyclone/pictures/bCNC/bCNC_settings_Machine.png)  
**Note:** You can safely remove the header/footer gcodes.  

* * Remember to restart bCNC so the new parameters take effect * *
--

Now you can procceed to the [Hello world tutorial](https://github.com/carlosgs/grblForCyclone/wiki/2%29-Hello-World!-Mill-a-bowl-with-bCNC).
