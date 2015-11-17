[**bCNC**](https://github.com/vlachoudis/bCNC) is the graphical interface that will control the CNC machine. It is fully **open-source** and maintained by **Vasilis Vlachoudis** at CERN, and has plenty of contributors. If you use Cyclone PCB Factory, [**make sure GRBL is installed first**](https://github.com/carlosgs/grblForCyclone#how-to-flash-the-grbl-firmware) (**Marlin firmware does not work with bCNC**).  

In first place, [**download and install bCNC**](https://github.com/vlachoudis/bCNC/wiki/OS).  

Start bCNC and go to **Tools->Machine**. Update the values with the **parameters for Cyclone**:
![](https://github.com/carlosgs/grblForCyclone/blob/pictures/bCNC/bCNC_initial.png)  
![](https://github.com/carlosgs/grblForCyclone/blob/pictures/bCNC/bCNC_settings_Machine.png)  
**Note:** You can safely remove the header/footer gcodes.  

* * Remember to restart bCNC so the new parameters take effect * *
--

Now you can proceed to the [Hello world tutorial](https://github.com/carlosgs/grblForCyclone/wiki/2%29-Hello-World!-Mill-a-bowl-with-bCNC).

License & disclaimer  
--
License: **Attribution - Share Alike - Creative Commons (<http://creativecommons.org/licenses/by-sa/4.0/>)** ([list of contributors](https://github.com/carlosgs/grblForCyclone/wiki))  
Disclaimer: This hardware/software is provided "as is", and you use the hardware/software at your own risk. Under no circumstances shall any author be liable for direct, indirect, special, incidental, or consequential damages resulting from the use, misuse, or inability to use this hardware/software, even if the authors have been advised of the possibility of such damages.  
