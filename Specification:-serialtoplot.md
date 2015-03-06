## Purpose

`serialtoplot` is a multithreaded module designed to read telemetry data from the USB serial port, 
as relayed by an Arduino linked to the receiving radio. Multithreading is accomplished with 
the [threading](https://docs.python.org/2/library/threading.html#module-threading) and 
[thread](https://docs.python.org/2/library/thread.html#module-thread) modules provided natively by Python.

Abbreviations used: 

- RxRadio: The on-ground, receiving radio
- RxArduino: The Arduino paired with—and receiving data from—the RxRadio

To read from serial, we use the [PySerial library](http://pyserial.sourceforge.net/). 
The RxArduino will perform no data processing or formatting and serves solely as a relay between 
the RxRadio and the computer. Instead, all data-handling for final plotting is
performed by the computer, as part of this `serialtoplot` module. The end result 
is greatly enhanced throughput for the Telemetry data chain. One need only 
compare the GFLOPS for an average laptop and an Arduino Uno to see why. 


## API

### `serialtoplot` Class

```python
   class serialtoplot(object):
```

A `serialtoplot` object continuously reads data from the USB serial port
into a data buffer. We double-buffer, with a second buffer used
for the next set of data while we process the first. 

[Threading synchronization TBD]

A timeline view, with time increasing left-to-right: 

```
read:       ---   ---   ---

format:           ---   ---
```

Notice there is an startup lag as we fill the first buffer. 


#### Methods

#### __init__()

```python
__init__(self, serialport, timeout)
```

Returns a new instance of a `serialtoplot` object. 

Arguments (all required): 

- `serialport`: The serial port name. Example: '/dev/tty.USB-Modem'
- `timeout`:    The timeout limit, in seconds. Example: '5'


#### beginSerialRead()

```python
beginSerialRead(self)
```

**Raises**: *SerialException* if device not found (e.g., disconnected)

Begin reading from the serial port.
`getAccel()` and `getOrientation()` will now
succeed if the radio is connected. 

#### endSerialRead()

```python
endSerialRead(self)
```

End reading from the serial port. 
`getAccel()` and `getOrientation()` will now
fail *even if* the radio is connected. 


##### getAccel()

```python
getAccel(self)
```

Returns a list of size 3 that contains acceleration 
in the x, y, and z directions, in that order. 

Returns `None` upon failure. 

Example return value: [accelX, accelY, accelZ]

##### getOrientation()

```python
getOrientation(self)
```

Returns a list of size 3 that contains the sensor orientation,
as translated to pitch, roll, and heading, in that order.

Returns `None` upon failure.  

Example return value: [roll, pitch, heading]