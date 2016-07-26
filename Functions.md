### Particle Call
Call a function to perform an action.  Using this method, a more complex design can be implemented, where a digital pin set to “HIGH”, on device “WVM” can control a relay.


     $particle call WVM digitalWrite
     "D7,HIGH"
     1

### Particle Get
Retrieves value for a variable.  Each digital pin can correspond to a variable.   Using this method, several voltages can be monitored remotely, from one device.  Here, the function “circuit_Breaker_1” is used determine the input to the corresponding pin on device “WVM”. A value of “1” is returned to signal a positive input.

    $particle get WVM circuit_breaker_1 
    1

### Particle Monitor
Pulls the value of a variable at a set interval, also can display a timestamp.  This is a simple response from the device.  A terminal on a pc will output a 0/1 in real time.  The same implementation as the previous function is used, except rather than using “get” for a current status, “monitor” is used to repeatedly “get” at desired time interval.

    $particle monitor WVM circuit_breaker_1 5000 
    1                                                                
    1                                                                
    1