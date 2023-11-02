![image](https://github.com/Lenti84/VdMot_Controller/assets/70272783/94619131-85d6-49ae-b7d3-402196ef6829)


## Mqtt structure : 
   * Station name : VdMotTest
   * common topics : VdMotTest.common
      * VdMotTest.common.heatControl  
      * VdMotTest.common.message      
      * VdMotTest.common.parkPosition 
      * VdMotTest.common.state        
   * VdMotTest.valves
      * VdMotTest.valves.wohn
         * VdMotTest.valves.wohn.control
            * VdMotTest.valves.wohn.control.active  
            * VdMotTest.valves.wohn.window.state
            * VdMotTest.valves.wohn.window.target
         * VdMotTest.valves.wohn.actual
         * VdMotTest.valves.wohn.meancur
         * VdMotTest.valves.wohn.state
         * VdMotTest.valves.wohn.tTarget
         * VdMotTest.valves.wohn.tValue
         * VdMotTest.valves.wohn.target

## Description
  * Station name (read) : Name of the station defined in configuration
  * VdMotTest.common.heatControl (read/write): 0 = manual , 1 = on/heating, 2 = on/cooling, 3 = off/parkposition
  * VdMotTest.common.message
  * VdMotTest.common.parkPosition : park position (%) if heatControl is off
  * VdMotTest.common.state
  * VdMotTest.valves.wohn.control.active : 0 = no automatic control by pi-controller, 1 = automatic control. This is only temporary, after reboot it is set to 1 automatically.  
  * VdMotTest.valves.wohn.window.state : 0 = window is closed, 1 = window is open
  * VdMotTest.valves.wohn.window.target : position (%) when window is open.
  * VdMotTest.valves.wohn.actual
  * VdMotTest.valves.wohn.meancur
  * VdMotTest.valves.wohn.state
  * VdMotTest.valves.wohn.tTarget
  * VdMotTest.valves.wohn.tValue
  * VdMotTest.valves.wohn.target : position (%)
