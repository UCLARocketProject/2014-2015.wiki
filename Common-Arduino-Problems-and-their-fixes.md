# Weird Output, Strange Serial Monitor Characters

Looks like: *Ê±|è_üôèÿ<äÿ_¶,Óÿ(Òèý(oÿ´,_ü8èú_ü8hÿ´*

**Fix:** The baud (bit rate) on your Arduino is faster than the baud on the Serial monitor. Set them equal and it will fix the issue.

# SD Card Problems

* The SD pin on our SD shield is 10 and set pinmode(10, OUTPUT);

* The max filename size is 8char long. Anything longer will cause an error and not initialize the file. This is 8chars and then followed by *.txt*

# I Can't Print Floats to a String using sprintf (or any sprintf problem)

In some embedded C you don't have full access to all of the sprintf commands you do normally.