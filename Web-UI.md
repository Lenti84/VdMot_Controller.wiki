# Pages
## Home
## Status
## Network
## Config
Configuration page of VdMot Controller  
Here you can configure network settings, the control protocol, valve names and their temperature linkage, motor relevant parameters, calibration options and more.  
Also you can restart the system and clear flash memory.
![grafik](https://user-images.githubusercontent.com/72278363/222562797-278a17bc-e557-4c53-8381-33de5f29433f.png)
### Network
### Protocol
### Valves
* **No** - Number of valve as it written on the PCB.
* **Name** - Here you can give the valve a speaking name.
* **Active** - 
* **TIdx1** - Choose the number of the 1-wire temperature sensor which should be linked to the valve as first linked sensor.
* **TIdx2** - Choose the number of the 1-wire temperature sensor which should be linked to the valve as second linked sensor.
### Motor
* **Next Calibration**
  * **Movements** - After choosen movements, a valve is newly calibrated by the controller. Every valve has it's own counter.
  * **h** -    After choosen hours, all valves are newly calibrated by the controller.
  * **Days** -    Choose the days, when all valves should be newly calibrated by the controller. Calibration happens at midnight.
* **Characteristic**
  * **Low** - Detection threshold for end stop when closing. Calculates as follows: Low Value x Mean Current of valve = Threshold. E.g.: 2,0 * 21 mA = 42 mA threshold for detecting the endpoint when closing.
  * **High** - Detection threshold for end stop when opening. Calculates as above value.
  * **Start %** - Set point of valves after startup of controller and initial calibration of the valves, even without external control signals.
### Temperature sensor
### Files
### System
## Control
## Update
## About