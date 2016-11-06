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
Then click **OK** to close the preferences window
4. Navigate to **Tools>Board>Boards Manager...**
5. Scroll right to the bottom of the Boards Manager Window and Select **esp8266** by **ESP8266 Community**
6. Select the latest version 2.3.0 and click **Install**

##Add Additional Libraries that are used by the BristleBot Sketch
1. Navigate to **Sketch>Include library>Manage Libraries
2. To add the JSON library enter **ArduinoJSON** into the search bar
3. Select ArduinoJson by Benoit Blanchon
4. Select the latest version (5.7.0) and click **Install**
5. To add the WebSockets library enter **WebSockets** into the search bar
6. Select WebSockets by Markus Sattler
7. Select the latest version (2.0.5) and click **Install**

##Test your installation
1. Choose the NodeMCU board. **Tools>Board>NodeMCU 1.0 (ESP-12E Module)**
2. Open the BristleBot code. **File>Sketchbook>BristleBot>ESP8266_bristleBot**
3. Press the Verify button to Compile and Verify the design.
4. Plug in your NodeMCU board and select the correct port as per the [[Getting Started]]. **Tools>Port**
5. Upload the program to your board.

##Adding the data file Upload Tool
Follow the instructions [here](https://github.com/esp8266/arduino-esp8266fs-plugin) to add the ESP8266 data upload tool the Arduino IDE
