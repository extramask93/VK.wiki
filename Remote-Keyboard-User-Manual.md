# Remote Keyboard User Manual:

## First use:
Board is shipped with it internet settings preconfigured. Therefore it should be connected to an PC through standard Ethernet cable and reconfigured through desktop application. To restore factory settings user should push and hold blue button until resetting message appears. Additionally for the device to support DHCP protocol, the firmware should be recompilled with dhcp binary file, available at:
## Power :
Board requires separate usb power supply through usb marked as ‘USB ST-Link’.
To save power, screen is automatically turned off after 30 seconds of inactivity. In order to turn it back on click blue button.
## Connectivity:
Facilities of mouse and keyboard are supplied throught ‘USB_FS’ connector. It should be connected to client computer.
## Known issues:
* After improper closing of an connection board keeps being in connected state. This requires manual restart of the device.  
* During connection, to save clock cycles timers keeping track of shutting down/turning on display are disabled. That results in display not being turned on or off.
## Build instructions:
Recommended build solution is to just clone the project from [https://github.com/extramask93/VK_STM](https://github.com/extramask93/VK_STM) and import it to the _System Worbench for STM32_ IDE. Which could be obtained from:[Openstm32.org](http://www.openstm32.org/Downloading+the+System+Workbench+for+STM32+installer)
