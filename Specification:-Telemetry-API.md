Our payload acts as real-time beacon and flight recorder. To implement this,
we need to implement a robust API at every step. 

## Data Flow Sequence (Flight)

### Overview

```
 10DOF
   |  Raw sensor data
   V
Arduino 
   |  Array of telemetry bytes: [accel.x, accel.y, accel.z, pitch, roll, heading]
   |  Planned: GPS, barometric data
   |  If time: Detection of attempted parachute deployment
   V 
 Onboard Radio 
   |  Transmitter on rocket sends telemetry bytes to receiving end on ground
   V 
On-ground Radio
   |  Telemetry data received
   V
Serial USB
   |  Receiving end sends data over serial USB to laptop
   V  
Laptop
   |
   V
serialtoplot
   |  Python module formats raw data for input to telemetryplot module
   V
telemetryplot
   |
   V
Final plots of data
```

### Arduino-to-Radio



### Radio-to-Radio



### Radio-to-Laptop

[serialtoplot](https://github.com/UCLARocketProject/2014-2015/wiki/Specification:-serialtoplot) Continuously reads data from the USB Serial port and stores it in a buffer.

### Final Plotting (on laptop) 

Arduino prints data stream to serial, which is received
by the laptop, and then the 

## Data Flow Sequence (Testing)

### Overview

### Arduino-to-Radio



### Radio-to-Radio



### Radio-to-Laptop

[serialtoplot](https://github.com/UCLARocketProject/2014-2015/wiki/Specification:-serialtoplot) Continuously reads data from the USB Serial port and stores it in a buffer.



## Robustness

All components of the toolchain shall be as orthogonal as possible. 
If one sensor fails, then the software will timeout and go to other sensors, 
rather than hang, waiting on one. The data transmitted back to ground 
for the defunct sensor will be an error code. This will be tested by steadily
disconnecting every sensor but GPS in all possible orders. 


