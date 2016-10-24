This Wiki Provides support for using the ESP8266 BristleBot Arduino Sketches to program the device and upload the web App.

## Adding the latest Sketches to the Arduino IDE
Download the latest release from [here](https://github.com/bennthomsen/ESP8266-BristleBot/releases)  
Unzip the folder into your Arduino Sketchbook folder.
The Sketchbook folder will either be in: 
 
/Documents/Arduino/ 
 
Or if you are using the portable version in the folder where you saved the Arduino Software: 
 
  /arduino-1.6.10/portable/sketchbook/

## Uploading HTML files
The BristleBot Web App is served from files that are stored on the ESP8266. If you want to change or update these files the new files will need to be uploaded. To upload these static pages that make up the HTML App to the ESP8266, we use the ESP8266 Sketch Data Upload tool in the Arduino IDE. The Arduino Package provided here already has this tool installed or you can install the tool yourself from [here](https://github.com/esp8266/arduino-esp8266fs-plugin). This tool uploads all files that are in the data subdirectory of the current Arduino Sketch.  
 To use the tool:  
  
1. Connect the ESP8266 to your computer via the USB cable  
2. Go to Tools>ESP8266 Sketch Data Upload  

![Sketch Data Upload Tool](https://github.com/bennthomsen/ESP8266-BristleBot/blob/master/Wiki%20Images/DataUploadTool.png)  

The upload progress will be shown in the console at the Bottom of the Arduino Sketch window. The upload process takes several minutes so be patient.  

**If the upload fails check that the Serial Monitor window is closed**