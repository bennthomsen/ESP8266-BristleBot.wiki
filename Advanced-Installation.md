If you want to install the Arduino IDE for the ESP8266 Iot bristleBot from scratch then these are the instructions for you.

##Install the Arduino IDE
1. Download the Arduino Installer for your operating system from [Arduino Downloads](https://www.arduino.cc/en/Main/Software)
2. Double click on the downloaded installer to install the Arduino IDE
3. Do the standard install by accepting the licence and pressing **next** several times. The installer will also ask if you want to install drivers. Do this as well.

##Install the Silicon Labs CP2102 USB to UART Bridge driver
1. Download the correct driver for your operating system from [here](http://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx)
The drivers are also available from the [releases page](https://github.com/bennthomsen/ESP8266-BristleBot/releases/latest).  
2. Extract the installer and double click to install

##Add the ESP8266 boards to the Arduino IDE
This uses the [Arduino core for ESP8266 WiFi chip](https://github.com/esp8266/Arduino)  
1. Open the Arduino IDE
2. Navigate to the Arduino preferences. Windows: **File>Preferences** MacOS: **Arduino>Preferences**  
3. Add the following link to the **Additional Boards Manager URLs:** field.
http://arduino.esp8266.com/stable/package_esp8266com_index.json  
4. Restart 