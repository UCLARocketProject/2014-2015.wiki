## Purpose

Our payload acts as a real-time geolocation beacon and telemetry flight recorder.
To gather, transmit, receive, process, and present that data, a full system must 
be built. Our telemetry system is specified below. 

## Data Flow Sequence (Flight)

### Overview

```
 10DOF
   |  Raw sensor data
   V
Onboard Arduino (TxArduino)
   |  Array of telemetry bytes: [accel.x, accel.y, accel.z, pitch, roll, heading]
   |  Planned: GPS, barometric data
   |  If time: Detection of attempted parachute deployment
   V 
Onboard Radio (TxRadio)
   |  Transmitter on rocket sends telemetry bytes to receiving end on ground
   V 
On-ground Radio (RxRadio)
   |  Telemetry data received
   V
On-ground Arduino (RxArduino)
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

### 10DOF-to-TxArduino

[Already written. See previous sketches. ]

### TxArduino-to-TxRadio

[See RadioHead library]


### TxRadio-to-RxRadio

[See RadioHead library]

### RxRadio-to-Laptop

[serialtoplot](https://github.com/UCLARocketProject/2014-2015/wiki/Specification:-serialtoplot) 
continuously reads data from the USB Serial port and formats it before sending it
on to [telemetryplot](https://github.com/UCLARocketProject/2014-2015/wiki/Specification:-telemetryplot). 

### Final Data Plotting (on laptop) 

[telemetryplot](https://github.com/UCLARocketProject/2014-2015/wiki/Specification:-telemetryplot)
produces our desired graphs and spreadsheets. 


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

