----
The objectives of this project are best defined by dividing the project into 3 individual systems.
----
![](https://wvm2016.files.wordpress.com/2016/06/20160603_214436.png?w=444&h=88)
## System A: Voltage Detector
Detect A.C. voltage inside of an insulated conductor using a non-contact method. The target for detection is only A.C. voltage, and therefore, detection is independent of current. The significance of independence from current is that open circuits or no load conditions will not affect the outcome. Currently existing devices will be modified and used for the means of this project .

**Keys to success:**
* Accuracy of detection.
* Provide a stable digital input for system B

![Detection Circuit](https://github.com/dg297/ncvm/blob/master/wvmCircuit.jpg)

## System B: Microcontroller
System B includes all aspects of receiving a digital signal from system A, and sending data to system C.

**Keys to success:**
* Reliable method for WI-FI communication
* Stability
* Provide correct status of pin for System C

## System C: End-User
The final system is the end-users access to information.  This will be implemented through either a database, or node implementation.

**Keys to success:**
* Accuracy of reported data
* Ability to verify device operational status