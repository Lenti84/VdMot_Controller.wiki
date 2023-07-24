* **Valves** - 
* **Set valves** - 
   * **URL :**
   http://ip/setvalve
   Request Method: POST

   * **Payload :**
   "valve": "valvenr","value": "value"

   * **Example :**
   {
     "valve": "1",
     "value": "21"
   }

* **Get valves** - 
  * **URL :**
   http://ip/valves
   Request Method: GET
  * **Response :**
  {
    "valves": [
        {
            "idx": 1,
            "name": "Wohn",
            "state": 1,
            "pos": 2,
            "meanCur": 19,
            "targetPos": 2,
            "tTarget": 21.0,
            "tValue": 18.0
        }
    ]
  }