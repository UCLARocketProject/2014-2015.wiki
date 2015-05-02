Systems must always be tested before use. 

## Test Launch Payload

* What's the ideal client-side wait-for-server-availability timeout?

* How long should the client delay between new data transmissions?

* What should we do in the case of a non-responsive server?

* How quickly will the SD card filenames overflow? Will this affect
our on-pad time? 


## Competition Launch Payload

* Are we correctly handling accelerometer initialization failure?

* Do our lines of data fit into the data buffer (which is limited
by the max size of the radio datagram)? Should we only send summary
datagrams via radio and gather a more complete set of data via SD card?

* What should we do with server acknowledgements of data reception?

* Is the accelerometer data collection integration correct? 

* Is the barometer data collection integration correct?

* Is the temperature data collection integration correct?

* Is the hand-off of data to post-processing working properly? 