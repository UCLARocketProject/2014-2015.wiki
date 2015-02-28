## Purpose

This module is designed to read data from the USB serial port. The data over the USB serial port is given to us using a USB module that is receiving data from the radio in real time.

## Spec

serialtousb is continuously reading data from the usb serial driver and loading it into a buffer.

***Function List***

**list serialtousb.getAccel()**

returns a list of size 3 that contains acceleration in the x, y, and z directions. Example: [accelX, accelY, accelZ]

**list serialtousb.getAngle()**

returns a list of size 3 that contains the angle of the sensor. Example: [roll, pitch, heading]