## Radio Libraries 

[RadioHead](http://www.airspayce.com/mikem/arduino/RadioHead/) looks promising. ManiacBug made [a library](https://github.com/maniacbug/RF24) specific to our radio. It acts as our hardware driver, and RadioHead handles the networking.

Other [libraries](http://playground.arduino.cc/InterfacingWithHardware/Nrf24L01) specific 
to our NRF24LO1f for testing. 

## Testing 

To be used strictly for remote testing of our 10DOF sensor package:

- nRF24L01+ [~$30]: http://www.amazon.com/nRF24L01-Wireless-Transceiver-Arduino-Compatible/dp/B00E594ZX0/ref=sr_1_1?ie=UTF8&qid=1425097640&sr=8-1&keywords=2.4ghz+radio+arduino

[Datasheet](http://www.nordicsemi.com/eng/content/download/2726/34069/file/nRF24L01P_Product_Specification_1_0.pdf) for the NRF24 and a comprehensive [tutorial](http://arduino-info.wikispaces.com/Nrf24L01-2.4GHz-HowTo). 

A [tutorial](http://arduinobasics.blogspot.com/2014/06/433-mhz-rf-module-with-arduino-tutorial.html) on a different radio module that may also be useful.

## Flight Radios

For actual data transmission during flight we are using: 

- RFM22B-S2 (434 MHz): [Sparkfun Radio](https://www.sparkfun.com/products/10154)

### RFM22-B-S2 Wiring

    Chip        Arduino Uno      RadioHead Terminology
    GND         GND              GND
    3.3V        3.3V             VCC
    CSN         D10              NSEL
    SDO         D12              SDO
    SDI         D11              SDI
    SCK         D13              SCK
    CSN         D10              NSEL
    IRQ         D2               NIRQ
    TXANT       [Off-Arduino; wire to GPIO0 instead]
    RXANT       [Off-Arduino; wire to GPIO1 instead] 
    ANT         [Nothing]
    GPIO2       [Nothing]

## Transmitting Libraries

- [Radio Head](http://www.airspayce.com/mikem/arduino/RadioHead/classRH__NRF24.html)