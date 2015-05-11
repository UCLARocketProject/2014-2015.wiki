# Important

* The SD pin on our SD shield is 10 and set pinmode(10, OUTPUT);

* The max filename size is 8char long. Anything longer will cause an error and not initialize the file.

# card writing methods

To speed up the recording rate we should either print raw binary, hex, or another base to reduce the conversion time. Don't cast to string.

# External Resources

[Arduino SD Library](http://arduino.cc/en/Reference/SD)