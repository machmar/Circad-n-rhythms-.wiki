# Flashing instructions
## Step1: Arduino IDE
Install Arduino IDE from [here](https://downloads.arduino.cc/arduino-1.8.13-windows.exe). Install it and allow all the new ports and stuff. After Installation finishes, open the Arduino IDE software.

## Step 2: Installing libraries
In Arduino IDE, press the key combination “Ctrl + Shift + I” (does not always work) or click on “Sketch” on the top bar, go down to “Include Library” and click “Manage Libraries…” A “Library Manager” window should appear.

![](https://raw.githubusercontent.com/machmar/Circad-n-rhythms-/master/wiki%20files/flashing/Include%20lib.png)
 
## Step 3: FastLED library
In the top part of the window, type “FastLED” in the search bar. The first result will be called “FastLED by Daniel Garcia”. Hover over that search result and click the “Install” button in the bottom right corner. After installation is complete, click on “Close” and close any Arduino IDE windows.

![](https://raw.githubusercontent.com/machmar/Circad-n-rhythms-/master/wiki%20files/flashing/find%20lib.png)
 
## Step 4: Opening the firmware
Find the latest firmware (the highest number). If you downloaded the whole folder from GitHub, you will find it in /code rev2/circadian_rhythms_rev2.2.4 . (NOTE: The numbers will most likely be higher than the ones I wrote – higher number = newer firmware) Double click the ”.ino” file. The Arduino IDE software will open, and the code will be in it.

## Step 5: Connecting the module and selecting the MCU
Connect your module with the built-in USB B. In Arduino IDE, on the top bar, click on “Tools”, go down to “Board:” and select “Arduino Pro or Pro Mini”.

![](https://raw.githubusercontent.com/machmar/Circad-n-rhythms-/master/wiki%20files/flashing/select%20board.png)
	 
## Step 6: Selecting the clock speed
In Arduino IDE, on the top bar, click on “Tools”, go down to “Processor:” and select “ATmeag328P (5V, 16 MHz)”.
(NOTE: if your LEDs do not behave correctly, set the “Processor:” to “ATmeag328P (3.3V, 8 MHz)”. This means you have bought the wrong Arduino board and you might experience some hardware speed limitations as the Clock speed is half of what it should be. Do not worry though, I use this slow Arduino on my dev build as well so that it runs even better when its faster.)

![](https://raw.githubusercontent.com/machmar/Circad-n-rhythms-/master/wiki%20files/flashing/select%20speed.png)
	 
## Step 7: Selecting the port
In Arduino IDE, on the top bar, click on “Tools”, go down to “Port:” and select the only one there is.
(NOTE: if you see multiple ports in the dropdown, unplug your module, click somewhere around the window to close the dropdown, and open it again. You will see one port missing. Memorize the ports you see, and after you plug your module back in, select the one that was not there when it was unplugged.)

![](https://raw.githubusercontent.com/machmar/Circad-n-rhythms-/master/wiki%20files/flashing/select%20port.png)
 
## Step 8: Uploading
In Arduino IDE, press the key combination “Ctrl + U” (does not always work) or click on “Sketch” and “Upload”.

![](https://raw.githubusercontent.com/machmar/Circad-n-rhythms-/master/wiki%20files/flashing/upload.png)
	 
You will see stuff happening in the bottom part of the window. Wait Until you see “avrdude done. Thank you.” After that, your module has successfully flashed. 

![](https://raw.githubusercontent.com/machmar/Circad-n-rhythms-/master/wiki%20files/flashing/confirmation.png)

And your module should do this:

![the module booting](https://raw.githubusercontent.com/machmar/Circad-n-rhythms-/master/wiki%20files/flashing/boot.gif)

If your LEDs do strange stuff (e.g. Blinking, white, dark and red), read more carefully step 6.

![Credit to Frank Ress](https://raw.githubusercontent.com/machmar/Circad-n-rhythms-/master/wiki%20files/flashing/wrong%20speed.jpg)