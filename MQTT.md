
![image](https://github.com/Lenti84/VdMot_Controller/assets/70272783/183ad89c-6511-4832-a7a7-1f7fe2297325)


## Mqtt structure 
   * Station name : VdMotTest
   * common topics : (Station name).common
      * (Station name).common.heatControl  
      * (Station name).common.message      
      * (Station name).common.parkPosition 
      * (Station name).common.state 
      * (Station name).common.uptime        
   * (Station name).valves
      * (Station name).valves.(room)
         * (Station name).valves.(room).control
            * (Station name).valves.(room).control.mode 
            * (Station name).valves.(room).control.link
         * (Station name).valves.(room).window
            * (Station name).valves.(room).window.state
            * (Station name).valves.(room).window.target
         * (Station name).valves.(room).actual
         * (Station name).valves.(room).calibration
         * (Station name).valves.(room).meancur
         * (Station name).valves.(room).state
         * (Station name).valves.(room).tTarget
         * (Station name).valves.(room).tValue
         * (Station name).valves.(room).target

## Description
Read means the controller publishes the topic<br>
Write means the server sends the topic to the controller

**Note**: iobroker appends '/set' to the topics if separate topic names for read and write are configured. These topics will be also accepted automatically.

  | Topic                                      | Read/Write |   Values
  |:-------------------------------------------|:-----------|:-----------
  | Station name                               | R          | Name of the station defined in configuration
  | (Station name).common.heatControl          | R/W (1)    | 0 or "manual" = manual<br>1 or "heat" = on/heating<br>2 or "cool" = on/cooling<br>3 or "off" = off/parkposition
  | (Station name).common.setHeatControl       | W (2)      | 0 or "manual" = manual<br>1 or "heat" = on/heating<br>2 or "cool" = on/cooling<br>3 or "off" = off/parkposition
| (Station name).common.message                | R          | Messages : <br>"UNKNOWN",    //!< Reset reason can not be determined<br>"POWERON",    //!< Reset due to power-on event<br>"EXT",        //!< Reset by external pin (not applicable for ESP32)<br>"SW",         //!< Software reset via esp_restart<br>"PANIC",      //!< Software reset due to exception/panic<br>"INT_WDT",    //!< Reset (software or hardware) due to interrupt watchdog<br>"TASK_WDT",   //!< Reset due to task watchdog<br>"WDT",        //!< Reset due to other watchdogs<br>"DEEPSLEEP",  //!< Reset after exiting deep sleep mode<br>"BROWNOUT",   //!< Brownout reset (software or hardware)<br>"SDIO"       //!< Reset over SDIO
  | (Station name).common.parkPosition         | R/W (1)    | park position (%) if heatControl is off
  | (Station name).common.setParkPosition      | W (2)      | park position (%) if heatControl is off
  | (Station name).common.state                | R          | 0 = System OK<br>1 = System Info<br>2 = System Error 
  | (Station name).common.uptime               | R          | up time if activated in configuration
  | (Station name).valves.(room).control.mode  | W          | 0 or "off" = no automatic control by pi-controller, the valve is set to 0<br>1 or "auto"= automatic control.
  | (Station name).valves.(room).control.link  | R          | if linked valves defined in control configuration this topic shows the name of the master valve, otherwise the topic is not visible
  | (Station name).valves.(room).window.state  | W          | 0 or "close"= window is closed<br>1 or "open"= window is open
  | (Station name).valves.(room).window.target | W          | valve position (%) when window is open.
  | (Station name).valves.(room).actual        | R          | actual valve position
  | (Station name).valves.(room).calibration   | R          | calibration date/time of the valve
  | (Station name).valves.(room).meancur       | R          | valve mean current
  | (Station name).valves.(room).state         | R          | 1 = idle<br>2 = opens<br>3 = closes<br>4 = blocked<br>5 = unknown<br>6 = no valve<br>7 = full open<br>8 = connected
  | (Station name).valves.(room).tTarget       | W          | room target temperature 
  | (Station name).valves.(room).tValue        | W          | room actual temperature
  | (Station name).valves.(room).target        | R/W (1)    | position (%) of the valve


(1) if config/protocol/publish seperate topics is activated then the topic is only readable<br>
(2) only available if config/protocol/publish seperate topics is activated