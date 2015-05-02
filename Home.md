Welcome to the 2014-2015 wiki for UCLA Rocket Project!
This wiki stores all documentation specific to this year. 
If you're interested in our general library of documentation 
for hardware and software used year-to-year, see the (aptly named) 
[Documentation wiki](https://github.com/UCLARocketProject/Documentation/wiki). 

## Schedule for 3rd Quarter, 2015

[Gantt Chart](https://docs.google.com/spreadsheets/d/1Qpeaw_jZDi8_V-MtAAlIm5qt-CUSi8ZhqJV6J8tZVWY/edit?usp=sharing)

## Telemetry Data Chain

Telemetry data (including GPS) has a long and eventful life.
It's sensed by our 
[10DOF sensor package](https://github.com/UCLARocketProject/2014-2015/wiki/Adafruit-10DOF-Sensor-Documentation), passed to our Arduino, 
and handed off to an onboard flight radio for transmission back to the ground. 
The ground-based receiver in turns gives the data to an Arduino, which 
[passes it off](https://github.com/UCLARocketProject/2014-2015/wiki/Specification:-serialtoplot) 
to a computer, which 
[generates a plot](https://github.com/UCLARocketProject/2014-2015/wiki/Specification:-telemetryplot)
in real-time. See the 
[full description](https://github.com/UCLARocketProject/2014-2015/wiki/Overview:-Telemetry-Data-Chain)
of this data chain.  

Click through to find our [proposed radios](https://github.com/UCLARocketProject/2014-2015/wiki/Proposed-Radios)
and their [testing plan](https://github.com/UCLARocketProject/2014-2015/wiki/Radio-System-Testing).

### 

## Getting Started

If you're new to Arduino, see [this introduction](https://github.com/UCLARocketProject/2014-2015/wiki/Intro-to-Arduino). When you (inevitably) run into issues, try these [common fixes](https://github.com/UCLARocketProject/2014-2015/wiki/Common-Arduino-Problems-and-their-fixes). See also our sensor package's [documentation]() and the documentation for [how we write](https://github.com/UCLARocketProject/2014-2015/wiki/SD-Card-Documentation) Arduino-received data to an onboard SD card.