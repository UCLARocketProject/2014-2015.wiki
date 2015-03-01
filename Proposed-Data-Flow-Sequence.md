Our payload acts as real-time beacon and flight recorder. To implement this, we need to 
build a robust, fault-tolerant system at every step. 

## Toolchain 

```
Arduino 
   |  Array of telemetry bytes: [accel.x, accel.y, accel.z, pitch, roll, heading]
   |  Planned: GPS, barometric data
   |  If time: Detection of attempted parachute deployment
   V 
 Radio 
   |  Transmitter on rocket sends telemetry bytes to receiving end on ground
   V 
  USB
   |  Receiving end sends data over USB to laptop
   V  
Final plots of data
```

## Modules

[serialtoplot](https://github.com/UCLARocketProject/2014-2015/wiki/Specification:-serialtoplot) Continuously reads data from the USB Serial port and stores it in a buffer.

## Robustness

All components of the toolchain shall be as orthogonal as possible. 
If one sensor fails, then the software will timeout and go to other sensors, 
rather than hang, waiting on one. The data transmitted back to ground 
for the defunct sensor will be an error code. This will be tested by steadily
disconnecting every sensor but GPS in all possible orders. 


