This Wiki Provides support for using the ESP8266 BristleBot Arduino Sketches to program the device and upload the web App.

![Pretty BristleBot](https://github.com/bennthomsen/ESP8266-BristleBot/blob/master/Wiki%20Images/PrettyBot2.jpg)

This project was inspired by the ["To make a better Bristlebot"](http://www.instructables.com/id/How-to-Make-a-Better-Bristlebot/) Instructable.

BristlesBots even have their own [page on Wikipedia](https://en.wikipedia.org/wiki/Bristlebot)

The first steerable BristleBot that I know of was developed by [BristleBotics](http://www.bristlebotics.com) a company in New Zealand, where I grew up. This BristleBot is able to follow or avoid light using Light dependent resistors to sense light levels. Science Buddies has a so that you can build your own [Light following BristleBot] (http://www.sciencebuddies.org/science-fair-projects/project_ideas/Robotics_p012.shtml?from=Blog#background])

#Getting started
##Install Drivers
1. Download the USB to UART drivers for your operating system from the [Releases page](https://github.com/bennthomsen/ESP8266-BristleBot/releases/latest).  
**Windows:** Unzip and open the folder choose either CP210xVCPInstaller_x64.exe if you have a newer 64bit operating system or CP210xVCPInstaller_x86.exe if you have an older 32bit system. Double click to start the installer and follow the instructions.  
**MacOS:** Double click on the "SiLabsUSBDriverDisk_MacOS.dmg" to extract the contents. Then Double click on the "Silicon Labs VCP Drive.pkg" to start the installer.

##Download and Install Arduino IDE
1. Download a preconfigured Arduino IDE for your operation system from the [Releases page](https://github.com/bennthomsen/ESP8266-BristleBot/releases/latest). Unzip the downloaded file to a location of your choice. To open the IDE double click on the Arduino application.

##Test Installation
1. Open the **ESP8266_Blink** sketch in **File>Sketchbook>ESP8266_Blink**
Note: if using a standard Arduino Install rather than the preconfigured package you can use the Blink Example found in **File>Examples>ESP8266>Blink**
2. Plug the ESP8266 board into a USB port on your computer. The blue LED near the WiFi antenna should flash briefly.
3. Check that the board settings are correct in the **tools** menu. Make sure the: **Board, CPU, Flash, Upload** and **Port** settings are as shown in the image below. Note on windows the port will appear as **Port: "COMX"** where X should be greater than 0, e.g. "COM9"

![Tools Settings](https://github.com/bennthomsen/ESP8266-BristleBot/blob/master/Wiki%20Images/nodeMCU%20Arduino%20board%20settings.png)

4. Click the Upload Arrow Button to compile and upload the code to the board. The compilation and uploading may take upto a minute so be patient. The Blue LED, near the WiFi Antenna, will blink rapidly while the code is uploading to the board.
5. If all went well the Red (or Blue depending on the board) LED near the USB connector will blink on for 1 second and off for 1 second continuously.

##Further Information
[Using the ESP8266 with the Arduino IDE](https://bennthomsen.wordpress.com/iot/iot-things/esp8266-wifi-soc/esp8266-getting-started-with-arduino-ide/)

[Ardunio Home page](https://www.arduino.cc/)

[Arduino Programming Reference](https://www.arduino.cc/en/Reference/HomePage)