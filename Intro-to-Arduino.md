# What is Arduino

An Arduino is a "microcontroller". A microcontroller is a small computer with input and output ports that can be programmed. That means that you can program the Arduino to react to different signals or inputs. To increase the functionality of the Arduino we can add "shields" on top of it. These are part of the reason that Arduinos are so popular.

A shield is another board that sticks on top of the Arduino an allows it to do more stuff. Some let you store data on SD cards by giving your Arduino an SD card slot. Others let you control radios or motors. There are a ton of shields.

# Arduino Hardware

There are a lot of different types of Arduinos. The most popular being the Arduino Uno and the Mega. The Arduino boards each have a microprocessor and "pins" that can output voltage or read in signals. The exact microprocessor and number of pins on each board varies but the Uno runs on the AtMega328.  (That is a type of microprocessor made by Atmel. That isn't important.) The Arduino Mega (called the Mega) is more powerful than the Uno because it has a faster processor and can use more pins.

The Arduino will tell you it's max input and output voltage on it's data sheet. If you exceed the maximum allowed voltage on a board it will fry and you have broken your Arduino. Nice job. It is important to always stay within the voltage tolerances so you don't hurt the board.

# Arduino Software

The Arduino runs on a type of C programming. It is almost identical to C but a lot easier. If you've taken CS 31 then this should all look very simple to you. C is a great language to learn and almost all embedded software is done in C.

There are a ton of libraries that people have written for Arduino and most shields have their own software, either from the Arduino manufacturers themselves or from the people who made the shield. It might not work right away so you definitely have to play around with the code a bit.