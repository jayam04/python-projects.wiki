Originally by [@bupboi1337](https://github.com/bupboi1337)  
Note: This program is licenced under GPL V3.  

---
### About
Raspberry Pi Detector is a python script designed to attempt to find a Raspberry Pi connected to your local network. It works by using the os module to send a ping request to the default local address of a Raspberry Pi (raspberrypi.local). If the ping request succeeds then it will say it found a Raspberry Pi. If the ping request fails it will inform the user that there is probably not a Raspberry Pi on their network.

---
### False Negatives 
If the Raspberry Pi local address gets changed or disabled the program will not be able to detect the Pi as this program relies on that address. Due to the possibility of this happening this is not 100% accurate. If you can fix this bug then please fork this repo (make a new branch if you have write access), fix the code, and do a pull request.

---
### Credits
Creator: [@bupboi1337](https://github.com/bupboi1337)  

---