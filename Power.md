Typical current consumption is 80mA with a 5V input. Deep sleep quiescent current is 160uA.  Two options for supplying power need to be evaluated.

**1. Via the on-board USB Micro B connector**

* **Pro** – Reliable and easy to implement
* **Con** – Need for AC outlet


**2. Directly via the VIN pin**

* **Pro** – Can be implemented though battery power
* **Con** – requires additional design.  If power is supplied directly to the VIN pin, the voltage needs to be regulated between 3.6VDC and 5.5VDC.