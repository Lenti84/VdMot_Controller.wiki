![image](https://github.com/Lenti84/VdMot_Controller/assets/70272783/94619131-85d6-49ae-b7d3-402196ef6829)


## Mqtt structure 
   * Station name : VdMotTest
   * common topics : (Station name).common
      * (Station name).common.heatControl  
      * (Station name).common.message      
      * (Station name).common.parkPosition 
      * (Station name).common.state        
   * (Station name).valves
      * (Station name).valves.wohn
         * (Station name).valves.wohn.control
            * (Station name).valves.wohn.control.active  
            * (Station name).valves.wohn.window.state
            * (Station name).valves.wohn.window.target
         * (Station name).valves.wohn.actual
         * (Station name).valves.wohn.meancur
         * (Station name).valves.wohn.state
         * (Station name).valves.wohn.tTarget
         * (Station name).valves.wohn.tValue
         * (Station name).valves.wohn.target

## Description
  | Topic                                    | Read/Write |   Values
  |:-----------------------------------------|:-----------|:-----------
  | Station name                             | R          | Name of the station defined in configuration
  | (Station name).common.heatControl        | R/W        | 0 = manual , 1 = on/heating, 2 = on/cooling, 3 = off/parkposition
  | (Station name).common.message            | R          | Messages : <br>"UNKNOWN",    //!< Reset reason can not be determined<br>"POWERON",    //!< Reset due to power-on event<br>"EXT",        //!< Reset by external pin (not applicable for ESP32)<br>"SW",         //!< Software reset via esp_restart<br>"PANIC",      //!< Software reset due to exception/panic<br>"INT_WDT",    //!< Reset (software or hardware) due to interrupt watchdog<br>"TASK_WDT",   //!< Reset due to task watchdog<br>"WDT",        //!< Reset due to other watchdogs<br>"DEEPSLEEP",  //!< Reset after exiting deep sleep mode<br>"BROWNOUT",   //!< Brownout reset (software or hardware)<br>"SDIO"       //!< Reset over SDIO
  | (Station name).common.parkPosition       | R/W        |park position (%) if heatControl is off
  | (Station name).common.state              | R          |
  | (Station name).valves.wohn.control.active| R/W        |0 = no automatic control by pi-controller, 1 = automatic control. This is only temporary, after reboot it is set to 1 automatically.  
  | (Station name).valves.wohn.window.state  | W          | 0 = window is closed, 1 = window is open
  | (Station name).valves.wohn.window.target | W          |  position (%) when window is open.
  | (Station name).valves.wohn.actual        | R          | 
  | (Station name).valves.wohn.meancur       | R          | 
  | (Station name).valves.wohn.state         | R          | 
  | (Station name).valves.wohn.tTarget       | R/W | 
  | (Station name).valves.wohn.tValue        | R/W | 
  | (Station name).valves.wohn.target        | R/W | position (%)



