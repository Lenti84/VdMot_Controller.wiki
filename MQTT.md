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
Read means the controller publishes the topic<br>
Write means the server sends the topic to the controller

  | Topic                                    | Read/Write |   Values
  |:-----------------------------------------|:-----------|:-----------
  | Station name                             | R          | Name of the station defined in configuration
  | (Station name).common.heatControl        | R/W        | 0 = manual<br>1 = on/heating<br>2 = on/cooling<br>3 = off/parkposition
  | (Station name).common.message            | R          | Messages : <br>"UNKNOWN",    //!< Reset reason can not be determined<br>"POWERON",    //!< Reset due to power-on event<br>"EXT",        //!< Reset by external pin (not applicable for ESP32)<br>"SW",         //!< Software reset via esp_restart<br>"PANIC",      //!< Software reset due to exception/panic<br>"INT_WDT",    //!< Reset (software or hardware) due to interrupt watchdog<br>"TASK_WDT",   //!< Reset due to task watchdog<br>"WDT",        //!< Reset due to other watchdogs<br>"DEEPSLEEP",  //!< Reset after exiting deep sleep mode<br>"BROWNOUT",   //!< Brownout reset (software or hardware)<br>"SDIO"       //!< Reset over SDIO
  | (Station name).common.parkPosition       | R/W        | park position (%) if heatControl is off
  | (Station name).common.state              | R          | 0 = System OK<br>1 = System Info<br>2 = System Error 
  | (Station name).valves.wohn.control.active| W          | 0 = no automatic control by pi-controller<br>1 = automatic control. This is only temporary, after reboot it is set to 1 automatically.  
  | (Station name).valves.wohn.window.state  | W          | 0 = window is closed<br>1 = window is open
  | (Station name).valves.wohn.window.target | W          | valve position (%) when window is open.
  | (Station name).valves.wohn.actual        | R          | actual valve position
  | (Station name).valves.wohn.meancur       | R          | valve mean current
  | (Station name).valves.wohn.state         | R          | 1 = idle<br>2 = opens<br>3 = closes<br>4 = blocked<br>5 = unknown<br>6 = no valve<br>7 = full open<br>8 = connected
  | (Station name).valves.wohn.tTarget       | W          | room target temperature 
  | (Station name).valves.wohn.tValue        | W          | room actual temperature
  | (Station name).valves.wohn.target        | R/W (1)    | position (%) of the valve


(1) if config/protocol/publish target is not activated then the topic is only readable
