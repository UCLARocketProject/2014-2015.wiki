## Getting Started

The Adafruit 10dof sensor card has 3 axis accelerometer, gyroscope, and magnetometer, and a barometer. Adafruit supplies most of the drivers for the code and the code here runs on the *Uno* and the *Duemilanove*.

## Custom Modifications

Adafruit libraries are compatible with the accelerometer/magnetometer chip (LSM303) but they do not allow for us to set the speed of our sensor and it is, by default, set to 10Hz. We have [edited the library](https://github.com/UCLARocketProject/2014-2015/tree/master/libraries/URP_LSM303) to allow for register editing so we can increase the speed. You need to use our library if you want to read faster than 10Hz. You can look at the [LSM303 datasheet](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/datasheet/DM00027543.pdf) for more information on the registers.

The changes we have made are mostly to allow us to edit the register values so we can overclock them. Adafruit gives us these chips set to read at 10hz and we boost it to much higher. For both the Magnetometer and Accelerometer we are writing to registers to change those settings.


## Libraries

[Adafruit Unified Sensor Driver](https://github.com/adafruit/Adafruit_Sensor)

[Adafruit Triple Axis Gyro](https://github.com/adafruit/Adafruit_L3GD20_U)

[Adafruit Barometer](https://github.com/adafruit/Adafruit_BMP085_Unified)

[Adafruit 10DOF Library](https://github.com/adafruit/Adafruit_10DOF)

(URP Custom Accel/Mag Library)[https://github.com/UCLARocketProject/2014-2015/tree/master/libraries/URP_LSM303]

## Wiring

This chip is communicating to the Arduino using the I2C protocol.

* Connect the SCL pin on the sensor card to the SCL pin on the Arduino. This is A5 for the *Uno* and *Due*.

* Connect the SDA pin on the sensor card to the SDA pin on the Arduino. This is A4 for the *Uno* and the *Due*.

* Connect the GND pin to the GND on the Arduino.

* Connect the VIN on the card to the 5V on the Arduino.

## Testing and Verifications

### Accelerometer
Tested accelerometer in order to determine the conversion factor between the units that raw data comes as to m/s^2. The test consisted of keeping the accelerometer as still as possible while in the upright position. This allows the accelerometer to measure the acceleration only in the z-direction. This gives us a non-zero value for our acceleration in the z-direction. This also gives us a "zero" value for the x- and y-directions of acceleration. This test needs to be repeated in different orientations and with a time stamp in order to properly integrate the data to get velocity, and position. 

## External Resources 

[Accel/Magnetometer Datasheet](http://www.adafruit.com/datasheets/LSM303DLHC.PDF) Use this for resetting the registers to increase sampling rate.

[Adafruit Product Sheet](http://www.adafruit.com/product/1604)

[Adafruit Software Documentation](https://learn.adafruit.com/adafruit-10-dof-imu-breakout-lsm303-l3gd20-bmp180/software)