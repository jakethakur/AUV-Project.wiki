How to use the Ublox 6M GPS module with Arduino, to accurately find the Arduino's GPS coordinates.

![Ublox 6M GPS module](https://images-na.ssl-images-amazon.com/images/I/61ta3vj8cEL._SY355_.jpg)

### Wire Up the Module

Connect the following pins of the module to the Arduino:
* GND to GND (any GND pin on the Arduino is fine)
* TX to 10
* RX to 9
* VCC 5V

(image TBA)

### Set up the Arduino

Make sure you have followed the instructions in [this tutorial](https://github.com/jakethakur22/AUV-Project/wiki/Using-an-Arduino-clone) to get the Arduino clone working.

### Download the Libraries

TBD

### Run the Code

Paste [this code](https://github.com/jakethakur22/AUV-Project/blob/master/gps/ublox-gps-handling.cpp) into the Arduino IDE. Click upload (the arrow button at the top left of the IDE). If it prompts you to save the code, save it in an appropriate place. Hopefully the code successfully compiles and runs on the Arduino!

(link to issue TBA)

### Check the Results!

Once the code has been sent to the Arduino, whilst it is plugged into the computer a blue light should flash on the GPS module, and the red ON and L lights of the Arduino should be on. The RY light might be flashing for you as well; it sometimes did that for me but I don't know what that means.

Click on the magnifying glass button (?) at the top right of the IDE. This will open the serial monitor. If everything worked correctly, after a few seconds some information should begin to appear! For reference, the latitude should be about 51, and the longitude about 0.

(link to issue TBA)

_Primary source: http://www.instructables.com/id/How-to-Communicate-Neo-6M-GPS-to-Arduino/_