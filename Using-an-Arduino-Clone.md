The Arduinos that we have won't work in the IDE without installing special driver software. You'll need to install special driver software instead.

### Install Arduino IDE
You'll need to install the default Arduino IDE first from [this link](https://www.arduino.cc/en/Main/Software). Scroll down a little to find the desktop IDE (not the online one). Complete the installation steps.

### Plug in Arduino
Use the USB cable to plug in the Arduino to one of your computer's USB ports. Your computer will likely need to download some driver software before it will work.

### Install Driver Software
After the downloads and installations of the above two steps have finished, go to [this link](http://www.wch.cn/download/CH341SER_EXE.html) and click the blue download button. After installing, a program should pop up that has an install button (as well as uninstall and help, but you can ignore them). Press the install button, and wait until a popup that says the driver installation has completed.

### Select the Arduino in the IDE
You might need to restart the Arduino IDE installed in step 1 to see the Arduino clone appear, but it should work now! In the taskbar, click on "tools" and then hover over "board". "Arduino/Genuino Uno" should be selected (if not then select it).

Click on "tools" again, then hover over "port". "COMx" should appear, where "x" is a number (e,g "COM3"). Select it. If nothing appears, then the above steps haven't worked; post a comment [here](https://github.com/jakethakur22/AUV-Project/issues/1)!

### Test the Arduino
To test it, click on the "file" tab, and then hover over "examples" and "01.basics". Click on "blink". A new window should open; click the arrow button at the top on this new window to send the code to the Arduino. After compiling, the Arduino should blink its LED next to the "L". It worked!

If this doesn't work, please post a comment [here](https://github.com/jakethakur22/AUV-Project/issues/1) to let me know.

_Primary source: http://www.instructables.com/id/How-to-fix-bad-Chinese-Arduino-clones/_