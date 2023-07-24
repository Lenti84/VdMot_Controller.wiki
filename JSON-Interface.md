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

* **Set tValue** - 
   * **URL :**
   http://ip/setvalve
   Request Method: POST

   * **Payload :**
   "valve": "valvenr","ctrlValue": "value"

   * **Example :**
   {
     "valve": "1",
     "ctrlValue": "21.2"
   }

* **Set tTarget** - 
   * **URL :**
   http://ip/setvalve
   Request Method: POST

   * **Payload :**
   "valve": "valvenr","ctrlTarget": "value"

   * **Example :**
   {
     "valve": "1",
     "ctrlTarget": "22"
   }

   Any post requests can be combined
   * **Example :**
   {
     "valve": "1",
     "ctrlValue": "21.2",
     "ctrlTarget": "22"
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