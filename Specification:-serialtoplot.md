## Purpose

This module is designed to read data from the USB serial port. The data over the USB serial port is given to us using the RxArduino.

The Serial reading is going to be using the [pyserial library](http://pyserial.sourceforge.net/). The RxArduino will do no formatting and solely serves as a connector between the RxRadio and the computer. To increase bandwidth of the toolchain we will be doing post processing and data formatting in the *serialtoplot* script.

The pyserial library is not compatible with Python 3+ and we will be using 2.7


## Spec

serialtousb is continuously reading data from the usb serial driver and loading it into a buffer.

**list serialtousb.getAccel()**

returns a list of size 3 that contains acceleration in the x, y, and z directions. Example: [accelX, accelY, accelZ]

**list serialtousb.getAngle()**

returns a list of size 3 that contains the angle of the sensor. Example: [roll, pitch, heading]