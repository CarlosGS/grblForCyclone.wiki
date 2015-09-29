[**bCNC**](https://github.com/vlachoudis/bCNC) is the graphical interface that will control the CNC machine. If you use Cyclone PCB Factory, make sure GRBL is installed (Marlin firmware will not work with bCNC).  

In first place, [**download and install bCNC**](https://github.com/vlachoudis/bCNC/wiki/OS).  

Start bCNC and go to **Tools->Machine**. Update the values with the **parameters for Cyclone**:
![](https://raw.githubusercontent.com/carlosgs/grblForCyclone/pictures/bCNC/bCNC_initial.png)
![](https://raw.githubusercontent.com/carlosgs/grblForCyclone/pictures/bCNC/bCNC_settings_Machine.png)
**Note:** You can safely remove the header/footer gcodes. **Restart bCNC so the new parameters take effect**

Definition of an end-mill tool
--
In this case, we use the ball-end tool shown in the picture (you can use any similar endmill).
![](https://raw.githubusercontent.com/carlosgs/grblForCyclone/pictures/EndMills/2x10mm_ball.jpg)
![](https://raw.githubusercontent.com/carlosgs/grblForCyclone/pictures/bCNC/bCNC_settings_EndMill.png)
**Restart bCNC so the new parameters take effect**

Definition of a custom material
--
These values will be good enough for most soft materials (wax, wood).
![](https://raw.githubusercontent.com/carlosgs/grblForCyclone/pictures/bCNC/bCNC_settings_Material.png)
![](https://raw.githubusercontent.com/carlosgs/grblForCyclone/pictures/bCNC/bCNC_settings_Stock.png)
**Note:** Be careful when using pre-defined materials as they often have velocities that are too high for a DIY CNC machine. **Restart bCNC so the new parameters take effect**

Hello world! Milling a bowl
--
Connect the machine to any USB port, and start bCNC.  
![](https://raw.githubusercontent.com/carlosgs/grblForCyclone/pictures/bCNC/HelloWorld/bCNC_1_initial.png)

Change to 3D view (optional):
![](https://raw.githubusercontent.com/carlosgs/grblForCyclone/pictures/bCNC/HelloWorld/bCNC_2_connected.png)

Generate the bowl from Tools->Bowl->Execute:
![](https://raw.githubusercontent.com/carlosgs/grblForCyclone/pictures/bCNC/HelloWorld/bCNC_3_bowlGeneration.png)


