# Weird Output, Strange Serial Monitor Characters

Looks like: **Ê±|è_üôèÿ<äÿ_¶,Óÿ(Òèý(oÿ´,_ü8èú_ü8hÿ´**

**Fix:** The baud (bit rate) on your Arduino is faster than the baud on the Serial monitor. Set them equal and it will fix the issue.